# Upgrade Assistant

The **System** tab in the `sap-bridge` Web Dashboard provides ABAP reference upgrades, SICF endpoint setup, transport selection and workspace database migration status.

## Skill package upgrades from v1.1602

The v1.1602 auto-installer replaces files included in a newer release ZIP. It leaves older files that are absent from that ZIP in the installation directory. After an in-place upgrade to v1.1715, the old Markdown manuals and Fiori accelerator script can remain on disk even though the current skill uses instructions and the script served by the running bridge.

For a clean installation, stop the bridge, move the existing `sap-dev` skill directory to a backup location outside the active skills directory, and extract the new release ZIP into the active skills directory. Restart the bridge and verify the new skill before retiring the backup. Inspect the backup for user-owned files and settings first. Later updates made by the newer updater ask for confirmation before removing obsolete files.

---

## Manual update when auto-update fails

If auto-update fails or reports `UPDATE_STATUS_INVALID`, update manually. An older installed dashboard may require this procedure to install the updater correction in v1.1733:

1. Stop SAP-Bridge before replacing files.
2. Back up the existing `sap-dev` skill directory outside the active skills directory, preserving user-owned files.
3. Extract the new release ZIP into the active skills directory.
4. Restart SAP-Bridge from the same workspace, refresh the dashboard, and verify the intended version before retiring the backup. Preserve workspace credentials, settings, and databases; review user-owned files before restoring them from the backup.

An installed updater runs its current code while downloading a newer release. Downloading a corrected version alone does not repair an older dashboard's confirmation flow.

## Workspace vault storage from v1.1762

The encrypted credential vault and workspace settings now live in the workspace's `.sap_dev.db` database. On upgrade, an existing `.sap_credentials.json` is imported into empty vault storage and removed only after the saved data is verified. An existing database vault takes precedence over a different older credential file. Keep the database with its workspace when backing up or moving an installation; stop SAP-Bridge before making a filesystem backup, and retain the pre-upgrade credential file in that private backup when present.

Dashboard login, lock, and credential recovery apply to the selected workspace. Unlock each workspace through its own dashboard. Use normal software and database migrations to retain credentials and history. **Fresh Reinstall Database** clears credentials, connection and authentication settings, findings, runs, and version history, then returns that workspace to setup. Its confirmation requires `RESET`; the completed operation reports a database backup filename. Treat that backup as private workspace data.

## Software and tunnel updates in v1.1763

Software updates resolve the shared skill installation even when its master directory has a custom name or is reached through a Windows junction. Obsolete-file confirmation supports Unicode file names and groups a wholly obsolete folder as a single entry marked **all contents**. Review that list before approving removal.

If an update fails, the dashboard shows the failed stage, a technical reason, and available HTTP or operating-system codes, together with corrective guidance. Use those details to check connectivity, installation permissions, file locks, or bundle layout. Diagnostic messages expose technical categories while keeping raw credentials and authenticated URLs private. The installed updater handles the download; use the manual update procedure above if an older installation cannot complete the update.

Install the complete v1.1763 package and synchronize its bundled `ZCL_SAP_DEV_TUNNEL` reference through **Upgrade**. The tunnel correction preserves native request query parameters separately from request bodies, including lock, save, and unlock operations. Reconnect the tunnel browser after deploying and activating the matching reference.

The v1.1763 package retained the v1.1762 workspace storage behavior and required a separate compatibility review for incompatible development-workspace storage. Current releases include the later correction for the two known historical storage layouts. Preserve a private backup and request recovery guidance if initialization fails. **Fresh Reinstall Database** clears credentials and history.

## Current software updates

The dashboard displays the latest stable release separately from an available preview. Choose the stable update for the published production channel. A preview update is an explicit separate choice and its confirmation identifies it as a pre-release. Install the complete skill package, refresh the dashboard and synchronize its matching bundled ABAP references through **Upgrade**.

The software update confirmation shows the release notes from your installed version through the selected update, including intermediate versions when available. Review the notes alongside the license and privacy documents before starting the update. The dashboard identifies unavailable notes and links to the corresponding release pages.

## Automatic workspace preparation

After installing the current update, unlock each workspace through its dashboard. The bridge applies pending workspace conversions before native operations resume and shows preparation progress. A workspace already at the release's target version skips conversion.

Preparation verifies backups of affected originals under `.sap-dev/migration-backup/<run>/` before moving them. `migration-backup.json` records the original and backup paths, digests and sizes. Unresolved identities and competing drafts are preserved for review; `migration-review.json` identifies the preserved files and technical review reasons. Existing canonical files remain unchanged, and source history stays associated with the preserved artifacts.

The workspace version advances after conversion and preservation checks succeed. Interrupted preparation resumes its recorded plan on a later unlock. If preparation fails, retain its backups and partial progress, resolve the reported technical cause, then unlock again. Review preserved drafts and merge intended edits into freshly fetched artifacts using the current exact paths.

## 1. ABAP Reference Files Upgrade

This section displays a checklist of all core ABAP reference files (such as unified object handlers, RPC proxy classes, and navigation utilities) required to support advanced agent operations.

Install the skill package and synchronize the bundled backend reference set as one release. Use **System → ABAP Reference Files** to install the matching RPC, scratchpad and tunnel references before relying on revised debugging and object workflows. Deployment checks native creation and activation support, prepares required inactive companions and verifies backend source state. Review local extension edits in the comparison view before selecting extension components. Custom direct subclasses of `ZCL_SAP_DEV_OBJECT_HDLR` declare `describe_lifecycle` and, for procedural operations, implement `execute_lifecycle`; see [[Extensibility]] for the current contract. Historical workspace routing rows remain preserved, while active custom object support comes from the activated backend declaration.

![ABAP Reference](./images/upgrade_ABAP.png)

A more general check is performed by the connection dashboard. It will show you a yellow badge if either `sap-bridge` or the back-end files need an update:

![Upgrade Banner](./images/upgrade_banner.png)

For a tunnel connection, the backend update badge also covers a source difference in the installed `ZCL_SAP_DEV_TUNNEL` reference. Compare it with the bundled version under **System → ABAP Reference Files** before deploying and activating the matching reference. Reconnect the tunnel browser after the update.

### Key Capabilities

* **Live Version Resolution**: The Assistant compares embedded reference components directly from the `sap-bridge` binary with active versions on the target SAP backend, marking each file as:
  * `Active` (Green): Backend matches the embedded reference version exactly.
  * `Diff` (Yellow): Backend version differs from the embedded reference baseline.
  * `Not Installed` (Grey): The object does not yet exist on the SAP system.
* **Side-by-Side Diff Editor**:
  * For any file showing a `Diff` status, click the **Compare** icon (`git-compare`) to open a side-by-side code comparison.
  * Powered by the **Monaco Diff Editor**, it features full ABAP syntax highlighting and synchronized scrolling to easily spot codebase deltas before deploying.
* **Automatic Version Tracking & Safety Backups**:
  * The Upgrade Assistant is integrated directly with the bridge's local versioning timeline.
  * **Automatic Backup (`FETCH`)**: Before overwriting any file on the backend, the Assistant fetches the current live backend code and saves it as a `"FETCH"` version in the SQLite history log if it differs from the reference baseline.
  * **Update Record (`PUSH`)**: Immediately after successfully deploying the new code, the Assistant records a `"PUSH"` version in the log.
  * This guarantees that your backend edits are never lost and can be compared or restored at any time.
* **Customizable Extension Safety Warnings & Overwrite Protection**:
  * For the custom extension class components (`ZCL_SAP_DEV_RPC_EXT` main class, local definitions, and local implementations) which contain custom handler methods or ICF endpoint overrides:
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

### Create SICF endpoints

Under **System → ABAP Reference Files**, select the target connection and run **Check Status**. A **SICF** button appears in the **Actions** column of the corresponding handler's main class row:

| Endpoint | Reference row | Default service path | Connection setting |
| :--- | :--- | :--- | :--- |
| Agent RPC | `zcl_sap_dev_rpc_ext.clas.abap` | `/sap/bc/zsapdevrpc` | **Agent RPC Path** |
| Tunnel | `zcl_sap_dev_tunnel.clas.abap` | `/sap/bc/zsapdevtunnel` | **Agent Tunnel Path** |

The button requires a positively verified active handler class and is hidden when the configured endpoint is already active. Quality and Production connections remain blocked for setup. Use an eligible Development, Sandbox or Test connection with native SAP change authorization, the current bundled references, and an existing parent service path under `default_host`. Setup uses the native ADT connection, so the RPC endpoint itself can be absent during its initial creation.

1. Click **SICF** beside the desired class. The dialog fixes the endpoint kind and starts with that connection's configured path, or the default above.
2. Enter the complete **Service path** beneath an existing parent and select the **Package**. Each service-name segment supports up to 15 letters, digits, underscores or hyphens. [SICF service names are case-insensitive](https://userapps.support.sap.com/sap/support/knowledge/en/3108821); lowercase URL paths provide a consistent convention.
3. For a transportable package, use the shared **truck** picker to select an open transport request or task. With `$TMP`, the transport field is hidden and cleared. An existing endpoint retains its package and valid SAP transport assignment; reassignment is unavailable. These rules also apply to transport selection for reference-file deployment. A CTS task intended for another client must be handled through its intended client connection while retaining the assignment.
4. Choose **Create & Activate**. Setup binds the expected handler, activates the exact endpoint and verifies its state. An existing endpoint with a different handler is reported as a conflict. Inactive ancestors require explicit activation in SAP before setup can finish.
5. After verified setup, the path is saved to the corresponding setting under **Connections → Agent Settings**, and the action disappears for the active configured endpoint. If the endpoint became ready while the dialog was open, setup verifies it before saving the path without recreating it.

A user's authenticated dashboard submission supplies consent for that action. Agent-initiated creation or changes still require Object Guard approval. Both workflows retain SAP authorization, system-role restrictions and CTS checks; see [[Permissions]].

If setup fails, expand **Technical details** to inspect the failed stage and any cleanup diagnostics. The endpoint may already have been created even when the operation could not be verified. Refresh **Check Status** and inspect the endpoint before retrying. A failure leaves the connection path unchanged; `endpoint_ready_settings_failed` means the endpoint is ready but its setting could not be saved. An `endpoint_ready_cleanup_failed` result requires reviewing the launcher cleanup before retrying.

For a remote-only system with no existing direct ADT connection, first establish the tunnel inside the remote SAP session using the [[remote-only bootstrap|Connecting-to-Remote-SAP-Sessions#remote-only-bootstrap]] procedure.

## 2. Managed ABAP Reference Objects & Landscape Strategy

The Upgrade Assistant synchronizes the following reference components embedded directly inside the `sap-bridge` binary:

| Object | Type | Component Files | Role & Operational Purpose | Landscape Strategy |
| :--- | :---: | :--- | :--- | :--- |
| **`ZCL_SAP_DEV_RPC`** | `CLAS` | `zcl_sap_dev_rpc.clas.abap`<br>`*.locals_def.abap`<br>`*.locals_imp.abap` | **Core Agent RPC Gateway**: Implements `IF_HTTP_EXTENSION` to serve the ICF endpoint (`/sap/bc/zsapdevrpc`). Dispatches non-ADT commands such as dynamic SQL queries (`sap_execute_sql`), schema lookups, and extension methods. | **Transportable (DEV $\rightarrow$ Q $\rightarrow$ P)**<br>Deploy to a transportable package if read-only queries, diagnostics, or test executions are required across landscapes. |
| **`ZCL_SAP_DEV_RPC_EXT`** | `CLAS` | `zcl_sap_dev_rpc_ext.clas.abap`<br>`*.locals_def.abap`<br>`*.locals_imp.abap` | **Custom RPC Extension Class**: Subclasses `ZCL_SAP_DEV_RPC` and serves as the actual handler class configured on the SICF node. Hosts custom RPC extension methods (`sap_execute_ext_method`). | **Transportable (DEV $\rightarrow$ Q $\rightarrow$ P)**<br>Follows `ZCL_SAP_DEV_RPC`. Protected in the Upgrade Assistant against accidental bulk overwrites. |
| **`ZCL_SAP_DEV_OBJECT_HDLR`** | `CLAS` | `zcl_sap_dev_object_hdlr.clas.abap` | **Object Lifecycle Base**: Defines `describe_lifecycle` and `execute_lifecycle` for explicit custom object declarations and supported operations. | **Transportable (DEV $\rightarrow$ Q $\rightarrow$ P)**<br>Required dependency of `ZCL_SAP_DEV_RPC`. |
| **`ZCL_SAP_DEV_DEV_HELPER`** | `CLAS` | `zcl_sap_dev_dev_helper.clas.abap`<br>`*.locals_def.abap`<br>`*.locals_imp.abap` | **Development Write Helper**: Supports backend changes, including source/metadata saves, SICF service setup, transaction code creation, translations and screen maintenance. | **Local `$TMP` on eligible Development, Sandbox or Test connections.** Keep it outside transports to Quality or Production. |
| **`Z_SAP_DEV_SICF_SETUP`** | `PROG` | `z_sap_dev_sicf_setup.prog.abap` | **SICF Endpoint Setup Launcher**: Enables the dashboard to create and activate RPC and tunnel endpoints before RPC connectivity is available. | **Local `$TMP` on eligible Development, Sandbox or Test connections.** Keep it outside transports to Quality or Production, together with the development write helper. |
| **`ZCL_SAP_DEV_TUNNEL`** | `CLAS` | `zcl_sap_dev_tunnel.clas.abap` | **Nostr Relay Tunnel Gateway**: HTTP extension class serving an embedded single-page application for Nostr WebSocket tunneling when operating behind strict corporate firewalls. | **Transportable (DEV $\rightarrow$ Q $\rightarrow$ P)**<br>Can be assigned to a transportable package if tunnel access is required in staging environments, or kept in `$TMP`. |
| **`Z_NAVIGATE_TO_LINE`** | `PROG` | `z_navigate_to_line.prog.abap` | **WebGUI Deep-Link Helper**: Executable report bound to transaction `Z_SAP_DEV_NAV`. Enables deep-linking from the Web UI directly into SAP WebGUI at a specific source line. | **Transportable (DEV $\rightarrow$ Q $\rightarrow$ P)**<br>Can be transported if WebGUI deep-linking is used across test systems, or kept in `$TMP`. |

> [!IMPORTANT]
> **Landscape Transport Rule**:
> Keep **`ZCL_SAP_DEV_DEV_HELPER`** and **`Z_SAP_DEV_SICF_SETUP`** local in `$TMP` on eligible development connections and outside transports to Quality or Production. The read-only proxy classes, tunnel class and navigation helper can use transportable packages where required.

---

## 3. SQLite Database Status & Migration

At the bottom of the page, the **SQLite Database Status** card shows the health and state of your local workspace database.

![DB Status](./images/db_util.png)

* **DB Migrations Tracker**: Displays the current database schema version alongside the expected target version.
* **Integrity Validation Checklist**: Validates the local activity, diagnostics, and version history storage needed by the current release.
* **Fresh Reinstall Database**: Recreates workspace storage, including the encrypted vault. It clears credentials, connection and authentication settings, findings, runs, and version history, and returns the selected workspace to setup. The completed reset reports a private database backup filename. Use ordinary migrations when retaining workspace data is intended.
