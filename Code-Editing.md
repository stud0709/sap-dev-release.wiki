# Code Editing Tools

This set of tools enables the agent to effectively edit and syntax-check ABAP sources. The editing workflow:
- Fetch the file from SAP
- Edit and check syntax in a **local** file
- User is responsible for pushing the source to SAP 

## Available MCP Tools
| Tool Name | Description |
| :--- | :--- |
| **`sap_ast_query`** | Surgically locate structural node coordinates (Method, Form, Variable) using offline AST without loading massive payload dumps. |
| **`sap_ast_replace`** | Structurally mutates the AST by cleanly replacing or deleting specific node constructs without regex strings. |
| **`sap_extract_header`** | Extensively parses an ABAP source file using the AST to aggressively strip out implementation bodies, returning only the architectural definitions, signatures, and type mappings. Dramatically reduces token size for massive classes/programs. |
| **`sap_fetch_source`** | Retrieves the live textual ABAP source code (or XML representation) of a structural SAP object directly from the native ADT server. |
| **`sap_scaffold_interface`** | Orchestrates native AST-driven generation of a formatted implementation skeleton for any SAP Interface. Pings ADT's JSON logic engine offline. Provide the system_id, the source interface, and your destination definition. |
| **`sap_simulate_snippet`** | Accepts a raw, un-wrapped block of ABAP code, dynamically injects it into Z_AGENT_SANDBOX, and executes ADT syntax validation cleanly. |
| **`sap_syntax_quick_fix`** | Evaluates native SAP Syntax Quick Fixes for an offending source block. Pass object_uri, code, and finding_uri to evaluate available fixes. Pass fix_index to retrieve the suggested replacement code snippet without mutating the backend. |
