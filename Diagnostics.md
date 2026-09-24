# Diagnostics

These tools and diagnostic subsystems enable the agent and developer to dive into details of log entries, runtime errors, and raw telemetry.

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_fetch_application_log`** | Fetches and decompresses SAP Application Logs (BALDAT/BALHDR). Supports filtering by user (`user_name`), object, subobject, external number (`extnumber` with wildcards), log handle, or date/time windows. |
| **`sap_fetch_runtime_errors`** | Retrieves and parses ABAP Short Dumps (ST22).<br>- List Mode: Call without error_uri to get a list of recent crashes (filter by `user_name`, `program_name`, `runtime_error`, `exception`).<br>- One-Shot Ergonomics: Use `topmost: 1` or query terms (`$query`) to extract the latest short dump details in a single turn.<br>- Detail Mode: Call with an explicit error_uri to extract the stack trace, variables, and context.<br>- Localization: Automatically slices diagnostic chapters irrespective of the backend logon language. |
| **`sap_fetch_spool`** | Fetches and extracts formatted plain-text output lines from SAP spool requests (TSP01/TSP02) with windowed line pagination (`line_offset`, `max_lines`) without manual hex decoding. |
| **`sap_export_diagnostics`** | Generates a comprehensive, Zero-Trust sanitized offline troubleshooting bundle (JSON or Markdown) with recent ADT/MCP traces, version history, and capabilities for bug reporting. |
| **`sap_verify_transport`** | Inspects and verifies SAP CTS transport requests and tasks (E070, E071, E071K). Checks modifiable/released status, child tasks, object locks, and table keys without raw SQL. |
| **`sap_execute_local_sqlite`** | Queries local database tables (`sap_mcp_logs`, `sap_adt_logs`) to audit recent MCP tool calls and ADT REST requests. |
| **`sap_file_report`** | Submits an anonymized developer handover or tooling incident report (with optional file attachments like traces and logs) directly as a GitHub issue on `stud0709/sap-dev-release`. |

## Raw JSONL Telemetry (`tmp/sap-bridge.log`)

When **Enable Debug File Logging** is toggled in the Web Dashboard Workspace Settings, `sap-bridge` writes structured, single-line JSON (`JSONL`) entries into `<workspace>/tmp/sap-bridge.log`.

Logging is strictly partitioned per workspace, ensuring multi-workspace sessions and concurrent tunnels never mix or collide.

### Features
- **Sanitized Headers**: Sensitive headers (`Authorization`, `Cookie`, `Proxy-Authorization`) are automatically redacted.
- **Request & Response Body Capture**: Full payloads up to 64 KB on error for rapid troubleshooting; up to 4 KB preview on success. Sensitive fields (passwords, secrets) are redacted.
- **MCP Tool Execution Telemetry**: Detailed parameters (`params`) and response objects (`response`).
- **Sidecar & Standard Output Redirection**: All Go standard library output (`comp: "STDLOG"`) and TypeScript sidecar events (`comp: "PORTAL-SIDECAR"`) are routed directly to the JSONL log stream.

The AI agent can inspect this file directly using `view_file` or `grep_search` to debug deep HTTP roundtrips, MCP tool arguments, Nostr tunnel packets, and sidecar events.

---

## Offline & Disconnected System Diagnostics

In many enterprise environments, **Production systems or external landscapes are disconnected from the agent workspace** (e.g. only DEV and QA have bridge/ADT access, while PROD is firewalled or restricted).

Developers can capture diagnostic traces directly inside the disconnected SAP GUI session and supply the exported files to the AI agent. The agent parses the trace and cross-references the execution coordinates directly with the source code present in the connected DEV system.

### Tool Selection: Which Trace to Use?

| Diagnostic Goal | Recommended Tool | Role in Agent Analysis |
| :--- | :--- | :--- |
| **Functional Bugs & Logic Flow**<br>*(IDoc failure, EWM WT creation quirks, unexpected branch)* | **`SAT`** *(Runtime Analysis)* | **Primary**: Maps the exact chronological call tree (methods, functions, subroutines, BAdIs) down to the divergence point. |
| **SQL Filters & Return Codes**<br>*(Missing customizing, DB return codes, optimizer scans)* | **`ST05`** *(Performance Trace)* | **Complementary**: Reveals runtime literal values (`WHERE "FIELD" = 'VAL'`), row counts, and return codes (`0` vs `4`/`64`). |
| **Application Errors & Warnings**<br>*(Background jobs, batch processing, EWM strategies)* | **`SLG1` / `BALM`** *(Application Log)* | **Precise**: Provides technical message IDs (`MSGID`) and numbers (`MSGNO`) to locate the exact `MESSAGE` statement in code. |

---

### 1. SAT Runtime Analysis (`SAT`)

Use `SAT` to capture the chronological sequence of ABAP execution without interactive debugger access (`/h`):

#### Measurement Variant Setup
1. Open transaction **`SAT`** and navigate to **Measurement Settings**.
2. **Tab: `Duration and Type`**:
   * **Aggregation**: Set to **`None`** (ensures individual calls are recorded chronologically rather than grouped and counted).
   * **Measure RFC calls and update calls**: **Check** this box (crucial for IDocs, asynchronous tasks, and EWM update queues).
   * **Maximum Size of File**: Increase to **`50 000 KB`** or **`100 000 KB`** to prevent premature file truncation.
3. **Tab: `Statements`**:
   * **Keep checked**: *Processing Blocks* (Methods, Events, Function Modules, Subroutines) and *Database Accesses* (Open SQL).
   * **Uncheck to reduce noise**: *Generate and Load* (`LOAD`, `GENERATE`), *Miscellaneous* (`C calls`, `Statistics`), and *Screen* (`Flow Logic`, `Modules`).
4. Save the variant (e.g., `TRACE_BUG`).

#### Recording & Export
1. Run the target transaction/report under the variant (or schedule for background user).
2. On completion, open the measurement in **`SAT`** and click the **`Call Hierarchy`** tab (`F5`).
3. Export the hierarchy:
   * **Right-click** any row in the ALV tree $\rightarrow$ **`Spreadsheet...`** (or **`Export` $\rightarrow$ `Local File`** $\rightarrow$ *Text with Tabs*).
   * Alternatively, use keyboard shortcut **`Ctrl + Shift + F7`**.
4. Save the text file into the local workspace (e.g. `<workspace>/tmp/sat_trace.txt`) or share the file path with the agent.

---

### 2. ST05 Performance Trace (`ST05`)

Use `ST05` when you need to inspect the runtime parameters sent to the database or external RFCs:

#### Recording & Export
1. Open transaction **`ST05`**.
2. Activate trace filtered by **User Name** or **Transaction Code** to avoid system-wide trace bloat.
3. Reproduce the scenario, then deactivate the trace.
4. Export options:
   * **For Performance Bottlenecks**: Click **`Summarized SQL Statements`** (`F8`) $\rightarrow$ Export to spreadsheet.
   * **For Bug Hunting**: Display the **Trace List** $\rightarrow$ Menu **`Trace List` $\rightarrow$ `Save` / `Export` $\rightarrow$ `Local File`** (*Text with Tabs*).
5. The agent correlates SQL table keys, `WHERE` literals, and `RETURN_CODE` flags with the call structure found in SAT.

---

### 3. Application Log Technical Extraction (`SLG1`)

Application Logs often contain the exact failure explanation, but the default UI translates them into localized human text, hiding the technical message keys.

#### Method A: Customizing the ALV Layout in `SLG1`
1. In the `SLG1` message grid, click **Change Layout** (`Ctrl + F8`).
2. Move the following columns from **Column Set** to **Displayed Columns**:
   * **Message Type** (`MSGTY`)
   * **Message Class / ID** (`MSGID`)
   * **Message Number** (`MSGNO`)
   * **Message Variables 1–4** (`MSGV1`, `MSGV2`, `MSGV3`, `MSGV4`)
3. Adopt the layout, then right-click in the grid $\rightarrow$ **`Spreadsheet...`** to export.

#### Method B: Direct Extraction via `SE16N` (`BALHDR` + `BALM`)
1. In `SE16N`, open table **`BALHDR`**: Filter by `OBJECT`, `SUBOBJECT`, date, and user to obtain the 20-digit **`LOGNUMBER`**.
2. In `SE16N`, open table **`BALM`**: Filter by `LOGNUMBER` to extract raw technical fields (`MSGTY`, `MSGID`, `MSGNO`, `MSGV1`–`MSGV4`).
3. Export the resulting table.

When provided with `MSGID` and `MSGNO`, the agent searches the DEV codebase directly for `MESSAGE ... <MSGNO>(<MSGID>)` to locate the exact decision branch.

---

## Filing Handover & Tooling Incident Reports (`sap_file_report`)

When agents or developers encounter blocking `sap-dev` or `sap-bridge` infrastructure issues (such as ADT LOCK timeouts over Nostr tunnels, unexpected proxy panics, or syntax check hangs), the `sap_file_report` tool allows packaging the incident into a structured, trackable GitHub issue on [stud0709/sap-dev-release/issues](https://github.com/stud0709/sap-dev-release/issues).

### 🎯 Scope Boundary: Tooling Defects Only
This issue tracker and reporting tool are **strictly reserved for `sap-dev` / `sap-bridge` tooling defects, connection failures, and MCP bugs**. 
* **Allowed**: ADT lock/save timeouts, proxy panics, tunnel dropouts, ATC parser quirks, AST engine errors, or MCP tool schema bugs.
* **Prohibited**: Resolving customer-specific SAP business logic, custom ABAP algorithm debugging, functional requirements, or general SAP customizing consulting.

### 🛡️ 3-Tier Privacy & Anonymization Architecture
To guarantee that corporate environments and sensitive project data are never leaked to public issue trackers:
1. **Tier 1: Agent Anonymization**: The agent is instructed to proactively replace developer names, personal user IDs, local Windows file paths (`C:\Users\<user>\...` $\rightarrow$ `C:\Users\[DEVELOPER]`), customer company names, project codenames, private RFC1918 IP addresses (`10.x.x.x`, `192.168.x.x`, `172.16-31.x.x`), internal hostnames, and live transactional data (such as order numbers or batch IDs).
2. **Tier 2: Mandatory Human Review & Approval**: The agent **MUST NEVER** dispatch reports silently. It drafts the anonymized markdown, presents the full draft and proposed title to the developer in the chat, lists what data was redacted, and waits for explicit user confirmation before submitting.
3. **Tier 3: Daemon Regex Redaction**: Before transmitting payloads over HTTPS, `sap-bridge` runs an automated regex sanitizer across the report text and all attached files (`attachment_paths`), stripping any remaining Bearer tokens, GitHub PATs (`ghp_...`, `github_pat_...`), Nostr private keys (`nsec1...`), password parameters (`password=...`), private IPs, and Windows user paths.

### 📎 File Attachments
The agent can attach relevant diagnostic files (such as SAT call hierarchies, ST05 traces, peeked ABAP source files, or log snippets) by passing their paths in `attachment_paths: [...]`. 
* Attachments are sanitized automatically.
* Formatted in collapsible `<details><summary>📄 filename (size)</summary> ... </details>` blocks with syntax highlighting.
* If the payload fits in GitHub's 65 KB issue body limit, it is embedded directly; otherwise, attachments are cleanly posted as follow-up issue comments.

### 🔑 Token Lifecycle & Build-Time Expiration Tracking
* **Embedded Fine-Grained PAT**: The reporting token is stored locally in `.github_report_token` (gitignored) and baked into the binary at compile time via `build.ps1` using `-ldflags`. The token has strictly bounded `Issues: Read & Write` permissions on `stud0709/sap-dev-release`.
* **Automatic Expiration Discovery**: During compilation, `build.ps1` pings GitHub and inspects the native `GitHub-Authentication-Token-Expiration` response header. If the token is within **14 days of expiration**, `build.ps1` prints a prominent warning prompting you to refresh the token before distributing binaries.
* **Agent Expiration Awareness**: `sap_file_report` returns `token_days_left`. If the token expires or is rejected, the tool fails gracefully (`status: TOKEN_EXPIRED`), prompting the agent to present the report to the user for manual filing.