# New Add-on Feature: Ad-hoc Command Console

Act as a senior full-stack Python engineer and infrastructure monitoring architect.

I want to introduce a completely separate page in the existing Infrastructure Monitoring Tool called:

**Ad-hoc Command Console**

This is an additional feature for manually executing diagnostic commands on selected UAT Linux servers through SSH and viewing the output server by server.

This feature must be independent of the existing automated monitoring pages.

## Critical implementation instructions

1. First inspect the complete existing project architecture.
2. Identify the existing server inventory, YAML configuration, SSH connection implementation, authentication handling, backend APIs, frontend navigation, and UI framework.
3. Reuse the existing server inventory and secure SSH infrastructure wherever possible.
4. Do not modify or break existing monitoring pages, monitoring jobs, application monitoring, agent monitoring, history, or dashboards.
5. Add this as a completely separate navigation tab/page.
6. Implement both backend and frontend.
7. Do not create duplicate server configurations or duplicate SSH implementations.
8. Implement one phase at a time.
9. Run relevant tests after every phase.
10. Stop and wait for my explicit approval before moving to the next phase.

---

## 1. New navigation tab

Add a new navigation item:

**Ad-hoc Command Console**

It must open a separate page.

Do not replace or modify the existing Application Monitoring, Agent Monitoring, Server Monitoring, Logs, History, or other existing pages.

The new page should have its own frontend component/page and dedicated backend API endpoints.

The new feature must not automatically execute commands when:
- Opening the page.
- Switching tabs.
- Selecting or deselecting servers.
- Refreshing the page.

Commands must execute only when the user explicitly clicks the Execute button.

## 2. Server selection – left-hand panel

Display the existing configured UAT server inventory in a read-only server selection panel.

Important requirements:

- Read servers from the existing application configuration/server inventory.
- Do not create another server list.
- Display only unique servers.
- Remove duplicate server entries even if the same server is mapped under multiple applications.
- Show the server hostname/name clearly.
- Each server must have a checkbox.
- Users can select multiple servers.
- Users can deselect servers individually.
- Provide Select All and Clear Selection controls.
- Display the selected server count.

Example:

**Select UAT Servers**

☐ UAT-SERVER-01

☐ UAT-SERVER-02

☐ UAT-SERVER-03

☐ UAT-SERVER-04

☐ NFS1U

☐ NFS2U

These are illustrative examples. Actual servers must come from the existing configuration.

If the same server is associated with multiple applications, it must appear only once.

Server selection must be read-only. Users must not be able to add, edit, or delete server inventory from this page.

Do not display SSH passwords, private keys, or other credentials.

## 3. Command execution – right-hand panel

The right-hand side should contain a command execution area.

Provide:

- A multiline command textarea.
- Placeholder example: `ps -ef | grep -i FIPNL`
- Execute button.
- Clear Command button.
- A short description explaining that commands execute on selected servers.
- A warning that only approved read-only diagnostic commands are allowed.

The user should be able to type a diagnostic command and execute it against all selected servers.

Example:

```bash
ps -ef | grep -i FIPNL
```

Other possible diagnostic commands include:

```bash
ps -ef | grep -i NDM
pgrep -af FIPNL
hostname
uptime
df -h
free -m
```

The actual supported commands must be determined by the security validation layer.

## 4. Backend command execution

Implement dedicated backend APIs for this feature.

Suggested API design (adapt to the existing FastAPI conventions):

- `GET /api/command-console/servers`
  - Return unique configured UAT servers.
- `POST /api/command-console/execute`
  - Accept selected server identifiers and a command.
  - Validate the request.
  - Execute the approved command on the selected servers.
  - Return individual results.
- Optional execution-status API if asynchronous execution is required.

Example request:

```json
{
  "server_ids": ["server-01", "server-02"],
  "command": "ps -ef | grep -i FIPNL"
}
```

Example response:

```json
{
  "execution_id": "cmd-12345",
  "status": "COMPLETED",
  "results": [
    {
      "server": "UAT-SERVER-01",
      "status": "SUCCESS",
      "exit_code": 0,
      "execution_time_ms": 450,
      "output": "..."
    },
    {
      "server": "UAT-SERVER-02",
      "status": "SUCCESS",
      "exit_code": 0,
      "execution_time_ms": 520,
      "output": "..."
    }
  ]
}
```

The response structure can be adjusted to fit the existing API conventions.

## 5. SSH implementation and security

Reuse the existing Paramiko SSH infrastructure and configured server credentials.

Important requirements:

- Reuse existing secure SSH connection handling.
- Use the existing host-key verification approach.
- Never expose passwords or private keys to the frontend.
- Do not log credentials.
- Validate selected server IDs against the configured inventory.
- Never accept arbitrary hostnames or IP addresses directly from the frontend.
- Do not expose an unrestricted SSH terminal.

**Command security is mandatory.**

The command execution backend must implement a strict allowlist-based command validation layer.

Allow only explicitly approved read-only diagnostic commands and arguments.

Examples of potentially approved commands:

- `ps`
- `grep`
- `egrep`
- `pgrep`
- `hostname`
- `uptime`
- `df`
- `free`
- `uname`

Support common diagnostic pipelines such as:

```bash
ps -ef | grep -i FIPNL
```

However:

- Parse and validate every command and pipeline stage.
- Do not use unrestricted `shell=True` execution locally.
- Do not permit command substitution, subshells, redirections, semicolon chaining, or arbitrary command chaining.
- Reject destructive or state-changing commands.
- Reject `sudo`, package installation, file modification, process termination, and service restart commands.
- Do not allow arbitrary executable paths.
- Validate arguments and prevent shell injection.
- Do not assume that a command is safe just because its executable name is allowed.
- Use a controlled remote execution strategy that prevents unvalidated shell syntax from being interpreted.
- Return a clear validation error when a command is rejected.

The allowlist should be configurable, but configuration must not allow unrestricted shell execution accidentally.

If the existing architecture cannot safely support a requested pipeline, reject it rather than bypassing validation.

## 6. Execute across multiple servers

When the user selects four servers and clicks Execute:

- Execute the validated command against all four selected servers.
- Use bounded parallel SSH execution.
- Use configurable concurrency.
- Avoid waiting for one server to finish before starting every other server.
- Each server must have an independent result.
- A failure on one server must not prevent execution on the remaining servers.

Introduce sensible configuration for:

- Maximum selected servers per execution.
- Maximum parallel SSH connections.
- SSH connection timeout.
- Command execution timeout.
- Maximum output size per server.

Use reasonable defaults and follow existing project conventions.

If a server is unreachable, show its connection failure separately.

If a command times out on one server, report that server as TIMED_OUT without incorrectly reporting the whole execution as successful.

## 7. Result display – bottom section

After execution, show results underneath the server selection and command execution area.

The result section must display individual output for every selected server.

Suggested layout:

**Execution Results**

<Server 1 – UAT-SERVER-01>

<badge>SUCCESS</badge>

Execution time: 450 ms

```text
Output of the command on server 1...
```

---

<Server 2 – UAT-SERVER-02>

<badge>SUCCESS</badge>

Execution time: 520 ms

```text
Output of the command on server 2...
```

---

<Server 3 – UAT-SERVER-03>

<badge>CONNECTION FAILED</badge>

Error: Unable to establish SSH connection.

---

Requirements:

- Each server's output must be displayed separately.
- Use expandable/collapsible output panels to manage large outputs.
- Display server hostname.
- Display execution status.
- Display exit code.
- Display execution time.
- Display a readable error message when execution fails.
- Preserve line breaks and formatting in command output.
- Do not mix output from different servers.
- Support copying an individual server's output.
- Provide a Clear Results button.
- Show the execution timestamp.

Use clear visual distinctions for SUCCESS, FAILED, CONNECTION FAILED, and TIMED OUT.

Do not truncate output silently. If an output limit is reached, indicate that the result was truncated.

## 8. UI design

Use a clean professional infrastructure-operations dashboard design.

Suggested desktop layout:

```text
-----------------------------------------------------------
                  AD-HOC COMMAND CONSOLE
-----------------------------------------------------------

 SELECT UAT SERVERS              COMMAND EXECUTION

 [ ] UAT-SERVER-01               Enter Linux command:

 [ ] UAT-SERVER-02               +-------------------------+
 [ ] UAT-SERVER-03               | ps -ef | grep -i FIPNL  |
 [ ] UAT-SERVER-04               |                         |
 [ ] NFS1U                       +-------------------------+
 [ ] NFS2U

 [Select All] [Clear]            [Execute] [Clear Command]

 Selected: 0 servers

-----------------------------------------------------------
                    EXECUTION RESULTS
-----------------------------------------------------------

 Server: UAT-SERVER-01                 SUCCESS

 Execution time: 450 ms

 +-------------------------------------------------------+
 | Command output                                        |
 |                                                       |
 | ...                                                   |
 +-------------------------------------------------------+

 Server: UAT-SERVER-02                 SUCCESS

 Execution time: 520 ms

 +-------------------------------------------------------+
 | Command output                                        |
 |                                                       |
 | ...                                                   |
 +-------------------------------------------------------+

-----------------------------------------------------------
```

The layout should be responsive for smaller screens. On mobile or narrow screens, stack the server selection and command sections vertically.

Use the existing frontend framework, theme, styles, and reusable components.

Do not introduce an unnecessary new frontend framework.

## 9. Execution history and auditing

For operational traceability, maintain a basic audit record for each execution.

Capture:

- Execution ID.
- Execution timestamp.
- Selected server identifiers.
- Validated command.
- Execution status per server.
- Execution duration.
- Exit code.

Do not store credentials.

Do not persist raw command output by default because diagnostic output can contain sensitive infrastructure information.

If the project already has a suitable audit/history mechanism, reuse it.

## 10. Architecture and performance

- Command execution must not run from a dashboard GET endpoint.
- Do not reuse the automated monitoring job in a way that triggers monitoring side effects.
- Keep this functionality independent from scheduled monitoring.
- Use bounded concurrency and timeouts.
- Avoid unbounded thread creation.
- Use independent SSH sessions per target server.
- Clean up SSH connections reliably.
- Ensure the UI remains responsive during execution.
- If asynchronous execution is necessary, provide execution status and result retrieval APIs.
- Handle partial failures correctly.

## 11. Testing

Add backend and frontend tests covering:

### Server inventory
- Servers are retrieved from the existing configuration.
- Duplicate servers are removed.
- Server list is read-only.
- Invalid server IDs are rejected.
- Credentials are never returned.

### Command validation
- Approved simple diagnostic commands.
- Approved grep/egrep pipelines.
- Empty command.
- Invalid executable.
- Destructive command.
- Shell injection attempts.
- Command substitution.
- Redirection.
- Chained commands.
- Invalid arguments.

### Execution
- One selected server.
- Multiple selected servers.
- Server unreachable.
- SSH authentication failure.
- Command timeout.
- Non-zero exit code.
- Large command output.
- Partial failure across multiple servers.
- SSH connections properly closed.

### Regression
- Existing monitoring pages continue working.
- Existing monitoring jobs remain unaffected.
- Opening the new page does not trigger SSH.
- Selecting servers does not trigger SSH.
- Only clicking Execute starts command execution.
- Existing dashboard APIs remain unchanged.

---

## 12. Implementation phases – strict approval workflow

**Phase 0 – Inspect existing application**

Inspect the project and report:
- Frontend navigation and page architecture.
- Backend API architecture.
- Existing server inventory source.
- How duplicate servers can be identified.
- Existing SSH connection implementation.
- Existing authentication and security controls.
- Proposed new frontend and backend files.
- Proposed API design.
- Command validation and safe execution approach.

Do not modify any files in this phase.

**Phase 1 – Backend server inventory API**

Implement the read-only unique UAT server inventory API.

Test duplicate removal and ensure no credentials are exposed.

**Phase 2 – Secure command validation and backend execution**

Implement the allowlist-based command validation, safe remote execution, parallel execution, timeout handling, output limits, and per-server results.

Add backend tests.

**Phase 3 – Frontend navigation and page layout**

Add the separate Ad-hoc Command Console tab and page.

Implement the unique server checkbox list, Select All, Clear Selection, command textarea, Execute button, and Clear Command button.

Do not modify existing pages.

**Phase 4 – Results display and integration**

Integrate the frontend with the backend execution API.

Show individual server results, execution status, duration, exit code, errors, and expandable command output.

**Phase 5 – Audit and regression testing**

Implement execution audit records, verify security controls, run backend and frontend tests, and confirm all existing monitoring functionality remains unchanged.

After each phase:

1. Explain what was implemented.
2. List every modified and newly created file.
3. Show the tests executed and their results.
4. Explain any security or architectural concerns.
5. Provide instructions to run and verify the feature.
6. Stop and wait for my explicit approval.

**Start with Phase 0 only. Do not implement Phase 1 until I approve the inspection and design.**
