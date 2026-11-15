# Dashboard diagnostics

Use the workspace dashboard to investigate what your agent requested, what Bridge sent to SAP and where a failure occurred. The two log views answer different questions:

| Dashboard tab | View | Use it to inspect |
| --- | --- | --- |
| **Agent Logs** | **MCP communication log** | Recorded tool calls, parameters, responses and errors. |
| **Diagnostics** | **HTTP communication log** | Captured backend HTTP requests, URLs, methods, status codes and request/response bodies. |

Open the dashboard for the intended workspace before filtering a system or investigating a call.

## MCP Logs

1. Open **Agent Logs** and select the SAP system, or leave **All Systems** selected.
2. Use **Filter tool or error…** and **Show Errors Only** to narrow the list. Choose **Refresh** for current entries and **Load More** for older retained records.
3. Choose a row's **Inspect** action to open its **Parameters**, **Response** and any **Error Message**. The tool-level result is separate from the outcome of the SAP application operation.
4. Use **Copy Entry** to bring the captured entry into your authorized troubleshooting conversation. It copies working diagnostics; prepare a separate reviewed copy for external sharing.
5. Where a related-call action is available, use **Show underlying ADT calls in Diagnostics** to follow the tool call into its recorded backend requests.

![MCP communication log with an inspected tool call](./images/mcp_logs.png)

## HTTP Logs (Flight Recorder)

1. Open **Diagnostics**, which displays **HTTP communication log**.
2. Select the system and use **Filter URL or method…**, **Show Errors Only**, **Refresh** or **Load More** as needed.
3. Open **Inspect** to read the full URL and captured **Request** and **Response**. Retain the HTTP status and original technical message when asking for help.
4. Use **Copy Entry** for the current investigation. When an **MCP** link is shown, it returns to the associated tool call.

These are requests made through Bridge, rather than a record of every action in SAP GUI. Payloads can contain XML, JSON, source text or other backend content. An HTTP success status alone does not establish that the intended business change succeeded; inspect the response and application result too.

![HTTP communication log showing request URLs, methods and status codes](./images/http_logs.png)

## Follow an operation across the views

Start with the tool call matching your action and time, inspect its result, then follow the related backend requests. This focused view clears and hides the ordinary system/search/error filters. Use the funnel-with-cross control, labelled **Show all ADT logs** or **Show all MCP logs**, to return to the wider history, then reapply the filters you need.

Some tool calls require no backend request. Linked details may also be unavailable because work is still running, records have expired or logs were cleared. An empty filtered view is not proof that an operation never ran. Keep the tool result and ask the agent to reconcile any uncertain save or execution before trying it again.

Tunnel connectivity is a separate part of the investigation. Check the connection card's relay and **Backend Ping** status, and keep the remote connector available through cleanup. See [[Remote-session troubleshooting|Connecting-to-Remote-SAP-Sessions#troubleshooting]] for browser, network and authentication checks.

## Share evidence with your agent or support

Include the workspace/system, action, approximate time, relevant entry IDs and complete technical error. Ask the agent to prepare a sanitized diagnostic export for an issue or external support request. Review that sharing copy before sending it, including screenshots and attachments. Preserve the original local evidence.

Local logs and authorized working results retain their contents, apart from known authentication fields and headers excluded during collection. Other source, business data, paths and infrastructure details can remain. Sanitization is a separate sharing step and needs human review, especially for an older credential that may no longer be recognizable after a change or restart.

## Clear logs after preserving needed evidence

Use **Clear logs** only after saving the evidence you need and reviewing its confirmation. It clears that log collection, rather than only the currently filtered rows. Clearing logs does not undo SAP changes, stop a pending operation or establish that cleanup completed.

Detailed agent log queries, diagnostic-export parameters and retained tunnel-request recovery procedures are supplied by the installed skill.
