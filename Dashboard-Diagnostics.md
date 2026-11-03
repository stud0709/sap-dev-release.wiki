# Dashboard Diagnostics

The sap-bridge Web Dashboard includes local diagnostics and a flight recorder to help you monitor the traffic flowing between the AI agent, the bridge, and the SAP backend.

## MCP Logs

The MCP Logs view allows you to inspect the live JSON-RPC stream between the AI agent and the bridge. This is useful for troubleshooting tool execution and payload issues.

MCP calls link to their related ADT requests so a selected tool operation can be followed through its backend traffic. Tunnel diagnostics remain separate from MCP call history; filter the selected workspace and inspect technical outcomes when correlating failures.

![MCP Logs](./images/mcp_logs.png)

## ADT Logs (Flight Recorder)

The Flight Recorder tracks and displays the raw XML and HTTP requests sent between the bridge and the SAP backend. You can use this to debug connectivity issues or inspect exactly what the bridge is sending to SAP.

![ADT Logs](./images/adt_logs.png)

## Workspace Telemetry

The Dashboard Diagnostics view groups daemon, MCP, and ADT activity for the selected workspace. Use its technical status and error fields to narrow an investigation. `sap_bridge_status(view: "diagnostics")` provides a compact tool response with guard approvals and telemetry.

For a focused audit, query local logs with `sap_execute_local_sqlite`. Use `sap_export_diagnostics` to create a sanitized JSON or Markdown copy for sharing with a developer or attaching to a tooling report. Inspect that exported copy before sharing it.

## Automatic usage reporting

Telemetry-enabled releases automatically report pseudonymous usage statistics to the Author's Grafana Cloud account over HTTPS. Records include an installation identifier, a hashed workspace identifier, activity timestamps, tool names, and per-minute call counts for monitored tools. Workspace names and paths are excluded. The identifiers can link records over time, so these records are not fully anonymous. Received usage telemetry is retained for 14 days.

Usage telemetry excludes SAP source code, business data, prompts, tool arguments/results, SAP system names/addresses, SAP usernames and user-supplied credentials. Network providers also receive ordinary connection information, such as the sending IP address. There is no separate user-facing disable setting in this release. Read the [Privacy Statement](https://github.com/stud0709/sap-dev-release/blob/main/PRIVACY.md) for the full scope, service information and contact options. Reports and diagnostic exports are separate, user-directed workflows.
