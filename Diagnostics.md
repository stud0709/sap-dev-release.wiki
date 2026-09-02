# Diagnostics

These tools and diagnostic subsystems enable the agent and developer to dive into details of log entries, runtime errors, and raw telemetry.

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_fetch_application_log`** | Fetches and decompresses SAP Application Logs (BALDAT/BALHDR). Provide either a specific log_handle OR filter by date/time/object to automatically resolve logs. |
| **`sap_fetch_runtime_errors`** | Retrieves and parses ABAP Short Dumps (ST22).<br>- List Mode: Call without error_uri to get a list of recent crashes (optionally filter by user_name).<br>- Detail Mode: Call with an explicit error_uri to deeply extract the stack trace, variables, and context.<br>- Localization: Automatically slices diagnostic chapters irrespective of the backend logon language. |
| **`sap_execute_local_sqlite`** | Queries local database tables (`sap_mcp_logs`, `sap_adt_logs`) to audit recent MCP tool calls and ADT REST requests. |

## Raw JSONL Telemetry (`tmp/sap-bridge.log`)

When **Enable Debug File Logging** is toggled in the Web Dashboard Workspace Settings, `sap-bridge` writes structured, single-line JSON (`JSONL`) entries into `<workspace>/tmp/sap-bridge.log`.

Logging is strictly partitioned per workspace, ensuring multi-workspace sessions and concurrent tunnels never mix or collide.

### Features
- **Sanitized Headers**: Sensitive headers (`Authorization`, `Cookie`, `Proxy-Authorization`) are automatically redacted.
- **Request & Response Body Capture**: Full payloads up to 64 KB on error for rapid troubleshooting; up to 4 KB preview on success. Sensitive fields (passwords, secrets) are redacted.
- **MCP Tool Execution Telemetry**: Detailed parameters (`params`) and response objects (`response`).
- **Sidecar & Standard Output Redirection**: All Go standard library output (`comp: "STDLOG"`) and TypeScript AST sidecar events (`comp: "AST-SIDECAR"`) are routed directly to the JSONL log stream.

The AI agent can inspect this file directly using `view_file` or `grep_search` to debug deep HTTP roundtrips, MCP tool arguments, Nostr tunnel packets, and AST sidecar events.