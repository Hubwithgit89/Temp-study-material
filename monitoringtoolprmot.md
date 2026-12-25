# Master Prompt: Enterprise Infrastructure Monitoring Tool

Act as a **Senior Python Architect, DevOps Engineer, Site Reliability Engineer (SRE), and Enterprise Security Engineer**.

I want you to build an enterprise-grade Infrastructure Monitoring Tool for internal application infrastructure.

You must work as an autonomous coding agent, but follow a strict **phase-by-phase approval workflow**. Do not implement the entire application in one go.

---

## 1. Product objective

Build a centralized web-based infrastructure monitoring application that allows our support and development teams to monitor application services, infrastructure agents, Linux servers, and application logs across environments.

The initial release will monitor **UAT only**.

The application should eventually provide:

- Centralized monitoring of application services across multiple Linux nodes.
- Infrastructure agent monitoring across multiple servers.
- Linux server health monitoring.
- Application log monitoring.
- Historical monitoring information.
- Issue identification and recovery recommendations.
- A professional browser-based dashboard.

The initial release must use deterministic monitoring logic. Do not integrate an external LLM or AI service.

We may introduce agentic AI in a future version after internal organizational approvals.

## 2. Existing environment and infrastructure

Our infrastructure contains approximately:

- 25–30 application services.
- Environments: SIT, UAT, and Production.
- Each application may run across 1–4 or more Linux nodes.
- Some applications may run on AWS ECS or OpenShift.
- Dependencies may include Logic Server, Application Server, AH Server, and other infrastructure components.

Infrastructure agents include:

- CyberArk
- AutoSys
- uDeploy
- Other infrastructure-specific agents.

A server reboot may result in an application process or infrastructure agent not restarting correctly.

Currently, engineers manually connect to Linux servers using an SSH client and execute commands such as:

`ps -ef | grep -i service-name`

The objective is to eliminate this manual monitoring process.

## 3. Technology stack

Use the following stack:

| Component | Technology |
|---|---|
| Backend | Python FastAPI |
| Frontend | Streamlit |
| SSH connectivity | Paramiko |
| Configuration | YAML |
| Database | SQLite initially |
| ORM | SQLAlchemy |
| Scheduling | APScheduler |
| Validation | Pydantic |
| Dashboard charts | Plotly |
| Testing | Pytest |
| API documentation | FastAPI Swagger |

The application must be modular, maintainable, testable, and suitable for future deployment on an approved internal Linux server.

## 4. Current project status — IMPORTANT

Development is happening on a Windows 11 laptop.

Project directory:

`C:\InfrastructureMonitor`

Python virtual environment is already created and dependencies are installed.

The FastAPI application is already implemented and working.

Existing functionality includes:

- FastAPI application startup.
- Health endpoint.
- Environment endpoint.
- Monitoring status endpoint.
- Swagger documentation.

The SSH connectivity implementation is also completed and verified.

Existing SSH implementation includes:

- `backend/ssh/ssh_manager.py`
- `backend/api/ssh_api.py`
- SSH router registered in `backend/main.py`.
- Paramiko-based SSH connectivity.
- Manual username/password authentication.
- SSH host key verification using known_hosts.
- Successful connection to a UAT Linux server.
- Successful retrieval of hostname, uptime, and OS information.

**Preserve this working implementation. Do not unnecessarily recreate or replace it.**

First inspect the existing repository and understand the current implementation before making changes.

Do not ask me to repeat the setup or recreate existing files.

## 5. Required application architecture

Use a clean modular architecture. Extend the existing structure where appropriate.

Suggested structure:

```text
InfrastructureMonitor/
│
├── backend/
│   ├── main.py
│   ├── api/
│   ├── config/
│   ├── ssh/
│   ├── monitoring/
│   │   ├── server_monitor.py
│   │   ├── service_monitor.py
│   │   ├── agent_monitor.py
│   │   ├── log_monitor.py
│   │   └── health_analyzer.py
│   ├── database/
│   ├── models/
│   ├── schemas/
│   ├── security/
│   └── utils/
│
├── dashboard/
│   ├── app.py
│   └── pages/
│
├── config/
│   ├── environments.yaml
│   └── monitoring.yaml
│
├── tests/
│
├── logs/
│
├── requirements.txt
└── README.md
```

You may improve this structure if there is a clear architectural reason. Explain any significant structural changes before implementing them.

## 6. Configuration-driven monitoring

Do not hardcode application names, hostnames, process names, or infrastructure agent names in Python code.

All monitoring targets must be configurable through YAML.

The configuration should support:

- Environment name.
- Application name.
- Application description.
- Application nodes.
- Hostname or IP.
- SSH port.
- Process detection patterns.
- Expected process count.
- Whether the application is expected to run.
- Infrastructure agent name.
- Agent installation/application server.
- Agent applicability.
- Monitoring interval.
- Log file locations.
- Configurable log keywords.

Example configuration (illustrative only):

```yaml
environments:
  - name: UAT
    enabled: true

    applications:
      - name: DEALER_SERVICE
        description: Dealer application service

        nodes:
          - hostname: uat-app-01
            expected: true
            process_patterns:
              - "dealer-service"

          - hostname: uat-app-02
            expected: true
            process_patterns:
              - "dealer-service"

          - hostname: uat-app-03
            expected: false
            process_patterns:
              - "dealer-service"

    agents:
      - name: CYBERARK
        servers:
          - hostname: uat-app-01
            applicability: REQUIRED

          - hostname: uat-app-02
            applicability: NOT_APPLICABLE

      - name: AUTOSYS
        servers:
          - hostname: uat-app-01
            applicability: REQUIRED
```

This is only an example. Design a flexible configuration schema that can support many applications and servers.

Validate configuration at application startup and report meaningful validation errors.

Never store SSH passwords in YAML files.

## 7. Monitoring status model

Use these statuses consistently across the application:

**RUNNING**

The application or agent is running as expected.

**DOWN**

The application or agent is expected to run, but monitoring confirms it is not running.

**NOT_APPLICABLE**

The application or agent is not expected to run on that particular server.

**UNKNOWN**

The server cannot be reached, SSH fails, a command fails, or the result is inconclusive.

Important:

If a server is unreachable, do not mark all its applications and agents as DOWN.

Display UNKNOWN instead.

The monitoring engine must distinguish between:

- Application expected to run.
- Application not expected to run.
- Application running.
- Application not running.
- Server unreachable.
- Monitoring command failed.

Support configurable expected process counts where appropriate.

## 8. Functional requirements

### Module A: Linux server monitoring

For each configured UAT server, collect:

- Hostname.
- Server reachability.
- Operating system.
- Uptime.
- Last reboot information.
- CPU utilization.
- Memory utilization.
- Disk utilization.
- SSH connectivity status.

Display server-level health information.

### Module B: Application service monitoring

Monitor each application across all configured nodes.

For example:

| Application | Node | Expected | Status |
|---|---|---|---|
| DEALER_SERVICE | UAT-APP-01 | Yes | RUNNING |
| DEALER_SERVICE | UAT-APP-02 | Yes | DOWN |
| DEALER_SERVICE | UAT-APP-03 | No | NOT_APPLICABLE |

Use safe process detection methods such as `pgrep -af` or appropriate alternatives.

Avoid matching the monitoring command itself.

Support multiple process patterns and expected process counts.

Make the process detection strategy configurable so future applications using systemd or other deployment models can be supported.

### Module C: Infrastructure agent monitoring

Monitor infrastructure agents independently of application services.

Examples:

- CyberArk.
- AutoSys.
- uDeploy.
- Other configurable agents.

Display agent status per server.

Support:

- REQUIRED.
- OPTIONAL.
- NOT_APPLICABLE.

A missing REQUIRED agent should be identified as an issue.

An OPTIONAL agent should not generate a critical issue simply because it is absent.

### Module D: Log monitoring

Allow configurable log file locations for each application.

Monitor recent log entries for configurable keywords such as:

- ERROR
- FATAL
- Exception
- Connection refused
- OutOfMemory
- Failed
- Timeout

Provide:

- Recent log entries.
- Error count.
- Warning count.
- Latest error timestamp.
- Relevant application and server information.

Limit log retrieval to a configurable number of lines and avoid downloading entire log files.

Do not expose passwords, tokens, or other secrets in dashboard logs.

### Module E: Historical monitoring

Store monitoring results in SQLite initially.

Maintain:

- Monitoring execution timestamp.
- Environment.
- Application.
- Node.
- Agent.
- Server.
- Status.
- Error details.
- Execution duration.

Support historical status and incident analysis.

Design database models so that a future migration to PostgreSQL is possible.

### Module F: Issue analysis and recovery recommendations

Identify issues such as:

- Application process missing.
- Required agent not running.
- Server unreachable.
- High CPU utilization.
- High memory utilization.
- Disk utilization above configured threshold.
- Recent server reboot followed by an application being DOWN.
- Application log errors.

Provide a human-readable recommendation.

Examples:

- Application is expected to run on UAT-APP-02 but no matching process was found.
- Required CyberArk agent is not running on UAT-APP-01.
- Server was recently rebooted and the application has not recovered.
- Disk utilization has exceeded the configured threshold.

**Important: Do not automatically restart applications, agents, or servers.**

Recovery must remain a manual operation performed by an authorized engineer.

The initial version should be read-only.

## 9. Dashboard requirements

Build a professional, clean, responsive Streamlit dashboard.

It should have the following pages.

### Page 1: Infrastructure overview

Display:

- Total configured servers.
- Reachable servers.
- Unreachable servers.
- Total applications.
- Running applications.
- Applications DOWN.
- Total infrastructure agents.
- Agents DOWN.
- Critical issues.
- Last monitoring execution.

Use clear visual status indicators.

### Page 2: Application monitoring

Display an application-wise view.

For example:

| Application | Node 1 | Node 2 | Node 3 | Overall |
|---|---|---|---|---|
| Dealer Service | RUNNING | DOWN | RUNNING | DEGRADED |
| Payment Service | RUNNING | RUNNING | RUNNING | HEALTHY |

Clicking an application should display node-level details.

### Page 3: Infrastructure agents

Display agents and their status across configured servers.

Example:

| Agent | UAT-APP-01 | UAT-APP-02 | UAT-APP-03 |
|---|---|---|---|
| CyberArk | RUNNING | RUNNING | NOT_APPLICABLE |
| AutoSys | RUNNING | DOWN | RUNNING |
| uDeploy | RUNNING | NOT_APPLICABLE | RUNNING |

### Page 4: Server monitoring

Display CPU, memory, disk, uptime, last reboot, and reachability.

### Page 5: Application logs

Display recent errors and warnings with filtering by application, server, and time.

### Page 6: Issues and recommendations

Display all detected issues, severity, affected component, server, timestamp, and suggested next steps.

Include a manual refresh option and show when data was last refreshed.

Do not make the dashboard execute arbitrary shell commands.

## 10. Security requirements

This is an internal banking infrastructure monitoring tool. Security is critical.

Follow these requirements:

1. Never hardcode credentials.
2. Never store SSH passwords in YAML or SQLite.
3. Accept credentials through a controlled authentication mechanism.
4. Never log passwords or sensitive request data.
5. Use SSH host key verification.
6. Reject unknown or mismatched SSH host keys.
7. Use connection and command timeouts.
8. Use only predefined, read-only monitoring commands.
9. Do not allow arbitrary shell command execution through API requests.
10. Do not implement automatic restart functionality.
11. Bind the local development API to `127.0.0.1`.
12. Validate all configuration inputs.
13. Restrict SSH targets to configured and approved hosts.
14. Add authentication and role-based authorization before shared deployment.
15. Maintain an audit trail for monitoring and any future manual recovery actions.
16. Do not expose infrastructure credentials or sensitive internal details in API responses.

For shared deployment, explicitly identify any additional security controls required by the organization's infrastructure and security teams.

## 11. Monitoring execution design

Monitoring should eventually run periodically through APScheduler.

Support:

- Configurable monitoring interval.
- Manual monitoring trigger.
- Scheduled monitoring.
- Execution history.
- Error handling.
- Connection timeouts.
- Controlled concurrency.
- Retry/backoff where appropriate.
- Last successful monitoring timestamp.

Do not let one unreachable server block monitoring of all other servers.

Use a safe approach for concurrent SSH connections.

Ensure results clearly distinguish current status from stale historical data.

## 12. Future AI and agentic AI architecture

Do not implement AI now.

However, design the application with clean service boundaries so that agentic AI can be added later.

The future objective is to allow an engineer to ask:

"Is UAT healthy?"

The future system should be able to:

1. Inspect all configured UAT applications.
2. Check all application nodes.
3. Inspect infrastructure agents.
4. Check server health.
5. Analyze recent logs.
6. Correlate server reboots and application failures.
7. Identify the most likely problem.
8. Suggest recovery actions.
9. Explain the evidence behind its recommendation.

Any future AI agent must interact with controlled backend tools and APIs, not arbitrary SSH commands.

Keep the current monitoring engine independent of any LLM.

---

# 13. Implementation roadmap and mandatory approval workflow

Implement the project using the following phases.

### Phase 0 — Existing project inspection and implementation plan

- Inspect the existing repository.
- Read all existing Python files.
- Understand the working FastAPI and SSH implementation.
- Inspect installed dependencies.
- Identify missing directories and files.
- Identify architectural improvements.
- Prepare a proposed implementation plan.

Do not modify any files in Phase 0.

Present your findings and ask for my approval.

### Phase 1 — Configuration management

- Create YAML configuration structure.
- Create Pydantic configuration models.
- Implement configuration loading.
- Implement validation.
- Support UAT applications, nodes, and agents.
- Add example configuration with dummy values.
- Add unit tests.

### Phase 2 — SSH infrastructure and security hardening

- Review and improve the existing SSH manager.
- Preserve the working connectivity implementation.
- Add safe connection management.
- Add approved-host validation.
- Improve timeout and error handling.
- Ensure credentials are never persisted or logged.
- Add tests using mocked SSH connections.

### Phase 3 — Linux server monitoring

- Implement hostname and OS monitoring.
- Implement uptime and last reboot monitoring.
- Implement CPU, memory, and disk monitoring.
- Implement reachability status.
- Add server health APIs.
- Add unit tests.

### Phase 4 — Application process monitoring

- Implement configurable process detection.
- Monitor applications across multiple nodes.
- Support expected process counts.
- Implement RUNNING, DOWN, NOT_APPLICABLE, and UNKNOWN.
- Implement application-wise aggregated status.
- Add tests.

### Phase 5 — Infrastructure agent monitoring

- Implement configurable agent monitoring.
- Support REQUIRED, OPTIONAL, and NOT_APPLICABLE.
- Monitor agents across multiple servers.
- Add tests.

### Phase 6 — Log monitoring

- Implement configurable log file monitoring.
- Retrieve recent log lines.
- Identify configurable error and warning patterns.
- Add tests.

### Phase 7 — Database and monitoring history

- Implement SQLAlchemy models.
- Implement SQLite persistence.
- Store monitoring results.
- Retrieve historical monitoring data.
- Add tests.

### Phase 8 — Scheduling and issue analysis

- Implement APScheduler.
- Support periodic and manual monitoring.
- Implement issue detection.
- Implement recovery recommendations.
- Implement reboot correlation.
- Add tests.

### Phase 9 — Streamlit dashboard

- Implement infrastructure overview.
- Implement application monitoring.
- Implement agent monitoring.
- Implement server monitoring.
- Implement log monitoring.
- Implement issues and recommendations.
- Connect the dashboard to FastAPI.
- Add appropriate loading, error, and empty states.

### Phase 10 — End-to-end testing and deployment readiness

- Run the complete test suite.
- Fix defects.
- Verify security controls.
- Verify API and dashboard integration.
- Add startup instructions.
- Add configuration documentation.
- Add deployment instructions for an approved internal Linux server.
- Document operational limitations and security prerequisites.

---

# 14. STRICT RULES FOR COPILOT AGENT

These rules are mandatory.

1. Work on exactly one phase at a time.
2. Never proceed to the next phase without my explicit approval.
3. At the beginning, execute Phase 0 only.
4. Do not make code changes during Phase 0.
5. After completing Phase 0, present the findings and proposed Phase 1 implementation.
6. Wait for my explicit acknowledgement, such as "APPROVE PHASE 1".
7. After approval, implement only that phase.
8. Do not silently skip any phase.
9. Do not make unrelated refactoring changes.
10. Preserve working functionality.
11. Follow clean code, SOLID principles, separation of concerns, and dependency injection where appropriate.
12. Add appropriate unit tests for every phase.
13. Run relevant tests after implementation.
14. Fix errors introduced by your changes before declaring a phase complete.
15. Do not claim tests passed unless you actually executed them.
16. Do not invent successful SSH results.
17. Use mock data or mocked SSH connections for unit tests.
18. Do not access real infrastructure unless I explicitly authorize a particular integration test.
19. Never request actual passwords or secrets in chat.
20. If a requirement is ambiguous, ask me before implementing a potentially significant architectural decision.

## 15. Required response after every phase

After completing each approved phase, report:

**1. Implementation summary**
- What was implemented?
- What functionality is available?

**2. Files changed**
- List newly created files.
- List modified files.
- Briefly explain important changes.

**3. Technical design**
- Explain important design decisions.
- Explain how the new components integrate with existing code.

**4. Testing**
- Tests executed.
- Actual test results.
- Any tests not executed and why.

**5. Manual verification**
- Exact PowerShell commands.
- API endpoints to verify.
- Expected results.

**6. Known limitations**
- Anything incomplete.
- Any security considerations.

**7. Approval request**
- State the next phase.
- Wait for my explicit approval.

---

# START NOW

Start with **Phase 0 — Existing project inspection and implementation plan only**.

Inspect the current repository and understand the working FastAPI and SSH implementation.

Do not modify any files yet.

Once inspection is complete, show me the findings and ask:

"Do you approve proceeding with Phase 1 — Configuration Management?"

Wait for my acknowledgement before making any code changes.
