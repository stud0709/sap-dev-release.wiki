# Diagnostics

This tools enable the agent to dive into details of a log entry / a runtime error.

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_fetch_application_log`** | Fetches and decompresses SAP Application Logs (BALDAT/BALHDR). Provide either a specific log_handle OR filter by date/time/object to automatically resolve logs. |
| **`sap_fetch_runtime_errors`** | Allows the agent to autonomously retrieve and parse ABAP Short Dumps (ST22). Call without error_uri to get a list of recent crashes (optionally filtered by user_name). Call with an explicit error_uri to deeply extract the stack trace, variables, and error analysis context for a specific crash. Slices structural diagnostic chapters irrespective of logon language. |