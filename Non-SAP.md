# Non-SAP Tools

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_bridge_status`** | Retrieves the SAP-Bridge Web Dashboard URL, active SAP system connections, IDE tracking IDs, and the proxy binary_build_time. |
| **`sap_execute_local_sqlite`** | Access to local SQLite database |
| **`sap_execute_plugin`** | Runs a custom standalone extensibility plugin script as an OS child process with temporary loopback credentials. |
| **`sap_explore_json`** | Creates a lightweight skeleton of a massive JSON file. Truncates strings and deduplicates arrays based on structural signatures to prevent token bloat. |
| **`sap_get_supported_capabilities`** | Returns all supported pipeline capabilities: embedded hooks (object types, aspects), external hooks, and standalone plugins. |
| **`sap_list_versions`** | Queries the local SQLite database to retrieve the version history for objects in the current system. Use this to find version numbers before calling sap_diff_versions. |
| **`sap_lookup_object_types`** | Retrieves a dictionary of known SAP ADT object types and their descriptions from the local cache. |
| **`sap_manage_gui_template`** | Manages custom WebGUI templates in the SQLite database to customize dynamic line-level navigation. |
| **`sap_manage_interpreter_configs`** | Manages command interpreter executable paths (e.g. mapping `.py` to `python`) for custom hooks and plugins in the SQLite database. |
| **`sap_manage_object_type_config`** | Manages custom object type extension mappings, regex-based matching patterns, and URI resolution templates in the local SQLite database. |
| **`sap_ping`** | Pings the configured SAP backend to verify connectivity and retrieve an active CSRF session token. |
| **`sap_portal_login`** | Launches an interactive browser window to log in to me.sap.com and completes S-User authentication. |
| **`sap_query_json`** | Extracts specific data from a JSON file using GJSON path syntax. Perfect for slicing out specific arrays or nodes after finding them with sap_explore_json. |
| **`sap_register_file_extension`** | Registers a file extension in the local SQLite type registry as either text or binary. This is a self-learning tool used to teach the system about custom or unknown file types. |
