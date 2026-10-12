# Non-SAP Tools

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_bridge_status`** | Returns dashboard URL, cached health and actionable errors. Filter by system_alias. Default view=health is compact; view=diagnostics adds guard approvals, configuration and full telemetry. |
| **`sap_execute_local_sqlite`** | Executes SQL queries against the local sap-bridge SQLite database (.sap_dev.db). |
| **`sap_get_supported_capabilities`** | Returns repository object capabilities, native ADT variants, file extensions, and supported aspects. |
| **`sap_list_versions`** | Queries the local SQLite database to retrieve the version history for objects in the current system. Use this to find version numbers before calling sap_diff_versions. |
| **`sap_lookup_object_types`** | Retrieves a dictionary of known SAP ADT object types and their descriptions from the local cache. |
| **`sap_manage_gui_template`** | Manages SAP WebGUI deep-link templates in the local SQLite database. Save, read, list, or delete mappings from SAP object types to transaction execution commands. |
| **`sap_manage_object_type_config`** | Manage repository-owned ADT variants. Inspect, repair, or dismiss migrated conflicts before using affected routes. |
| **`sap_ping`** | Pings the configured SAP backend to verify connectivity and retrieve an active CSRF session token. |
| **`sap_portal_login`** | Launches an interactive browser window to log in to me.sap.com and completes S-User authentication. |
| **`sap_query_json`** | Queries typed JSON values with GJSON paths. Arrays page at 50 items (max 200); values over 2 KiB spill as JSON. Continue with page.next_offset against the original file. |
| **`sap_read_docs`** | Reads runtime instructions. Start with agent-core; search for sections. Emit one page at a time; continue with next_offset and expected_revision=docs_revision. Inspect error_code before Markdown. |
| **`sap_register_file_extension`** | Registers a file extension in the local SQLite type registry as either text or binary. This is a self-learning tool used to teach the system about custom or unknown file types. |
| **`sap_search_docs`** | Searches one workflow by focused keywords or tool name. Returns section context and prerequisites; read them with sap_read_docs and reuse within the task. |
