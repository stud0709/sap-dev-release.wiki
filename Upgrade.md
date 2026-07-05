# Upgrade Assistant

The **Upgrade** tab in the `sap-bridge` Web Dashboard is a central command hub for synchronizing ABAP reference components, managing transport requests, and tracking local SQLite database migration health.

---

## 1. ABAP Reference Files Upgrade

This section displays a checklist of all core ABAP reference files (such as global translation interfaces, RPC proxy classes, and navigation utilities) required to support advanced agent operations.

![ABAP Reference](./images/upgrade_ABAP.png)

### Key Capabilities

* **Live Version Resolution**: The Assistant compares local files in the workspace repository with active versions on the target SAP backend, marking each file as:
  * `Active` (Green): Backend matches the local repository version exactly.
  * `Diff` (Yellow): Backend version differs from the local repository.
  * `Not Installed` (Grey): The object does not yet exist on the SAP system.
* **Side-by-Side Monaco Diff Editor**:
  * For any file showing a `Diff` status, click the **Compare** icon (`git-compare`) to open a side-by-side code comparison.
  * Powered by the **Monaco Diff Editor**, it features full ABAP syntax highlighting and synchronized scrolling to easily spot codebase deltas before deploying.
* **Automatic Version Tracking & Safety Backups**:
  * The Upgrade Assistant is integrated directly with the bridge's local versioning timeline.
  * **Automatic Backup (`FETCH`)**: Before overwriting any file on the backend, the Assistant fetches the current live backend code and saves it as a `"FETCH"` version in the SQLite history log if it differs from the workspace.
  * **Update Record (`PUSH`)**: Immediately after successfully deploying the new code, the Assistant records a `"PUSH"` version in the log.
  * This guarantees that your backend edits are never lost and can be compared or restored at any time.
* **Customizable Extension Safety Warnings & Overwrite Protection**:
  * For the custom extension class components (`ZCL_SAP_DEV_RPC_EXT` main class, local definitions, and local implementations) which contain custom handlers/ICF endpoint overrides:
    * Displays a prominent yellow warning message spanning all columns directly below the class component: `⚠️ Customizable Extension (contains your custom ICF handlers). Overwriting will discard local edits.`
    * Automatically excludes these files from the "Select All" checked toggle if they are already installed, preventing accidental bulk updates.
    * Triggers a blocking confirmation dialog requesting explicit user approval before starting deployment if any existing extension files are selected.
* **Smart Package & Transport Request Reuse**:
  * **Existing Objects**: The tool dynamically queries the SAP repository to resolve current package assignments and open Transport Requests (TRs). It automatically reuses these assignments to prevent configuration conflicts.
  * **New Objects**: Newly created objects are assigned to the package specified in the **Target Package** input field.
* **Automated Lock/Unlock Lifecycle**:
  * Clicking **Deploy & Activate Selected** triggers an atomic deployment pipeline:
    1. Lock the objects on the SAP backend.
    2. Upload the source code payloads.
    3. Activate the objects.
    4. Unlock the objects safely.
  * The dashboard updates silently upon success without blocking browser alerts.

---

## 2. SQLite Database Status & Migration

At the bottom of the page, the **SQLite Database Status** card shows the health and state of your local workspace database.

![DB Status](./images/db_util.png)

* **DB Migrations Tracker**: Displays the current database schema version alongside the expected target version.
* **Integrity Validation Checklist**: Validates that all internal MCP and diagnostics tables (such as `sap_mcp_logs`, `sap_adt_logs`, and version tables) are properly created and indexed.
* **Fresh Reinstall Database**: Wipes and rebuilds the local SQLite database schema. This is highly useful for cleaning up diagnostic data or resolving local schema corruption, while leaving your secure credentials in `.sap_credentials.json` untouched.

---

## 3. Unreachable and Non-ABAP System Support

The Upgrade tab adapts gracefully depending on the connection type, network state, and asynchronous request timing:

* **Race-Free State Management**: Async request tokens prevent stale background loads from previously selected systems from overwriting active dashboard views.
* **Offline / Unreachable Systems**: If the target system is unreachable, the page remains responsive. The files table displays a status banner (`System is Offline / Unreachable`), and the Database Status card remains fully interactive.
* **Non-ABAP Systems**: For systems flagged as **"Non-ABAP System"** (such as SAP BTP or sandbox environments), the files table and deployment panels are hidden with a notice: *"This system is configured as Non-ABAP. Reference file upgrades are not applicable."* This prevents accidental deployment requests targeting non-ABAP hosts.
