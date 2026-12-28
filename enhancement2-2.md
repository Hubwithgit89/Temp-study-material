# Infrastructure Monitoring V2.2 — Application Status, Health Summary, Issue Filtering, UI Formatting and History Retention

Act as a Senior Python Architect, FastAPI Developer, Streamlit Developer, Database Engineer, and SRE Specialist.

We have an existing Infrastructure Monitoring application with:

- FastAPI backend.
- Streamlit dashboard.
- Paramiko SSH monitoring.
- YAML-based configuration.
- SQLite database.
- Background monitoring execution.
- Parallel SSH monitoring.
- Monitoring progress tracking.
- Monitoring activity events.
- Execution timeout.
- Application monitoring.
- Infrastructure agent monitoring.
- Server health monitoring.
- Issues and recommendations.
- Monitoring history.

The application is working.

I want to implement five targeted improvements.

**IMPORTANT: Do not redesign the application or change its existing monitoring architecture. These are incremental enhancements. Preserve all existing working functionality.**

Follow a strict phase-by-phase workflow. Inspect the existing code first, implement one approved phase at a time, execute tests, and wait for my approval before continuing.

---

# FEATURE 1 — Introduce PARTIALLY_RUNNING application status

## Current problem

An application can be configured to run across multiple nodes.

For example:

BYCK Service is expected to run on four nodes.

| Node | Expected | Actual |
|---|---|---|
| UAT-APP-01 | Yes | RUNNING |
| UAT-APP-02 | Yes | RUNNING |
| UAT-APP-03 | Yes | DOWN |
| UAT-APP-04 | Yes | DOWN |

Currently, the aggregated application status may become DOWN because some nodes are down.

This is incorrect.

The application is still running on two nodes and may continue handling requests.

## Required status model

Preserve the existing node-level statuses:

- RUNNING
- DOWN
- UNKNOWN
- NOT_APPLICABLE

Introduce a new aggregated application status:

- RUNNING
- PARTIALLY_RUNNING
- DOWN
- UNKNOWN
- NOT_APPLICABLE

## Aggregation rules

Calculate application status based on expected nodes only.

### Rule 1 — RUNNING

If all expected nodes are RUNNING, application status is RUNNING.

Example:

4 expected nodes, 4 running.

Result: RUNNING.

### Rule 2 — PARTIALLY_RUNNING

If at least one expected node is RUNNING, but one or more other expected nodes are DOWN or UNKNOWN, application status should be PARTIALLY_RUNNING.

Example:

4 expected nodes:

- 2 RUNNING
- 2 DOWN

Result: PARTIALLY_RUNNING.

Another example:

- 3 RUNNING
- 1 UNKNOWN

Result: PARTIALLY_RUNNING.

Do not report the application as completely DOWN if at least one expected node is confirmed RUNNING.

### Rule 3 — DOWN

If all expected nodes are confirmed DOWN, application status is DOWN.

Example:

- 4 DOWN
- 0 RUNNING

Result: DOWN.

### Rule 4 — UNKNOWN

If no expected node is confirmed RUNNING and at least one expected node is UNKNOWN, the overall status should be UNKNOWN unless all expected nodes are confirmed DOWN.

Example:

- 2 DOWN
- 2 UNKNOWN

Result: UNKNOWN.

This avoids incorrectly claiming the application is completely down when some nodes could not be checked.

### Rule 5 — NOT_APPLICABLE

If the application has no expected nodes in the configured monitoring scope, return NOT_APPLICABLE.

### Important considerations

- Ignore NOT_APPLICABLE nodes in aggregation.
- Do not count NOT_APPLICABLE nodes as running or down.
- Avoid treating UNKNOWN as DOWN.
- Use the same aggregation logic consistently in APIs, database summaries, and dashboard displays.
- Do not change the underlying node-level status.
- Keep application status calculation in a reusable backend service rather than duplicating logic in Streamlit.

## UI changes

Display:

| Status | Suggested appearance |
|---|---|
| RUNNING | Dark green |
| PARTIALLY_RUNNING | Light green |
| DOWN | Red |
| UNKNOWN | Grey or amber |
| NOT_APPLICABLE | Neutral grey |

Use the same colors consistently across application monitoring, overview cards, tables, and details.

Where useful, display a node availability count.

Example:

`PARTIALLY RUNNING — 2/4 nodes running`

Do not display PARTIALLY_RUNNING as DOWN.

---

# FEATURE 2 — Overall Application Monitoring health indicator

In the Application Monitoring page, add a prominent overall health indicator near the top-right area.

The indicator must represent the health of all configured applications in the selected environment and latest monitoring snapshot.

Use two overall health states:

- HEALTHY
- UNHEALTHY

## Aggregation rules

### HEALTHY

The overall Application Monitoring status should be HEALTHY when all monitored applications are in one of these states:

- RUNNING
- PARTIALLY_RUNNING
- NOT_APPLICABLE

### UNHEALTHY

If at least one application has status DOWN, the overall Application Monitoring status must be UNHEALTHY.

Also consider UNKNOWN.

If no application is DOWN but at least one application is UNKNOWN, the overall status should not be reported as confidently HEALTHY.

For this case, introduce an appropriate additional state such as UNKNOWN, or clearly document another safe representation.

Preferred overall health model:

- HEALTHY: All applicable applications are RUNNING or PARTIALLY_RUNNING.
- UNHEALTHY: At least one applicable application is DOWN.
- UNKNOWN: No DOWN applications exist, but at least one applicable application has UNKNOWN status.
- NOT_APPLICABLE: No applicable applications are configured.

The user's core requirement is that any DOWN application must make the overall status UNHEALTHY.

## UI requirements

Display a top-level summary:

Example:

Application Monitoring

Overall Status: HEALTHY

Applications:
- Running: 8
- Partially Running: 2
- Down: 0
- Unknown: 0
- Not Applicable: 1

If any application is DOWN:

Overall Status: UNHEALTHY.

The summary must use data from the latest completed monitoring snapshot.

It must not trigger SSH or new monitoring.

---

# FEATURE 3 — Temporarily exclude log-related issues and recommendations

## Current problem

Log extraction and log monitoring are currently disabled or not fully enabled.

However, the Issues and Recommendations page may still show log-related issues because log data is missing or unavailable.

This creates unnecessary noise and confusion for users.

## Required changes

For the current release:

1. Do not generate log-related issues or recommendations.
2. Do not display log-related issue records in the Issues and Recommendations page.
3. Do not report missing log files as monitoring failures.
4. Do not report log extraction unavailable as an application health issue.
5. Continue displaying application process issues.
6. Continue displaying infrastructure agent issues.
7. Continue displaying server health issues.
8. Continue displaying useful recovery recommendations.

Examples of issues that should remain:

- Required application process is DOWN.
- Application is PARTIALLY_RUNNING.
- Required infrastructure agent is DOWN.
- Server is unreachable.
- Disk usage exceeds configured threshold.
- CPU usage exceeds configured threshold.
- Memory usage exceeds configured threshold.
- Server reboot correlation indicates a possible application startup failure.

Examples that should be excluded for now:

- Application log contains ERROR.
- Application log file not found.
- Log extraction failed.
- Log monitoring unavailable.

## Future compatibility

We may enable log extraction in a future release.

Therefore:

- Do not delete existing log monitoring implementation.
- Do not remove log database models.
- Do not remove log APIs.
- Do not hardcode permanent exclusion across the whole application.
- Introduce a configuration-controlled feature flag.

Example:

```yaml
features:
  log_monitoring_enabled: false
  log_issue_generation_enabled: false
```

When log monitoring is disabled, log-related issue generation and dashboard display must be skipped.

Design it so these settings can be enabled later without rewriting the application.

Ensure that disabling log issue generation does not affect other monitoring categories.

---

# FEATURE 4 — Fix Last Execution date truncation

## Current problem

In the dashboard, the Last Execution date/time value is being truncated.

It appears with trailing dots because the available UI width is insufficient.

This makes it difficult for users to identify when monitoring last completed.

## Required changes

Inspect the Streamlit dashboard layout and correct the formatting.

Display the timestamp in a compact, readable format.

Preferred format:

`28-Dec-2026 05:30 PM`

Alternatively, use:

`28 Dec 2026, 5:30 PM`

Requirements:

1. Display the complete date and time.
2. Avoid text truncation.
3. Use a suitable column width.
4. Adjust label/value layout if necessary.
5. Ensure the timestamp is readable on normal laptop screens.
6. Keep consistent formatting across dashboard pages.
7. Use the actual persisted monitoring completion timestamp.
8. Respect the configured application timezone.
9. Do not use the current page-load timestamp as the monitoring timestamp.
10. Handle missing timestamps gracefully.

Create a reusable date formatting utility if one does not already exist.

Avoid changing unrelated dashboard layouts.

---

# FEATURE 5 — Retain only the latest 10 monitoring history records

## Current problem

The SQLite database continuously accumulates monitoring history.

For this development version, I want to retain only the latest 10 monitoring execution histories.

Older monitoring executions should be automatically deleted.

## Required behavior

Whenever a new monitoring execution reaches a terminal state and its history is persisted:

1. Identify the latest 10 monitoring execution records.
2. Retain those records.
3. Delete monitoring executions older than those 10.
4. Automatically clean up associated historical records that are exclusively owned by the deleted executions.

Example:

Current history:

| Job | Date |
|---|---|
| Job 11 | Latest |
| Job 10 | Previous |
| Job 9 | Previous |
| ... | ... |
| Job 2 | Older |
| Job 1 | Oldest |

After cleanup:

Retain Job 11 through Job 2.

Delete Job 1 and all dependent historical data owned exclusively by Job 1.

## Important database requirements

- Retain exactly the latest 10 monitoring executions, or fewer if fewer than 10 exist.
- Sort using the actual monitoring execution timestamp.
- Do not delete the currently running monitoring job.
- Do not delete a job while its collection is still running.
- Clean up related server results.
- Clean up related application results.
- Clean up related agent results.
- Clean up related log results.
- Clean up related issues.
- Clean up related activity events.
- Clean up other job-owned historical records where applicable.
- Use proper database transactions.
- Avoid deleting shared configuration or reference data.
- Ensure foreign key relationships and cascade behavior are correct.
- Preserve the latest completed monitoring snapshot.
- Handle cleanup errors without corrupting monitoring results.

## Cleanup timing

Perform cleanup automatically after a new monitoring execution reaches a terminal state and its results are safely persisted.

Use a reusable history retention service.

Example responsibility:

`MonitoringHistoryRetentionService`

Suggested method:

`retain_latest_executions(limit=10)`

Make the retention limit configurable.

Example:

```yaml
monitoring:
  history_retention_count: 10
```

Do not execute a full database cleanup every time a user opens a dashboard page.

Add tests to verify:

- 11 jobs result in 10 retained jobs.
- 15 jobs result in 10 retained jobs.
- A RUNNING job is never deleted.
- Dependent historical records are deleted correctly.
- Recent snapshots remain accessible.
- Cleanup failure does not corrupt newly collected monitoring results.

---

# CROSS-CUTTING REQUIREMENTS

## Backend architecture

- Preserve FastAPI architecture.
- Preserve existing V2 APIs.
- Reuse existing services.
- Implement reusable status aggregation logic.
- Avoid duplicating business rules.
- Preserve existing SSH and monitoring collection behavior.
- Keep dashboard APIs database-driven.
- Do not trigger SSH from dashboard GET requests.

## Database

- Inspect current SQLite models before modifying them.
- Prefer backward-compatible changes.
- Use migrations or a safe schema upgrade mechanism if required.
- Preserve existing monitoring data where possible.
- Ensure deletion of old histories is transactionally safe.

## Frontend

- Preserve the current professional dashboard design.
- Use consistent status colors.
- Do not add unnecessary visual components.
- Make the overall health indicator easy to identify.
- Ensure the last execution timestamp is fully visible.
- Avoid unnecessary dashboard reruns.

## Performance

- Status aggregation should be performed efficiently.
- Do not fetch all historical records just to calculate the latest summary.
- Add appropriate indexes if required.
- Avoid expensive queries on every dashboard page load.
- Cleanup should run only after a monitoring job finishes, not during dashboard navigation.

## Testing

Use automated tests for all business logic.

At a minimum, test:

1. All expected nodes RUNNING → RUNNING.
2. Some RUNNING and some DOWN → PARTIALLY_RUNNING.
3. Some RUNNING and some UNKNOWN → PARTIALLY_RUNNING.
4. All expected nodes DOWN → DOWN.
5. No RUNNING and mixed DOWN/UNKNOWN → UNKNOWN.
6. All nodes NOT_APPLICABLE → NOT_APPLICABLE.
7. Any application DOWN → overall application health UNHEALTHY.
8. Any application UNKNOWN without DOWN → overall application health UNKNOWN.
9. RUNNING and PARTIALLY_RUNNING only → overall application health HEALTHY.
10. Log-related issues are excluded when the feature flag is disabled.
11. Application, agent, and server issues remain visible.
12. Date formatting produces a complete readable timestamp.
13. The timestamp uses the actual monitoring completion time.
14. History retention keeps only the latest 10 terminal monitoring executions.
15. A running job is not deleted.
16. Associated records are cleaned up correctly.
17. Existing V2 APIs and dashboard functionality continue working.
18. No dashboard GET API initiates SSH monitoring.

Run the relevant test suite after every implementation phase.

Do not claim tests passed unless they were actually executed.

---

# IMPLEMENTATION PHASES — MANDATORY APPROVAL

## Phase 0 — Existing implementation inspection

Inspect:

- Application status aggregation logic.
- Application monitoring APIs.
- Overall application monitoring dashboard.
- Issues and recommendations generation.
- Log feature configuration.
- Last execution date display.
- SQLite monitoring history models.
- Existing history cleanup functionality.
- Existing tests.

Do not modify any files.

Present your findings and implementation plan.

Ask for my approval.

## Phase 1 — Application node status aggregation

Implement:

- PARTIALLY_RUNNING status.
- Correct expected-node aggregation.
- UNKNOWN handling.
- Consistent backend and frontend status mapping.
- Node availability count.

Add unit tests.

Do not change overall health summary yet.

## Phase 2 — Overall application health indicator

Implement:

- HEALTHY.
- UNHEALTHY.
- UNKNOWN.
- NOT_APPLICABLE.

Add the top-level Application Monitoring health indicator.

Add unit tests.

## Phase 3 — Log-related issue filtering

Implement configuration-controlled log issue generation and display.

Preserve future log monitoring compatibility.

Add tests.

## Phase 4 — Last execution date formatting

Fix date truncation.

Implement reusable timestamp formatting if needed.

Verify on normal laptop screen sizes.

## Phase 5 — Automatic history retention

Implement configurable latest-10 monitoring execution retention.

Implement safe transactional cleanup of associated historical data.

Add database tests.

## Phase 6 — Integration and regression testing

Verify:

- All new status calculations.
- Overall application health.
- Issue filtering.
- Date formatting.
- Automatic history cleanup.
- Existing V2 monitoring engine.
- Dashboard navigation.
- Database consistency.
- API compatibility.
- No SSH execution during dashboard navigation.

---

# STRICT COPILOT AGENT RULES

1. Start with Phase 0.
2. Do not modify files in Phase 0.
3. Inspect existing code before implementing.
4. Implement only one phase at a time.
5. Wait for my explicit approval before the next phase.
6. Do not break existing V2 functionality.
7. Do not introduce unrelated refactoring.
8. Do not delete existing log monitoring functionality.
9. Do not delete historical records except through the configured retention policy.
10. Do not delete running monitoring jobs.
11. Do not trigger SSH from dashboard GET APIs.
12. Add unit tests for every phase.
13. Run tests and report actual results.
14. Explain all important code and database changes.

After each phase, provide:

- Implementation summary.
- Files created and modified.
- Business logic changes.
- API changes.
- Database changes, if any.
- Tests executed and actual results.
- Manual verification instructions.
- Known limitations.
- Next phase requiring approval.

# START NOW

Start Phase 0 — inspect the current application.

Do not modify files.

Prepare the implementation plan and ask:

"Do you approve proceeding with Phase 1 — Application Node Status Aggregation?"
