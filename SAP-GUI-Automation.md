# SAP GUI Automation

The `sap-dev` AI skill includes a dedicated presentation-layer automation engine. It communicates directly with running **SAP GUI for Java** sessions on your workstation to enable autonomous navigation and screen inspection.

---

## Key Capabilities

- **Zero-Setup Session Detection**: Hot-attaches to existing, logged-in SAP GUI for Java sessions without requiring custom connection profiles or command-line parameters.
- **Embedded Reflection Bridge**: The Java reflection bridge (`sap-agent-bridge.jar`) is compiled directly into the binary and loaded automatically, requiring zero manual JAR configuration.
- **Semantic Control Dictionary & @-Aliases**: Targets controls symbolically using `@grid`, `@tree`, `@table`, `@toolbar`, or `@editor` instead of fragile absolute component ID paths.
- **Generic Tree Control API**: Complete automation of EnjoySAP and Shell tree controls (`double_click`, `select`, `expand`, `collapse`, `click_link`, `press_button`, `change_checkbox`, `context_menu`) with multi-column node inspection.
- **Semantic Button Resolver & Virtual Keys**: Matches buttons intelligently by text, tooltip, icon name, or ID, alongside universal Virtual Key mapping (`vkey: 0..84`, e.g. `VKey 0 Enter`, `VKey 3 Back`, `VKey 11 Save`, `VKey 12 Cancel`).
- **CTS Transport Dialog Isolation**: Isolates CTS Transport Request confirmation popups during maintenance operations. Injects the approved transport and confirms, safely cancelling with `VKey 12` and failing-fast if unexpected creation prompts appear.
- **Declarative Table & Cluster Maintenance**: Automates single-table (`SM30`) and view cluster (`SM34`) maintenance declaratively supporting `INSERT`, `UPDATE`, `TRANSLATE` (multi-language tables), and `DELETE` with adaptive 1-step/2-step view handling and positioning dialogs (`SAPLSPO4:0300`).
- **On-Demand Visual & Component Inspection**: Extracts complete component hierarchies and captures lossless AWT frame screenshots on demand.
- **Declarative Smart Sequences**: Executes multi-step macro sequences with parameter hydration (`FIELDS`, `POSITION_FIELDS`, `ROWS`), dynamic queries, assertions, and checkpoints.

---

## Semantic Control Dictionary (@-Aliases)

Instead of hardcoding complex Dynpro control IDs (e.g. `/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID1/shellcont/shell`), agents can reference controls using standard semantic aliases:

| Alias | Description | Supported Operations |
| :--- | :--- | :--- |
| **`@grid`** | Active ALV Grid Control (`GuiGridView`) | Row selection, cell editing, double click, toolbar buttons, context menus. |
| **`@tree`** | Active EnjoySAP / Shell Tree Control (`GuiTree` / `GuiSimpleTree`) | Node selection, expansion, collapse, double click, link clicking, button presses. |
| **`@table`** | Active Dynpro Table Control (`GuiTableControl`) | Row positioning, row selection (`setRowSelected`), cell editing, pagination. |
| **`@toolbar`** | Active Control Toolbar (`GuiToolbarControl`) | Button clicks by function ID or tooltip, menu dropdowns. |
| **`@editor`** | Active TextEdit Control (`GuiTextedit`) | Text extraction, line-by-line replacement. |

---

## Standard Virtual Keys (VKeys) Reference

Common virtual key codes used across SAP GUI Dynpro screens:

| VKey | Function Key | Standard Meaning |
| :---: | :--- | :--- |
| **`0`** | `Enter` | Confirm / Refresh screen |
| **`3`** | `F3` | Back / Safe Retreat |
| **`11`** | `F11` (Ctrl+S) | Save |
| **`12`** | `F12` | Cancel / Safe Retreat |
| **`15`** | `Shift+F3` | Exit / Safe Retreat |
| **`2`** | `F2` | Choose / Double-click |
| **`5`** | `F5` | New Entries / Create |
| **`6`** | `F6` | Display $\leftrightarrow$ Change mode |
| **`14`** | `Shift+F2` | Delete entry |
| **`71`** | `Ctrl+F1` | Overview / Detail view transition |

---

## Available MCP Tools

| Tool Name | Description |
|:--- |:--- |
| **`sap_gui_status`** | Checks the status of the SAP GUI for Java reflection bridge and lists all active sessions, systems, clients, and windows currently open on the workstation. |
| **`sap_gui_inspect`** | Inspects and extracts the visual element hierarchy (fields, buttons, labels, tables, modal dialogs) of a specific SAP GUI window with optional screenshot capture. |
| **`sap_gui_action`** | Executes atomic actions on a specific SAP GUI window: sets input fields, clicks buttons, selects tabs, and sends virtual keys (VKeys). |
| **`sap_gui_eval`** | Evaluates raw JavaScript directly inside the active SAP GUI session. Bypasses GUI error dialogs and returns exact JSON errors. |
| **`sap_gui_read_table`** | Reads and extracts structured table rows and column headers from an active SAP GUI Table Control or ALV Grid with automated pagination. |
| **`sap_gui_maintain_table`** | Automates SAP table and view maintenance (SM30) via the attached SAP GUI for Java session. Handles batch changesets, row positioning, row selection, insert, update, delete, multi-language translations, and CTS transport confirmations declaratively. |
| **`sap_gui_maintain_cluster`** | Automates SAP View Cluster maintenance (SM34) via the attached SAP GUI for Java session. Handles cluster node navigation, parent-child row selection, insert, update, delete, and CTS transport confirmations declaratively. |
| **`sap_gui_execute_sequence`** | Executes a multi-step macro sequence in SAP GUI with parameter substitution, dynamic table-row queries, assertions, and milestone checkpoints. |
| **`sap_gui_save_sequence`** | Saves or updates a named, parameterized SAP GUI automation sequence in the local SQLite database for repeatable execution. |
| **`sap_gui_get_sequence`** | Retrieves a saved sequence by name or lists all available saved sequences from the local database. |
| **`sap_manage_gui_template`** | Manages reusable GUI automation templates and declarative customizing sequence definitions. |
| **`sap_request_gui_permissions`** | Bulk-requests permissions across SAP GUI Guard scopes (`TRANSACTION`, `TABLE_MAINT`, `CUSTOMIZING`) by injecting them into the user's SAP GUI Guard queue for approval. |

---

## Setup & Prerequisites

For detailed setup instructions, Java runtime requirements (JDK/JRE 17+), and SAP GUI for Java preferences configuration, see the [Setup Guide](Setup#6-setting-up-sap-gui-for-java-automation-optional).
