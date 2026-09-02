# SAP GUI Automation

The `sap-dev` AI skill includes a dedicated presentation-layer automation engine. It communicates directly with running **SAP GUI for Java** sessions on your workstation to enable autonomous navigation and screen inspection.

---

## Key Capabilities

- **Zero-Setup Session Detection**: Hot-attaches to existing, logged-in SAP GUI for Java sessions without requiring custom connection profiles or command-line parameters.
- **On-Demand Visual & Component Inspection**: Extracts the complete GUI component hierarchy (input fields, buttons, labels, tables, tab strips, modal popups) and captures visual screenshots with exact AWT component frame painting.
- **Declarative Smart Sequences**: Executes parameterized multi-step macro sequences with field inputs, button clicks, tab selections, table-row positioning, and assertions.
- **Table & Cluster Maintenance**: Automates single-table (`SM30`) and view cluster (`SM34`) maintenance declaratively, handling CTS transport confirmation dialogs seamlessly.

---

## Available MCP Tools

| Tool Name                      | Description                                                                                                                                                                                                                                              |
|:------------------------------ |:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`sap_gui_status`**           | Checks the status of the SAP GUI for Java reflection bridge and lists all active sessions, systems, clients, and windows currently open on the workstation.                                                                                              |
| **`sap_gui_inspect`**          | Inspects and extracts the visual element hierarchy (fields, buttons, labels, tables, modal dialogs) of a specific SAP GUI window with optional screenshot capture.                                                                                       |
| **`sap_gui_action`**           | Executes atomic actions on a specific SAP GUI window: sets input fields, clicks buttons, selects tabs, and sends virtual keys (VKeys).                                                                                                                   |
| **`sap_gui_eval`**             | Evaluates raw JavaScript directly inside the active SAP GUI session. Bypasses GUI error dialogs and returns exact JSON errors.                                                                                                                           |
| **`sap_gui_read_table`**       | Reads and extracts structured table rows and column headers from an active SAP GUI Table Control or ALV Grid with automated pagination.                                                                                                                  |
| **`sap_gui_maintain_table`**   | Automates SAP table and view maintenance (SM30) via the attached SAP GUI for Java session. Handles batch changesets, row positioning, row selection, insert, update, delete, multi-language translations, and CTS transport confirmations declaratively. |
| **`sap_gui_maintain_cluster`** | Automates SAP View Cluster maintenance (SM34) via the attached SAP GUI for Java session. Handles cluster node navigation, parent-child row selection, insert, update, delete, and CTS transport confirmations declaratively.                             |
| **`sap_gui_execute_sequence`** | Executes a multi-step macro sequence in SAP GUI with parameter substitution, dynamic table-row queries, assertions, and milestone checkpoints.                                                                                                           |
| **`sap_gui_save_sequence`**    | Saves or updates a named, parameterized SAP GUI automation sequence in the local SQLite database for repeatable execution.                                                                                                                               |
| **`sap_gui_get_sequence`**     | Retrieves a saved sequence by name or lists all available saved sequences from the local database.                                                                                                                                                       |

---

## Setup & Prerequisites

For detailed setup instructions, Java runtime requirements (JDK/JRE 17+), and SAP GUI for Java preferences configuration, see the [[Setup#6-setting-up-sap-gui-for-java-automation-optional|Setup Guide]].
