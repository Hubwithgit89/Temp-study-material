# Infrastructure Monitoring V2 — Background Monitoring Engine and Database-Driven Dashboard

Act as a Senior Python Architect, FastAPI Architect, SRE Engineer, Database Architect, and Performance Optimization Engineer.

Our Infrastructure Monitoring application has completed its initial implementation through Phase 10. The application launches successfully and currently supports:

- FastAPI backend.
- Streamlit dashboard.
- Paramiko SSH connectivity.
- YAML-based infrastructure configuration.
- Linux server monitoring.
- Application process monitoring.
- Infrastructure agent monitoring.
- Log monitoring.
- SQLite persistence.
- Monitoring history.
- Issue analysis and recommendations.

However, there is a significant performance and architectural problem.

Currently, when the user opens different dashboard screens or switches between tabs, monitoring operations may execute again. These operations establish SSH connections and execute remote Linux commands, making the UI slow.

I want to redesign the monitoring execution architecture.

The objective is:

**SSH-based monitoring should happen only when the user explicitly starts a monitoring execution. All dashboard screens must retrieve the latest completed monitoring results from SQLite without establishing SSH connections or executing remote commands.**

This is a major architectural improvement, not just a UI optimization.

---

# 1. First inspect the existing application

Before modifying anything:

1. Inspect the complete existing repository.
2. Understand the current FastAPI APIs.
3. Understand the existing SSH manager.
4. Understand all existing monitoring services.
5. Understand the SQLite database schema and SQLAlchemy models.
6. Understand how Streamlit pages retrieve monitoring information.
7. Identify which API endpoints currently trigger SSH operations.
8. Identify repeated SSH connections and repeated command executions.
9. Identify existing monitoring logic that can be reused.
10. Identify existing tests.

Do not remove working functionality.

Do not immediately replace the existing implementation.

Prepare a detailed migration plan and explain how V2 will coexist with the current application.

Do not modify any files during this initial inspection.

Ask for approval before starting implementation.

---

# 2. Target architecture

Implement a new architecture based on:

- Background monitoring execution.
- Centralized SSH collection.
- One SSH session per server per monitoring execution, wherever practical.
- Batch collection of server information.
- Configuration-driven process evaluation.
- SQLite snapshot persistence.
- Database-driven dashboard APIs.
- Monitoring job tracking.
- Monitoring execution history.

The application should have two distinct responsibilities.

## A. Monitoring collection engine

Responsible for:

- Establishing SSH connections.
- Collecting server information.
- Collecting application process information.
- Collecting infrastructure agent information.
- Collecting configured log information.
- Evaluating process and agent statuses.
- Persisting monitoring results.
- Tracking execution progress.

This engine should execute only when a monitoring job is triggered.

## B. Dashboard query engine

Responsible for:

- Reading the latest completed monitoring snapshot.
- Reading historical monitoring information.
- Providing application-wise information.
- Providing agent-wise information.
- Providing server health information.
- Providing log information.
- Providing issue and recommendation information.

This engine must use SQLite/database queries only.

**It must never establish SSH connections or execute Linux commands.**

---

# 3. New monitoring execution workflow

When a user clicks Start Monitoring:

1. Frontend calls a new V2 monitoring API.
2. Backend validates whether another monitoring execution is already active.
3. If another job is active, do not start a duplicate execution. Return its current job information.
4. Otherwise create a monitoring job record.
5. Return a unique monitoring job ID immediately.
6. Execute monitoring asynchronously in the background.
7. Identify all unique configured UAT servers.
8. Establish SSH connections to the servers.
9. Collect all required information.
10. Evaluate all application and agent statuses.
11. Persist collected results in SQLite.
12. Update execution progress.
13. Mark the monitoring job as COMPLETED, PARTIALLY_COMPLETED, or FAILED.

Do not keep the HTTP request waiting until all servers finish monitoring.

Use an appropriate background execution approach for the current application.

For the initial implementation, an in-process background worker or managed thread pool is acceptable if implemented safely.

However, design the execution interface so it can later be moved to Celery, a message queue, or another enterprise job-processing platform.

Do not introduce unnecessary infrastructure dependencies now.

---

# 4. Critical SSH optimization — one connection per server

This is one of the most important requirements.

Suppose a UAT server runs:

- 10 application services.
- 9 infrastructure agents.
- Server monitoring commands.

The system must not establish an individual SSH connection for each service or agent.

Instead:

1. Identify all monitoring requirements for a particular server.
2. Establish one SSH connection.
3. Collect the Linux process list once, wherever applicable.
4. Reuse the collected process information to evaluate all configured application process patterns.
5. Collect agent-specific information using the relevant predefined commands.
6. Collect CPU, memory, disk, uptime, and reboot information.
7. Collect configured log information.
8. Evaluate the collected information locally.
9. Store the results in SQLite.
10. Close the SSH session.

For example:

UAT-APP-01:

- Dealer Service.
- Payment Service.
- Trade Service.
- CyberArk.
- AutoSys.
- uDeploy.
- Splunk Forwarder.

The monitoring engine should collect information efficiently through one SSH session rather than repeatedly connecting to the same server.

Where possible, use a shared process snapshot to evaluate multiple services and agents.

Some agents may require dedicated commands. Execute those commands within the existing SSH session wherever practical.

Do not use arbitrary shell commands from user requests or dashboard inputs.

Use predefined, validated, read-only monitoring commands.

Use appropriate command timeouts and output limits.

Avoid matching the monitoring command itself during process detection.

---

# 5. Server-level collection architecture

Create a centralized server collection service.

Suggested responsibility:

ServerCollector:

- Connect to a server.
- Collect hostname.
- Collect OS information.
- Collect uptime.
- Collect last reboot information.
- Collect CPU utilization.
- Collect memory utilization.
- Collect disk utilization.
- Collect process information.
- Collect configured agent information.
- Collect configured log information.
- Return a structured server collection result.

All services and agents running on a particular server should be evaluated using the same server collection result wherever possible.

Do not implement separate SSH connection logic inside every monitoring module.

Separate:

- SSH connection management.
- Command execution.
- Information collection.
- Status evaluation.
- Database persistence.

Use dependency injection and clean interfaces where appropriate.

---

# 6. Monitoring job management

Introduce a monitoring job model in SQLite.

Suggested fields:

- job_id
- environment
- started_at
- completed_at
- status
- total_servers
- completed_servers
- failed_servers
- progress_percentage
- error_summary
- triggered_by

Job statuses:

- QUEUED
- RUNNING
- COMPLETED
- PARTIALLY_COMPLETED
- FAILED

Track progress at server level.

For example:

Monitoring 4 of 12 servers.

33% completed.

The frontend should be able to retrieve monitoring job progress without initiating another monitoring execution.

Do not allow multiple overlapping executions for the same environment unless explicitly supported by configuration.

Implement appropriate locking and concurrency controls.

Ensure that an application restart does not leave jobs permanently marked as RUNNING. Define a safe recovery mechanism for stale jobs.

---

# 7. SQLite snapshot and historical data design

Review the current SQLite schema before modifying it.

Implement a snapshot-oriented data model.

Every monitoring execution should have a unique job ID.

All results collected during that execution must be associated with that job ID.

Persist:

- Monitoring job details.
- Server monitoring results.
- Application service results.
- Infrastructure agent results.
- Log monitoring results.
- Detected issues.
- Recommendations.
- Collection timestamps.
- Command execution status.
- Error details.
- Execution durations.

The application should support retrieving:

1. Latest completed snapshot.
2. Previous monitoring snapshots.
3. A particular monitoring execution.
4. Historical application status.
5. Historical agent status.
6. Historical server health.

Important database requirements:

- Avoid duplicate records for the same component within one job.
- Use proper indexes.
- Use transactions appropriately.
- Avoid holding database transactions open during SSH execution.
- Persist results safely, including partial results from unreachable servers.
- Do not overwrite historical snapshots.
- Support database migrations or a safe schema upgrade strategy.

A partially failed monitoring execution must not destroy the last successful snapshot.

---

# 8. New FastAPI V2 APIs

Create a new versioned API namespace.

Use:

`/api/v2/monitoring`

The exact API structure can be refined after inspecting the existing application.

Suggested APIs:

## Start monitoring

POST `/api/v2/monitoring/start`

Purpose:

Start a new background monitoring execution.

Expected response:

- job_id
- environment
- status
- started_at
- message

The endpoint must return quickly.

## Job status

GET `/api/v2/monitoring/jobs/{job_id}`

Purpose:

Return the execution status and progress.

Must not trigger SSH.

## Latest monitoring summary

GET `/api/v2/monitoring/latest`

Purpose:

Return the latest completed monitoring summary from SQLite.

Must not trigger SSH.

## Application monitoring

GET `/api/v2/monitoring/latest/applications`

Purpose:

Return application status across all configured nodes from SQLite.

Must not trigger SSH.

## Agent monitoring

GET `/api/v2/monitoring/latest/agents`

Purpose:

Return infrastructure agent status per server from SQLite.

Must not trigger SSH.

## Server monitoring

GET `/api/v2/monitoring/latest/servers`

Purpose:

Return server health information from SQLite.

Must not trigger SSH.

## Logs

GET `/api/v2/monitoring/latest/logs`

Purpose:

Return the latest collected log information from SQLite.

Must not trigger SSH.

## Issues

GET `/api/v2/monitoring/latest/issues`

Purpose:

Return detected issues and recommendations from SQLite.

Must not trigger SSH.

## Historical executions

GET `/api/v2/monitoring/history`

Purpose:

Return historical monitoring executions.

Must not trigger SSH.

## Particular snapshot

GET `/api/v2/monitoring/jobs/{job_id}/results`

Purpose:

Return all results belonging to a particular monitoring execution.

Must not trigger SSH.

Add appropriate pagination and filtering where necessary.

Existing V1 APIs should remain available until V2 is fully verified.

Do not silently break the current dashboard.

---

# 9. Dashboard changes

Refactor Streamlit to use V2 APIs.

The dashboard must never invoke SSH or monitoring collectors directly.

All pages should retrieve data from the database-backed V2 endpoints.

Pages:

1. Infrastructure overview.
2. Application monitoring.
3. Infrastructure agent monitoring.
4. Server monitoring.
5. Application logs.
6. Issues and recommendations.
7. Monitoring history.

When switching between these pages:

- Do not start monitoring again.
- Do not establish SSH connections.
- Do not execute Linux commands.
- Retrieve the latest stored snapshot from SQLite.
- Use Streamlit caching carefully where useful.
- Ensure users can still refresh database data manually.

Avoid unnecessary API calls and repeated database queries.

Use appropriate cache invalidation after a new monitoring execution completes.

---

# 10. Last monitoring timestamp on every screen

Every dashboard page should clearly display:

- Last monitoring started.
- Last monitoring completed.
- Monitoring execution status.
- Data freshness.

Example:

Last monitoring completed: 26-Dec-2026 11:45 AM.

If no monitoring has ever completed:

"No monitoring data available. Please start monitoring."

If monitoring is currently running:

"Monitoring is in progress. Showing the last completed snapshot."

If the latest execution partially failed:

"Monitoring partially completed. Some servers could not be reached."

The timestamp must come from persisted monitoring job information.

Do not display the current page load time as the monitoring timestamp.

---

# 11. Monitoring UI workflow

The main dashboard should contain a Start Monitoring button.

Expected workflow:

1. User clicks Start Monitoring.
2. Backend starts the background job.
3. UI displays the job ID.
4. UI displays monitoring progress.
5. UI periodically checks the job-status API.
6. The polling endpoint must read only job information from SQLite.
7. No SSH connections should happen during polling.
8. Once completed, refresh dashboard data from the latest completed snapshot.
9. All subsequent tab navigation should use database-backed APIs.

If monitoring is already running, disable or appropriately handle another start request.

Do not block the Streamlit UI while monitoring is running.

Use a sensible polling interval to avoid unnecessary requests.

---

# 12. Failure handling and consistency

Consider the following cases:

### Case A: All servers reachable

Collect all configured data and save the completed snapshot.

### Case B: One server unreachable

Continue monitoring other servers.

Save UNKNOWN for components belonging to the unreachable server.

Persist the failure details.

Mark the job PARTIALLY_COMPLETED if appropriate.

### Case C: SSH connection succeeds but one command fails

Do not mark all components on that server UNKNOWN.

Only the affected checks should become UNKNOWN.

Continue other checks wherever possible.

### Case D: Monitoring execution fails halfway

Persist valid results already collected.

Do not delete or corrupt the previous successful snapshot.

### Case E: User switches dashboard tabs during monitoring

Do not start another job.

Continue displaying the last completed snapshot with a visible monitoring-in-progress indicator.

### Case F: User clicks Start Monitoring multiple times

Prevent duplicate executions.

Return the existing active job ID or an appropriate conflict response.

---

# 13. Performance requirements

The primary performance objective is to eliminate repeated SSH operations during dashboard navigation.

Implement the following:

- No SSH connections from GET dashboard APIs.
- No remote command execution from GET dashboard APIs.
- One SSH session per server per monitoring execution wherever practical.
- Reuse collected process information.
- Bounded parallelism across servers.
- Appropriate connection and command timeouts.
- Efficient database queries.
- Database indexes.
- Pagination for historical records.
- No unnecessary Streamlit reruns that trigger monitoring.
- No repeated full-database scans.

Do not introduce aggressive parallelism that could overload internal infrastructure.

Use configurable concurrency limits.

Measure and record:

- Total monitoring duration.
- Per-server collection duration.
- SSH connection duration.
- Command execution duration.
- Database persistence duration.

---

# 14. Security requirements

Preserve all existing security requirements.

- No hardcoded credentials.
- No passwords in SQLite or YAML.
- SSH host key verification must remain enabled.
- Only approved configured servers can be contacted.
- No arbitrary shell command execution.
- Only approved read-only monitoring commands.
- No automatic restarts.
- Sensitive information must not appear in logs or API responses.
- Use appropriate API authentication before shared deployment.
- Preserve auditability.

The new monitoring engine must not weaken existing SSH security.

---

# 15. Testing requirements

Add comprehensive unit and integration tests.

At a minimum, verify:

1. Starting monitoring creates one job.
2. The API returns before the complete monitoring execution finishes.
3. A second request does not create a duplicate active job.
4. Each configured server is connected to only once per monitoring execution, wherever practical.
5. Process information is collected once and reused for multiple application checks.
6. Agent checks reuse the server SSH session.
7. Server-level command failure is handled correctly.
8. Unreachable servers produce UNKNOWN statuses.
9. Other servers continue monitoring when one server fails.
10. Monitoring results are persisted in SQLite.
11. Previous snapshots remain available.
12. Dashboard GET APIs never call SSH.
13. Dashboard GET APIs never execute remote commands.
14. Switching Streamlit tabs does not initiate monitoring.
15. Monitoring progress is retrieved without SSH.
16. The latest completed timestamp is accurate.
17. Partial monitoring results are preserved.
18. Existing V1 functionality continues working.

Use mocked SSH connections in automated tests.

Do not connect to real infrastructure during automated tests.

Add an explicit test that verifies SSH is not called when the dashboard APIs are invoked.

---

# 16. Implementation phases — mandatory approval

Implement the changes one phase at a time.

Do not implement all phases together.

## Phase 0 — Repository inspection

- Inspect the existing implementation.
- Identify repeated SSH operations.
- Identify the current dashboard API flow.
- Identify database schema limitations.
- Prepare a V2 migration plan.
- Do not modify files.

Ask for my approval.

## Phase 1 — Database design and monitoring job model

- Design monitoring job schema.
- Design snapshot relationship.
- Implement job status tracking.
- Implement database migration strategy.
- Add tests.

Do not change the existing dashboard yet.

## Phase 2 — Centralized server collection engine

- Implement server collector.
- Implement one SSH session per server per job.
- Reuse process snapshots.
- Reuse SSH sessions for agent and server checks.
- Add bounded concurrency.
- Add structured collection results.
- Add tests.

## Phase 3 — Background monitoring job manager

- Implement background execution.
- Implement job creation.
- Implement job status tracking.
- Implement progress tracking.
- Prevent duplicate executions.
- Handle stale jobs after restart.
- Add tests.

## Phase 4 — SQLite snapshot persistence

- Persist collected server results.
- Persist application results.
- Persist agent results.
- Persist log results.
- Persist issues and recommendations.
- Preserve historical snapshots.
- Add tests.

## Phase 5 — FastAPI V2 endpoints

- Implement start monitoring API.
- Implement job status API.
- Implement latest snapshot APIs.
- Implement historical APIs.
- Ensure all dashboard GET endpoints are database-only.
- Preserve V1 APIs.
- Add tests.

## Phase 6 — Dashboard V2 integration

- Refactor Streamlit dashboard.
- Use V2 APIs.
- Add Start Monitoring workflow.
- Add job progress.
- Add last monitoring timestamp on every page.
- Add latest snapshot views.
- Ensure tab navigation does not trigger SSH.
- Add caching and cache invalidation where appropriate.

## Phase 7 — Performance and end-to-end validation

- Validate connection count per server.
- Validate command count.
- Validate monitoring duration.
- Validate dashboard response time.
- Verify database-only navigation.
- Verify partial failures.
- Verify concurrent requests.
- Verify existing functionality.
- Fix identified defects.

---

# 17. Strict Copilot Agent instructions

These are mandatory.

1. Execute Phase 0 first.
2. Do not modify files during Phase 0.
3. Ask for explicit approval before Phase 1.
4. Implement only one approved phase at a time.
5. Wait for my acknowledgement before proceeding to the next phase.
6. Do not remove working V1 functionality.
7. Do not make unrelated changes.
8. Inspect existing code before designing replacements.
9. Reuse existing working components where appropriate.
10. Add unit tests for each phase.
11. Run tests and report actual results.
12. Do not claim performance improvements without measurements.
13. Never execute real infrastructure monitoring without my explicit authorization.
14. Use mocked SSH connections for tests.
15. Keep all credentials out of source code, YAML, database, and logs.
16. Explain important design decisions before implementing major changes.

After each phase, provide:

- Implementation summary.
- Files created.
- Files modified.
- Architecture changes.
- API changes.
- Database changes.
- Tests executed and actual results.
- Manual verification instructions.
- Known limitations.
- Next phase requiring approval.

# START NOW

Start with Phase 0 only.

Inspect the current application and prepare the implementation plan for Monitoring Engine V2.

Do not modify any files.

Ask me:

"Do you approve proceeding with Phase 1 — Database Design and Monitoring Job Model?"
