# Explorative Tools

This tools enable the agent to do a developer-focuesd research in a SAP system. 

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_execute_request`** | Executes a raw, arbitrary HTTP request directly against the SAP backend utilizing the active CSRF vault tunnel. |      
| **`sap_execute_sql`** | Executes a raw, arbitrary OpenSQL query (e.g. SELECT DISTINCT) directly on the SAP backend via HTTP POST.<br>- Usage: Strongly recommended over sap_select_data when aggregations, joins, or distinct parameters are required.<br>- Limits: Use max_rows to prevent memory bloat. |
| **`sap_explore_customizing`** | Retrieves complete context for a customizing view: structure, SPRO path, official documentation, and existing data. |
| **`sap_explore_api_registry`** | Explores the underlying API root discovery payload for the SAP system. For ADT systems, this returns the ABAP ADT tree. For custom OData backends, this returns the OData Service Entity document. |
| **`sap_explore_domain`** | Explores the SAP repository bi-directionally starting from an Object, Package, or Application Component. In mode 'bottom_up', crawls from the target up to its Application Component. In mode 'top_down', expands a Package or Component to show immediate children with descriptions. |
| **`sap_explore_object`** | Omni-Tool: Retrieves the structural outline of any SAP object. Pass a natural language text query (e.g., 'sales order') or wildcard name to search. Pass an array of object_types (e.g., ['CLAS', 'FUGR/FF', 'ODAT']) to filter. Pass a Package (DEVC) to list contents. Pass a BAdI (SXSD) to map its ecosystem. Pass an OData Service (ODAT) to see its schema and underlying implementation artifacts. Pass a Class (CLAS) for its methods and hierarchy. Supports Forward Dependency Graphing for CDS Views (`DDLS`). |
| **`sap_explore_odata_service`** | Fetches and parses the OData service $metadata schema, returning a token-efficient JSON summary of EntitySets, keys, and properties. |
| **`sap_odata_call`** | Executes a structured, safe OData CRUD request (CREATE, READ, UPDATE, DELETE) against the SAP backend, automatically stripping metadata wrappers and checking API Guard rules. Raw HTTP requests via `sap_execute_request` reject OData paths to prevent token exhaustion. |
| **`sap_fetch_source`** | Retrieves the live textual ABAP source code (or XML representation) of a structural SAP object directly from the native ADT server. If the file is too large and spills over to `./tmp/`, you MUST use `sap_ast_query` to extract the code and `sap_ast_replace` to mutate it. |
| **`sap_get_customizing_children`** | Fetches all immediate sub-nodes (children) for a given SPRO Customizing folder/node ID. |
| **`sap_get_element_info`** | Retrieves semantic object mappings for ABAP inline declarations and explicitly referenced types dynamically like Eclipse F2 Help. Send the context ABAP block coupled to the exact line and character offset. |
| **`sap_get_type_hierarchy`** | Retrieves the structural class/interface hierarchy (superclasses, subclasses, implementing classes) from ADT. |
| **`sap_map_dependencies`** | Walks the ABAP AST to map physical structure dependencies (Database Tables, Function Modules, referenced Classes/Types). Returns a JSON architecture blueprint for the AI to trace with sap_where_used before refactoring. |
| **`sap_query_xml`** | Extracts specific nodes or attributes from an XML file or spilled payload using XPath syntax. |
| **`sap_resolve_customizing_path`** | Resolves the reverse SPRO navigation paths for a given customizing table or view. |
| **`sap_resolve_frontend_target`** | Structurally decodes frontend coordinates (TCODEs, SPRO nodes, or Easy Access menus) into physical backend entities. Translates an end-user documentation coordinate into its underlying execution Program, Terminal TCODE, or SM30 Maintenance View. |
| **`sap_search_customizing_node`** | Searches the SAP SPRO Customizing tree by description text and returns full navigation paths and maintenance objects. If a viewname is returned, you can use sap_explore_customizing(viewname) to fetch its documentation. |
| **`sap_select_data`** | Selects data directly from SAP tables using the native ADT Data Preview endpoint.<br>- Usage: Ideal for quick, flat-table extraction. For aggregations or complex joins, use sap_execute_sql instead. |
| **`sap_where_used`** | Executes a native SAP Where-Used query to resolve backward-link dependencies.<br>- Output: Returns an array of references mapping parent packages and owners.<br>- Usage: Vital for tracing cross-component impact before refactoring (e.g. who calls this class, who uses this message). |