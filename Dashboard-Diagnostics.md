# Dashboard Diagnostics

The sap-bridge Web Dashboard includes local diagnostics and a flight recorder to help you monitor the traffic flowing between the AI agent, the bridge, and the SAP backend.

## MCP Logs

The MCP Logs view allows you to inspect the live JSON-RPC stream between the AI agent and the bridge. This is useful for troubleshooting tool execution and payload issues.

![MCP Logs](./images/mcp_logs.png)

## ADT Logs (Flight Recorder)

The Flight Recorder tracks and displays the raw XML and HTTP requests sent between the bridge and the SAP backend. You can use this to debug connectivity issues or inspect exactly what the bridge is sending to SAP.

![ADT Logs](./images/adt_logs.png)

## Debug File Logging (Raw JSONL Telemetry for Agents)

To keep stdout/stderr quiet during persistence while giving the AI agent high-fidelity telemetry on demand, `sap-bridge` includes a dedicated JSON Lines (`JSONL`) file logger.

### Multi-Workspace Isolation
Logging is strictly partitioned per workspace: each active project writes exclusively to its own `<workspace>/tmp/sap-bridge.log` file, ensuring multi-workspace sessions and concurrent tunnels never mix or collide.

### How to Enable
1. In the Web Dashboard top toolbar, click **Workspace Settings**.
2. Check **Enable Debug File Logging**.
3. Click **Save Settings**.

When active, raw JSONL telemetry streams continuously to `<workspace>/tmp/sap-bridge.log` (with automatic rolling rotation at 20 MB).

### JSONL Log Structure
```json
{
  "ts": "2026-08-14T11:28:00.123Z",
  "level": "DEBUG",
  "comp": "ADT",
  "msg": "HTTP POST /sap/bc/adt/discovery -> 200",
  "data": {
    "system_id": "S4H-100",
    "method": "POST",
    "status_code": 200,
    "req_bytes": 1024,
    "resp_bytes": 450,
    "req_headers": { "Accept": "application/xml", "Authorization": "[REDACTED]" },
    "resp_headers": { "Content-Type": "application/xml", "X-Sap-Adt-Sessiontype": "stateful" },
    "req_body": "<class>...</class>",
    "resp_body": "<response>...</response>"
  }
}
```

### Components Captured
- **`[ADT]`**: Direct REST roundtrips, response statuses, CSRF tokens, session IDs, sanitized request/response headers, and payloads (full 64 KB on error, 4 KB preview on success).
- **`[MCP]`**: Tool call inputs (`params`), execution duration, and structured outputs (`response`).
- **`[TUNNEL]`**: Nostr WebSocket relay connections, Zero-Trust handshakes, and packet chunk reassembly.
- **`[PORTAL-SIDECAR]`**: TypeScript/Node Playwright sidecar processes, S-User SSO authentication, and portal scraping events.
- **`[STDLOG]`**: Intercepted standard library Go daemon logs.
- **`[WEB]`**: SSE transport lifecycle and dashboard loopback requests.

The AI agent can inspect this file directly using `view_file` or `grep_search` to analyze network timings, error traces, and MCP tool call parameters without parsing console output.
