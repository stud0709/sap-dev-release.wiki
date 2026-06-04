# Non-SAP Tools

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_bridge_status`** | Retrieves the SAP-Bridge Web Dashboard URL, active SAP system connections, IDE tracking IDs, and the proxy binary_build_time. |
| **`sap_execute_local_sqlite`** | Access to local SQLite database |
| **`sap_explore_json`** | Creates a lightweight skeleton of a massive JSON file. Truncates strings and deduplicates arrays based on structural signatures to prevent token bloat. |
| **`sap_list_versions`** | Queries the local SQLite database to retrieve the version history for objects in the current system. Use this to find version numbers before calling sap_diff_versions. |
| **`sap_ping`** | Pings the configured SAP backend to verify connectivity and retrieve an active CSRF session token. |
| **`sap_query_json`** | Extracts specific data from a JSON file using GJSON path syntax. Perfect for slicing out specific arrays or nodes after finding them with sap_explore_json. |
| **`sap_set_workspace`** | Anchors the active workspace directory for the SAP agent. This MUST be the first tool called if the agent encounters a WORKSPACE_UNINITIALIZED error. The workspace is immutable once set. |
| **`sap_lookup_object_types`** | Retrieves a dictionary of known SAP ADT object types and their descriptions from the local cache. |
