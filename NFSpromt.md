# Enhancement: Special Broadcom NFS Server Group Monitoring

Act as a senior Python backend architect and monitoring-system engineer. Enhance the existing Infrastructure Monitoring Tool to support a special category of servers, initially the Broadcom NFS server pair:

- NFS1U
- NFS2U

This category has different monitoring rules for agents and application services compared with normal application servers.

## Important instructions

1. First inspect the existing project architecture, configuration files, database models, monitoring engine, APIs, and dashboard.
2. Do not immediately modify code.
3. Identify how normal servers, applications, services, and agents are currently configured and monitored.
4. Propose an implementation plan that fits the existing architecture.
5. Implement one phase at a time.
6. After each phase, run relevant tests and report changed files, implementation details, and test results.
7. Stop and wait for my explicit approval before proceeding to the next phase.
8. Preserve all existing monitoring functionality for normal servers.
9. Do not hardcode NFS-specific logic throughout the application. Use a configurable server-group/category design wherever practical.

---

## 1\. Introduce a special server group

Introduce a configurable server category/group, initially named:

`BROADCOM_NFS`

Its initial members are:

- NFS1U
- NFS2U

The configuration should support identifying these servers as members of the same logical group.

The monitoring engine must understand that these two servers have special service-monitoring rules.

Keep the existing normal-server monitoring behaviour unchanged.

Do not assume that all servers in the infrastructure belong to this category. Other servers must continue using their existing monitoring rules.

## 2\. Agent monitoring rules – mandatory on both servers

Agents are common infrastructure components.

For example, assume there are four configured agents:

- Agent A
- Agent B
- Agent C
- Agent D

These are illustrative names. I will provide the actual agent list and process patterns separately.

**Every configured agent must be running independently on both NFS1U and NFS2U.**

Example:

| Agent | NFS1U | NFS2U | Expected result |
| --- | --- | --- | --- |
| Agent A | RUNNING | RUNNING | HEALTHY |
| Agent B | RUNNING | DOWN | UNHEALTHY |
| Agent C | DOWN | RUNNING | UNHEALTHY |
| Agent D | DOWN | DOWN | UNHEALTHY |

Important rules:

- Do not aggregate agent status across the pair using the singleton-service logic.
- An agent running on NFS1U does not compensate for the same agent being down on NFS2U.
- Display agent status separately for each server.
- The dashboard should clearly identify which server has the missing or failed agent.
- Preserve existing agent-level issue and recommendation generation.
- Agent monitoring must continue to use the existing process-detection and monitoring mechanisms.

## 3\. Application service monitoring rules – singleton across both servers

The application services have a different architecture.

Services such as the following may be configured:

- NAME service
- Email service
- Repo service
- RPC service
- Global RPC service
- NDM service

This is an illustrative list. The actual service list and process patterns will be provided separately.

These services are designed to run as a single instance across the NFS1U/NFS2U pair.

Therefore:

**Exactly one running instance across the two servers is the expected healthy state.**

Apply these rules:

| NFS1U | NFS2U | Aggregate service status | Meaning |
| --- | --- | --- | --- |
| RUNNING | DOWN | RUNNING | One valid instance |
| DOWN | RUNNING | RUNNING | One valid instance |
| DOWN | DOWN | DOWN | No instance running |
| RUNNING | RUNNING | DUPLICATE\_RUNNING | More than one instance |
| UNKNOWN | RUNNING | RUNNING | One confirmed instance; one unknown |
| UNKNOWN | DOWN | UNKNOWN | Cannot confirm whether an instance exists |
| UNKNOWN | UNKNOWN | UNKNOWN | Cannot determine service state |

Additional rules:

- A service running on either NFS1U or NFS2U must be considered RUNNING if exactly one instance is confirmed.
- Do not mark the service DOWN simply because it is not running on one of the two servers.
- If the same service is detected on both servers, flag `DUPLICATE_RUNNING`.
- Duplicate instances are a monitoring issue and must be visible in the dashboard.
- Do not automatically stop or restart duplicate processes.
- Preserve node-level process information so that users can identify where each instance is running.
- Do not confuse a singleton service with an agent. Their aggregation rules are different.

For UNKNOWN cases, never claim that exactly one instance exists when an additional instance cannot be ruled out.

## 4\. Application monitoring dashboard changes

Introduce a clear view for the Broadcom NFS group.

For each configured service, show:

- Service name
- NFS1U status
- NFS2U status
- Aggregate service status
- Number of confirmed running instances
- Duplicate-instance warning, if applicable
- Last monitoring execution timestamp

Suggested aggregate statuses:

- RUNNING
- DOWN
- UNKNOWN
- DUPLICATE\_RUNNING

Use consistent colours and status badges following the existing dashboard design.

`DUPLICATE_RUNNING` must be visually distinct and treated as an unhealthy condition.

The user should be able to identify immediately:

- Which services are running correctly.
- Which services are down on both servers.
- Which services are running on both servers unexpectedly.
- Which services have insufficient monitoring information.

## 5\. Agent monitoring dashboard changes

For the same NFS server group, display all configured agents separately for NFS1U and NFS2U.

Example:

| Agent | NFS1U | NFS2U | Overall |
| --- | --- | --- | --- |
| Agent A | RUNNING | RUNNING | HEALTHY |
| Agent B | RUNNING | DOWN | UNHEALTHY |
| Agent C | DOWN | RUNNING | UNHEALTHY |

An agent is HEALTHY only when it is confirmed RUNNING on both servers.

An UNKNOWN status on either server must not be silently treated as healthy.

Keep this separate from the singleton service aggregation.

## 6\. Configuration design

Inspect the existing YAML configuration structure and extend it without breaking existing configuration files.

The design should support:

- Server categories/groups.
- Group membership.
- Group-specific service aggregation rules.
- Group-specific agent monitoring rules.
- Configurable service definitions and process patterns.
- Configurable common agent definitions and process patterns.

Use a logical structure similar to the following as a design reference, adapting it to the existing schema:

``` yaml
server_groups:
  BROADCOM_NFS:
    members:
      - NFS1U
      - NFS2U

    service_monitoring:
      aggregation_strategy: SINGLETON_ACROSS_GROUP
      expected_running_instances: 1
      duplicate_detection_enabled: true

    agent_monitoring:
      aggregation_strategy: REQUIRED_ON_EVERY_SERVER

    services:
      - name: NDM
        process_pattern: "<actual-process-pattern>"

      - name: NAME
        process_pattern: "<actual-process-pattern>"

    agents:
      - name: "<agent-name>"
        process_pattern: "<actual-process-pattern>"
```

This is only an example. Inspect the existing configuration and choose a backward-compatible implementation.

Do not invent actual process patterns or agent names.

Keep the service list and agent list independently configurable.

## 7\. Issue and recommendation generation

Generate issues for the following conditions:

**Services**

- Service DOWN on both servers.
- Service running on both servers (`DUPLICATE_RUNNING`).
- Service status UNKNOWN where monitoring cannot establish the expected state.

**Agents**

- Any mandatory agent DOWN on either server.
- Any mandatory agent UNKNOWN on either server.

Recommendations should identify the affected server and service/agent.

Examples:

- `NDM service is running on both NFS1U and NFS2U. Expected exactly one running instance.`
- `Agent B is DOWN on NFS2U. This agent is mandatory on both NFS servers.`

These are recommendations only. Do not introduce automatic remediation.

## 8\. Preserve existing monitoring architecture

The implementation must integrate with the existing monitoring engine.

Important constraints:

- Do not create separate SSH connections for dashboard pages.
- Reuse the existing monitoring execution and collected process information.
- Do not introduce SSH execution from dashboard GET requests.
- Use the existing background monitoring job architecture.
- Preserve monitoring history and snapshot behaviour.
- Keep normal-server application aggregation unchanged.
- Do not break existing agent monitoring.
- Avoid duplicating SSH process collection.
- Maintain existing logging, timeout, concurrency, and retention mechanisms.
- Use safe database transactions and independent database sessions for worker threads where required.

## 9\. Testing requirements

Add automated tests for:

### Singleton service aggregation

- Service running only on NFS1U.
- Service running only on NFS2U.
- Service down on both.
- Service running on both.
- One running and one UNKNOWN.
- Both UNKNOWN.
- Correct duplicate-instance issue generation.

### Mandatory agent aggregation

- Agent running on both servers.
- Agent down only on NFS1U.
- Agent down only on NFS2U.
- Agent down on both.
- Agent UNKNOWN on either server.

### Regression

- Existing normal-server application aggregation remains unchanged.
- Existing normal-server agent monitoring remains unchanged.
- Existing APIs continue working.
- Dashboard uses persisted monitoring results and does not trigger SSH.
- Existing history, progress, timeout, and concurrency functionality continues working.

---

## 10\. Implementation phases – approval required

**Phase 0 – Inspection and design only**
Inspect the existing implementation. Identify the files and models that need modification. Propose the configuration schema, aggregation design, and API/dashboard changes. Do not modify code.

**Phase 1 – Configuration and server grouping**
Introduce the configurable Broadcom NFS group and backward-compatible configuration loading. Add validation and tests.

**Phase 2 – Singleton service aggregation**
Implement the group-level service aggregation, duplicate detection, and unit tests.

**Phase 3 – Mandatory agent monitoring**
Implement the requirement that every configured agent must run on both NFS servers. Add tests.

**Phase 4 – Backend integration and issue generation**
Integrate the new rules with existing monitoring snapshots, APIs, issues, and recommendations.

**Phase 5 – Dashboard updates**
Introduce the NFS group service and agent views with server-level and aggregate statuses.

**Phase 6 – Full regression and validation**
Run the full test suite. Verify normal-server behaviour, NFS behaviour, monitoring execution, dashboard performance, and history persistence.

After completing each phase:

1. Explain what was implemented.
2. List modified files.
3. Show tests executed and results.
4. Identify any outstanding issues.
5. Stop and wait for my explicit approval.

Start with Phase 0 only. Do not implement Phase 1 until I approve the design.
