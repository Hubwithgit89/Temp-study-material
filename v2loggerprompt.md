# Infrastructure Monitoring V2.1 — Live Progress, Activity Logs, Timeout and Parallel SSH Execution

Act as a Senior Python Backend Architect, FastAPI Engineer, Streamlit Engineer, SRE Engineer, and Performance Optimization Specialist.

Our Infrastructure Monitoring application has completed its initial implementation and is being enhanced with Monitoring Engine V2.

The current architecture is based on:

- FastAPI backend.
- Streamlit dashboard.
- Paramiko SSH connectivity.
- YAML configuration.
- SQLite database.
- SQLAlchemy.
- Background monitoring execution.
- Database-driven dashboard APIs.
- One SSH connection per server per monitoring execution, wherever practical.
- Historical monitoring snapshots.

The objective of this enhancement is to improve monitoring visibility, user experience, monitoring execution time, and troubleshooting capabilities.

Implement the following requirements without breaking the existing V2 architecture.

IMPORTANT: Follow a strict phase-by-phase implementation and approval workflow. Inspect the existing code before modifying it. Do not implement all features at once.

---

# 1. Feature A — Live monitoring progress indicator

When a user clicks the Start Monitoring button, the dashboard must immediately show a monitoring progress section.

The user should not have to wait without knowing what is happening.

Display the following information:

- Overall monitoring percentage.
- Total configured servers.
- Servers completed.
- Servers currently being monitored.
- Servers pending.
- Successful servers.
- Failed servers.
- Current monitoring stage.
- Monitoring start time.
- Elapsed duration.
- Remaining time, where it can be estimated reliably.

Example:

Monitoring UAT Infrastructure

Progress: 40%

[████████░░░░░░░░░░░░]

Servers completed: 4 / 10

Currently monitoring: UAT-APP-05

Successful: 3

Failed: 1

Pending: 6

Current stage: Collecting application and agent information.

The progress percentage must be calculated by the backend, not hardcoded in Streamlit.

Use actual server-level collection progress.

A server should be counted as completed when its collection reaches a terminal state, whether successful or failed.

Do not increment progress merely because a task was submitted to a thread.

For example:

- 10 total servers.
- 4 collection tasks completed.
- Progress = 40%.

Use appropriate handling for partial failures.

At 100%, the job should still indicate whether it completed successfully, partially completed, or failed.

---

# 2. Feature B — Live monitoring activity panel

On the main monitoring page, create a compact activity panel in the lower-right area or another suitable responsive location.

This panel should display real-time monitoring activity.

Example:

Monitoring Activity

11:40:01 — Starting UAT monitoring.

11:40:02 — Connecting to UAT-APP-01.

11:40:03 — SSH connection established: UAT-APP-01.

11:40:04 — Collecting server information.

11:40:05 — Retrieving application process list.

11:40:06 — Checking Dealer Service.

11:40:06 — Checking Payment Service.

11:40:07 — Checking CyberArk agent.

11:40:08 — Connecting to UAT-APP-02.

11:40:09 — SSH connection established: UAT-APP-02.

The activity panel must update while monitoring is running.

Requirements:

- Display the latest activity messages.
- Include timestamps.
- Show the server associated with each event.
- Use readable status indicators.
- Automatically scroll to the latest activity where supported.
- Limit the number of displayed messages to avoid unnecessary UI rendering.
- Display a clear message when monitoring has completed.
- Display a clear message when monitoring has timed out or partially failed.

The activity panel must retrieve events from a backend monitoring-job activity API.

It must not create SSH connections or initiate monitoring.

Keep this UI component compact. Detailed logs belong in the backend console.

Suggested event categories:

- JOB_STARTED
- SERVER_CONNECTING
- SERVER_CONNECTED
- SERVER_CONNECTION_FAILED
- COMMAND_STARTED
- COMMAND_COMPLETED
- COMMAND_FAILED
- SERVER_COMPLETED
- JOB_COMPLETED
- JOB_PARTIALLY_COMPLETED
- JOB_TIMEOUT

Do not expose credentials, tokens, passwords, private keys, or sensitive server data in the UI.

---

# 3. Feature C — Five-minute monitoring execution timeout

Introduce a configurable overall monitoring timeout.

Initial default:

300 seconds (5 minutes).

Allow configuration through YAML or application settings.

Example:

```yaml
monitoring:
  execution_timeout_seconds: 300
  max_parallel_servers: 5
  progress_poll_interval_seconds: 2
  activity_log_limit: 100
```

The monitoring execution must respect this timeout.

If monitoring is still running after five minutes:

1. Mark the job as TIMED_OUT or PARTIALLY_COMPLETED_TIMEOUT, using a consistent job-status model.
2. Stop scheduling new server collection work.
3. Signal running collection workers to stop where safely possible.
4. Close or cancel SSH sessions where possible.
5. Preserve all results successfully collected before the timeout.
6. Mark incomplete or uncollected server results as UNKNOWN or an appropriate timeout status.
7. Persist timeout details.
8. Display the timeout status in the dashboard.
9. Display a clear user-facing message.

Example:

"Monitoring exceeded the configured five-minute execution timeout. Partial results have been saved. Some servers could not be monitored."

Important engineering requirements:

- A Python thread cannot safely be force-killed.
- Do not assume cancelling a Future automatically terminates a running SSH operation.
- Use connection timeouts, command timeouts, bounded execution and cancellation signals.
- Ensure SSH connections are closed when a worker exits.
- Ensure blocked SSH operations cannot remain indefinitely.
- Use an overall job deadline in addition to individual connection and command timeouts.
- Prevent timed-out jobs from remaining RUNNING forever.
- Do not allow a timed-out job to overwrite or corrupt the previous completed snapshot.

A timeout must not cause the entire application or FastAPI process to hang.

If safe cancellation cannot be guaranteed with the current threading model, document the limitation and propose an isolated worker-process alternative before implementing a risky solution.

---

# 4. Feature D — Parallel SSH monitoring using multiple threads

Improve monitoring execution speed through concurrent server monitoring.

Example:

Suppose there are 10 UAT servers.

Instead of:

Server 1 → finish → Server 2 → finish → Server 3 → finish

Use controlled parallel execution:

Thread 1 → UAT-APP-01

Thread 2 → UAT-APP-02

Thread 3 → UAT-APP-03

Thread 4 → UAT-APP-04

Thread 5 → UAT-APP-05

After a worker completes, it can process another pending server.

Use Python concurrent.futures.ThreadPoolExecutor or an equivalent suitable mechanism.

Configuration:

```yaml
monitoring:
  max_parallel_servers: 5
```

Requirements:

1. One collection task per server per monitoring job.
2. Establish one SSH session per server collection.
3. Reuse that session for all checks on that server.
4. Do not create separate threads for every application service.
5. Do not establish separate SSH sessions for every agent.
6. Evaluate multiple application patterns using the collected process information.
7. Execute agent-specific commands within the same session wherever practical.
8. Maintain independent results for each server.
9. One failed server must not block other servers.
10. Limit the maximum number of simultaneous SSH connections.
11. Prevent duplicate server tasks within a single monitoring job.
12. Handle thread exceptions safely.
13. Ensure database persistence is thread-safe.
14. Avoid concurrent SQLite writes from multiple workers without proper transaction handling.

Recommended design:

- Worker threads collect data from remote servers.
- Each worker returns structured collection results.
- A central result coordinator handles persistence and job progress updates.

Avoid allowing multiple workers to update the same SQLAlchemy session.

Create independent database sessions for persistence operations where needed.

Use appropriate SQLite transaction and locking strategies.

Do not introduce unbounded parallelism.

The maximum concurrency must be configurable.

---

# 5. Feature E — Detailed backend console logging

I want detailed operational logs in the backend application console.

The INFO log level should show monitoring activity.

Example:

```text
2026-12-26 11:40:01 INFO Monitoring job started. Job ID: xxx

2026-12-26 11:40:02 INFO Connecting to server UAT-APP-01

2026-12-26 11:40:03 INFO SSH connection established to UAT-APP-01

2026-12-26 11:40:04 INFO Executing command on UAT-APP-01:
ps -ef

2026-12-26 11:40:05 INFO Command execution completed on UAT-APP-01

2026-12-26 11:40:05 INFO Executing application process checks on UAT-APP-01

2026-12-26 11:40:06 INFO Checking Dealer Service

2026-12-26 11:40:06 INFO Checking Payment Service

2026-12-26 11:40:07 INFO Checking CyberArk agent

2026-12-26 11:40:08 INFO SSH connection established to UAT-APP-02
```

INFO logging should include:

- Job started.
- Job ID.
- Server connection started.
- Server connection succeeded or failed.
- Server name.
- Remote command being executed.
- Command execution duration.
- Command execution success or failure.
- Application check names.
- Agent check names.
- Server collection completion.
- Job progress.
- Job completion.
- Timeout information.

Use DEBUG logging for detailed command output.

Example:

```text
DEBUG Command executed:
ps -ef

DEBUG Command output:
<captured command output>

DEBUG Process matching result:
Dealer Service: RUNNING
Payment Service: DOWN
```

Requirements:

1. INFO must not print full command output.
2. DEBUG may print command output only when explicitly enabled.
3. DEBUG logging must support redaction of sensitive values.
4. Avoid logging passwords, private keys, tokens, or authentication data.
5. Use structured logging where appropriate.
6. Include job ID and server name in log records.
7. Include elapsed execution time.
8. Handle multiline command output safely.
9. Avoid logging excessive output for large process lists.
10. Provide configurable logging levels.

IMPORTANT SECURITY REQUIREMENT:

Command output may contain sensitive information.

Do not blindly log all remote output.

Implement a redaction layer and configurable output limits before allowing DEBUG output.

The DEBUG setting must be disabled by default.

Also consider internal banking security policies before enabling raw command output logging.

---

# 6. Feature F — Backend and frontend event consistency

The progress bar, activity panel, and job-status API must reflect the same monitoring execution.

Use the monitoring job ID as the correlation identifier.

Persist or reliably publish activity events associated with that job.

Suggested event fields:

- event_id
- job_id
- timestamp
- event_type
- server
- message
- severity

Create an API such as:

GET `/api/v2/monitoring/jobs/{job_id}/activity`

It should return the latest activity events from the database.

Also expose progress in:

GET `/api/v2/monitoring/jobs/{job_id}`

The job-status API should include:

- job_id
- status
- progress_percentage
- total_servers
- completed_servers
- successful_servers
- failed_servers
- active_servers
- pending_servers
- current_stage
- started_at
- completed_at
- elapsed_seconds
- timeout_seconds

All these APIs must read job information and activity events from SQLite.

They must never trigger SSH connections.

---

# 7. Frontend behavior

Update the main monitoring page.

When Start Monitoring is clicked:

1. Call the start-monitoring API.
2. Receive the job ID.
3. Display the progress component immediately.
4. Display the activity panel.
5. Poll the job-status API.
6. Poll the activity API.
7. Update progress percentage.
8. Update completed and pending server counts.
9. Display current activity.
10. Stop polling after a terminal job state.
11. Refresh the latest monitoring snapshot.
12. Display the final job result.

Use a configurable polling interval.

Initial default: 2 seconds.

Avoid excessive API calls.

The polling requests must be read-only database requests.

When the user switches to other dashboard tabs during monitoring:

- Monitoring must continue in the backend.
- Do not start a second monitoring execution.
- The existing job must remain visible where appropriate.
- The other pages should continue showing the last completed snapshot.
- The progress panel should not cause SSH operations.
- If the user returns to the monitoring page, it should recover the current job status using the existing job ID or active-job API.

Do not rely solely on Streamlit session state to track a running job.

The backend must be the source of truth.

---

# 8. Job states

Review the current job status model and extend it if necessary.

Suggested states:

- QUEUED
- RUNNING
- COMPLETED
- PARTIALLY_COMPLETED
- FAILED
- TIMED_OUT
- CANCELLED

Define precise transition rules.

For example:

QUEUED → RUNNING

RUNNING → COMPLETED

RUNNING → PARTIALLY_COMPLETED

RUNNING → FAILED

RUNNING → TIMED_OUT

Do not allow arbitrary state transitions.

If some servers fail but others succeed, use PARTIALLY_COMPLETED.

If the overall timeout is exceeded, use TIMED_OUT while preserving partial results.

If no useful results were collected, document the appropriate final status.

---

# 9. Testing requirements

Add automated tests for:

## Progress

- Percentage is calculated correctly.
- Progress updates when a server finishes.
- Failed servers count as completed tasks.
- Progress never exceeds 100%.
- Job reaches 100% only when all server tasks are terminal.

## Activity events

- Job start event is recorded.
- SSH connection events are recorded.
- Command execution events are recorded.
- Server failure events are recorded.
- Events are associated with the correct job ID.
- Activity API does not call SSH.

## Timeout

- Five-minute timeout is respected using a controllable test clock or mocked timing.
- New tasks stop being scheduled after timeout.
- Completed server results are preserved.
- Incomplete servers are marked appropriately.
- Job does not remain RUNNING.
- SSH resources are closed safely.

## Parallel execution

- Multiple servers can be monitored concurrently.
- Maximum concurrency is respected.
- A failed server does not block other workers.
- A server is not monitored twice in the same job.
- Only one SSH connection per server per job is established, wherever practical.
- Results from different threads are persisted safely.

## Logging

- INFO logs contain connection and command execution details.
- INFO logs do not contain command output.
- DEBUG logs are disabled by default.
- DEBUG output is redacted.
- Passwords and secrets never appear in logs.

## Dashboard

- Progress bar updates correctly.
- Activity panel updates correctly.
- Polling does not trigger SSH.
- Tab navigation does not trigger monitoring.
- Existing job can be recovered after switching tabs.
- Monitoring completion refreshes the latest snapshot.

Use mocked SSH connections. Do not connect to actual servers during automated tests.

---

# 10. Implementation phases — mandatory approval

## Phase 0 — Inspect existing V2 implementation

- Inspect monitoring job model.
- Inspect background execution.
- Inspect server collection service.
- Inspect dashboard monitoring page.
- Inspect existing logging configuration.
- Inspect existing APIs.
- Identify existing progress tracking.
- Identify timeout support.
- Identify concurrency implementation.

Do not modify files.

Present the implementation plan.

## Phase 1 — Job progress and activity event model

- Extend monitoring job progress tracking.
- Implement activity event persistence.
- Implement event categories.
- Add database indexes.
- Add tests.

## Phase 2 — Parallel server monitoring

- Implement controlled ThreadPoolExecutor execution.
- Enforce max_parallel_servers.
- Ensure one SSH session per server per job.
- Implement safe result coordination.
- Ensure SQLite writes are handled safely.
- Add concurrency tests.

## Phase 3 — Execution timeout and cancellation

- Implement configurable five-minute overall deadline.
- Implement worker cancellation signals.
- Ensure connection and command timeouts.
- Preserve partial results.
- Handle stale jobs.
- Add timeout tests.

## Phase 4 — Detailed backend logging

- Implement INFO and DEBUG logging.
- Log server connection events.
- Log command execution details.
- Add safe output redaction.
- Add logging tests.

## Phase 5 — Live progress and activity dashboard

- Implement progress indicator.
- Implement activity panel.
- Implement job polling.
- Implement activity polling.
- Implement active-job recovery.
- Add last monitoring information.
- Add frontend verification.

## Phase 6 — End-to-end performance validation

- Verify parallel SSH execution.
- Verify progress accuracy.
- Verify timeout behavior.
- Verify activity events.
- Verify INFO and DEBUG logs.
- Verify dashboard navigation.
- Verify no SSH on GET APIs.
- Measure execution time and dashboard response time.

---

# 11. Strict implementation rules

1. Inspect existing code before changing it.
2. Do not recreate existing functionality unnecessarily.
3. Do not break Monitoring Engine V2.
4. Implement only one approved phase at a time.
5. Wait for my explicit approval before proceeding.
6. Do not modify files in Phase 0.
7. Use mocked SSH for automated tests.
8. Do not run actual monitoring against corporate servers without my explicit approval.
9. Never log passwords or authentication secrets.
10. Do not enable raw command output logging by default.
11. Do not force-kill Python threads.
12. Do not use unlimited concurrency.
13. Do not allow multiple overlapping jobs for the same environment.
14. Preserve previous successful monitoring snapshots.
15. Do not report tests as successful unless they were actually executed.

After each phase, report:

- Implementation summary.
- Files created and modified.
- API changes.
- Database changes.
- Tests executed and actual results.
- Manual verification steps.
- Known limitations.
- Next phase requiring approval.

# START NOW

Start with Phase 0 — inspect the existing Monitoring Engine V2 implementation.

Do not modify any files.

Prepare the implementation plan and ask for my approval before proceeding to Phase 1.
