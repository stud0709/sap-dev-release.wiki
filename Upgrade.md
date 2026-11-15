# Upgrading SAP Bridge

Update the complete SAP Bridge installation, then review its workspace preparation and bundled SAP references. These are separate steps: installing a new executable does not by itself update an SAP system or a browser connector. Use this guide to choose the update, preserve your work and verify the result.

## Before updating

1. Identify the Bridge instance, skill installation, workspace and SAP connections you intend to update. For parallel versions, use separate complete bundles, ports, instance state directories and workspaces as described in [[Server instances and workspace versions|Server-Instances-and-Workspace-Versions]]. Shared SAP accounts, GUI engines and backend reference objects remain shared resources.
2. Save local drafts and open SAP work. Ask the agent to finish or reconcile outstanding writes, debugger activity, locks and GUI automation before replacing software or a connector. Pause editors and generators while workspace preparation changes file paths.
3. Keep private backups of the installation, relevant workspaces and instance settings before proceeding. Stop affected Bridge instances before filesystem copies of workspace databases or instance state, and keep the workspace files and database together. Preserve user-owned installation files outside the active skills directory. Restart the current installation after the backup if you will use its dashboard updater.
4. Read the target release notes and review custom ABAP extension changes before selecting references for deployment. A backup of the local installation is separate from an SAP source/transport baseline and does not reverse changes already made in SAP.

The current default instance state directory is `.instance-settings` beneath the startup working directory; `--state-dir` selects another absolute directory. Preserve that directory as well as workspace data. Older per-user instance settings are not automatically imported into the current instance; keep their originals and configure the selected instance through its dashboard.

## Update the software

### Use the dashboard updater

1. Open the intended workspace dashboard and select **System → System & database status**. Check **Installed Version**, **Latest Stable Release** and **Latest Preview**.
2. Choose the stable **Update to …** action for the normal release channel, or explicitly choose **Update to preview** when you intend to install a pre-release. Verify the target version and channel in the update dialog.
3. Review the release notes, license agreement and Privacy Statement. Use the comparison controls when offered, complete the required acknowledgements, then choose **Agree & update**.
4. If asked to remove obsolete installation files, review the full list. A folder marked **all contents** includes everything below it. Preserve any user-owned material before choosing **Confirm & update**, or choose **Cancel update** at that review step.
5. Let the updater finish and reconnect. Refresh the dashboard and reload the IDE's MCP connection as needed. Verify the running version and the complete dashboard link for the intended workspace before continuing.

An update can outlast its dialog. Closing a dialog or losing a reply does not establish that the issued update was cancelled. Inspect the current update status and running version before submitting another attempt. If a failure is reported, retain its stage, technical reason and corrective guidance; see the manual procedure below when the installed updater cannot complete the update.

The installation's updater performs the replacement. Downloading a newer release does not change the behavior of an older updater that is still running.

### Manual update when auto-update fails

Use this procedure when the updater cannot complete the update, including an unresolved `UPDATE_STATUS_INVALID` result:

1. Reconcile the outstanding update attempt and finish native SAP/GUI work. Stop the affected Bridge instance and confirm it is stopped before replacing its files.
2. Move the old complete `sap-dev` directory to a private backup location outside the active skills directory. Keep user-owned files for review.
3. Download the intended [release ZIP](https://github.com/stud0709/sap-dev-release/releases) and extract its complete `sap-dev` folder into the active skill location. This gives the installation one matching set of executables, entry instructions and bundled guides/references.
4. Start it using the intended workspace, port and instance state directory. Follow [[Setup]] for launcher and IDE configuration. Refresh the dashboard, reconnect the IDE and verify the runtime version.
5. Retain the backup until workspace access, required SAP capabilities and customizations have been verified. Review user-owned files individually before restoring them into the new installation.

Replacing the complete installation also clears obsolete distributed files that older in-place updaters could leave behind. Keep workspace credentials, source and history with the workspace; a clean installation is separate from resetting its database.

## Automatic workspace preparation

Open each affected workspace through its own dashboard. When its layout or database schema needs an update, the dialog shows the actual existing and requested format/schema transitions and asks for **Update workspace (irreversible)** or **Cancel**. Review those transitions during the ten-second countdown. Cancel is available immediately and leaves the workspace unchanged; accepting permits the pending migration.

Changing the Bridge build alone does not prompt for migration consent or restrict otherwise format-compatible builds. After a real migration, the resulting layout and database schema determine runtime compatibility. Keep a private backup before accepting if you need an earlier-runtime rollback, and use separate workspaces for version comparisons. A different instance directory does not undo a workspace conversion. See [[workspace format boundaries|Server-Instances-and-Workspace-Versions#review-workspace-upgrades-before-accepting]].

After consent, sign in and unlock the separate workspace vault. Remembered organization sign-in does not unlock the vault after a Bridge restart. Review any changed legal text when prompted. See [[Sign-in and organizations|Sign-in-and-Organizations]].

The dashboard shows pending preparation before native work resumes. Already prepared workspaces skip the conversion. Preparation preserves affected originals and verifies backup copies under `.sap-dev/migration-backup/<run>/` before moving originals. Keep:

- **`migration-backup.json`**: the original/backup paths, digests and sizes.
- **`migration-review.json`**: preserved files with unresolved identities or competing drafts, and their technical review reasons.

Existing canonical files and preserved draft/history associations are retained under the conversion rules. Review the lists before resuming old edits, and ask the agent to merge intended changes into freshly fetched editing artifacts. Preserved drafts supply context; they are not a fresh SAP baseline.

The storage conversion is marked complete only after its conversion and preservation checks succeed. Interrupted preparation resumes its recorded plan on a later unlock. If it fails, retain backups and partial progress, resolve the reported technical cause, then unlock again. Avoid changing recorded versions or discarding the recovery files to force work past an incomplete conversion. On Windows, preparation requires a local fixed NTFS drive; preserve workspace files and database together when arranging a supported move.

### Workspace vault storage from v1.1762

The encrypted vault and workspace settings live in the workspace's `.sap_dev.db` database. When upgrading an older workspace, an existing `.sap_credentials.json` is imported into empty vault storage and removed only after the saved data is verified. An existing database vault takes precedence over a different older credential file. Retain that original credential file in the private pre-upgrade backup when present.

Keep the database with its workspace when moving or restoring it. If older workspace storage cannot be prepared, retain the original files and diagnostics and request recovery guidance. Use normal migrations to retain credentials and history; a database reset clears them.

## 1. ABAP Reference Files Upgrade

Install the complete current runtime and review its bundled backend reference set together. In **System → ABAP Reference Files**, select the intended SAP connection and choose **Refresh**. Backend reference deployment needs the applicable account feature access, an eligible Development, Sandbox or Test connection, native SAP authorization and SAP change/CTS prerequisites. Quality and Production changes follow the upstream transport process. Classic bundled reference deployment is not applicable to non-ABAP systems or the dashboard's pure-ADT Cloud mode.

A connection card can flag backend reference attention:

![Connection card flagging a backend reference update](./images/upgrade_banner.png)

Use the refreshed reference list to establish the actual state. Release labels identify the supplied set; matching content checksums can remain compatible across different release labels. A failed read or unavailable comparison is not proof that a reference is absent or outdated.

| Status | What you do |
| --- | --- |
| **Active** | The active backend source matches the bundled reference. No replacement is needed for that component. |
| **Diff** | Use **Compare this file** to inspect backend changes against the bundled source before choosing a deployment. |
| **Inactive** | Inspect the active/inactive state and comparison, then resolve the intended version before deploying or activating. |
| **Not Installed** | Confirm the intended target and required component, then review its package and transport before installation. |
| **Err** or an unavailable result | Retain the technical cause and restore a reliable read before making a replacement decision. |

### Review and deploy the selected references

1. Review the [[reference inventory and landscape strategy|Upgrade#2-managed-abap-reference-objects--landscape-strategy]] below. Select the required components and their related includes as a coherent set. **View ABAP** opens a bundled source reference; **Compare this file** compares it with the retrieved backend source where available.
2. Preserve existing `ZCL_SAP_DEV_RPC_EXT` customizations before selecting its main class or includes. Review the complete selection, including after using bulk selection, because extension components can be included. Reconcile custom changes with the current references and read any overwrite confirmation before proceeding. See [[Extensibility]].
3. For new objects, review **Target package**. For a transportable package, use the **truck** picker beside **Transport request (Task)** to select an eligible open request/task. Existing objects retain their package and valid SAP assignment. A task belonging to another client must be handled through its intended client connection.
4. Keep the development helper and setup launcher local in `$TMP`, as described in the inventory. Deploy those separately when other new references use a transportable package.
5. Choose **Deploy & Activate Selected**. Watch the deployment result, then **Refresh** and inspect the active backend state. Deployment can involve inactive source, activation and cleanup with different outcomes; cancelling the wait or receiving a failure does not prove that SAP was unchanged.
6. Review retained source versions in **Versioning** where available and verify that any custom extension behavior is preserved. Ask the agent to perform an agreed capability check before resuming dependent work.

The deployment workflow records source baselines and outcomes in local version history. Verify the needed baseline is present and keep your own SAP source/transport evidence for important customizations. Local history is not a universal backup or automatic rollback of SAP changes.

If deployment fails, retain the primary result and any activation, verification, history or cleanup failure separately. Inspect the current active/inactive source and locks before repeating a write. A failed cleanup can follow a successful change; an unconfirmed activation can need reconciliation rather than a fresh deployment.

### Create SICF endpoints

In the refreshed list, **SICF** appears beside the corresponding handler's main class when the handler is positively verified active and its configured endpoint is not already active:

| Endpoint | Reference row | Default service path | Connection setting |
| --- | --- | --- | --- |
| Agent RPC | `zcl_sap_dev_rpc_ext.clas.abap` | `/sap/bc/zsapdevrpc` | **Agent RPC Path** |
| Tunnel | `zcl_sap_dev_tunnel.clas.abap` | `/sap/bc/zsapdevtunnel` | **Agent Tunnel Path** |

Use an eligible Development, Sandbox or Test connection with native SAP change authorization, the required current references and an existing parent service path under `default_host`. Setup uses native ADT access, so the RPC endpoint itself can be absent during initial setup.

1. Click **SICF** beside the desired class. The dialog identifies the endpoint kind and starts with its configured path or the default above.
2. Enter the complete **Service path** beneath an existing parent and select **Package**. Each service-name segment accepts up to 15 letters, digits, underscores or hyphens. Use the exact agreed service path.
3. For a transportable package, use the **truck** picker to select an eligible open request/task. With `$TMP`, the transport field is hidden and cleared. An existing endpoint keeps its package and valid SAP transport assignment; this action does not reassign it.
4. Choose **Create & Activate**. The action binds the expected handler, activates the endpoint and verifies its state. A different existing handler is a conflict. Inactive ancestors need explicit activation in SAP before setup can finish.
5. After verified setup, confirm that the path was saved under the connection's **Agent settings** and that its status is ready. If an endpoint became ready while the dialog was open, the action verifies it before saving rather than recreating it.

Your authenticated dashboard submission is consent for this action. Agent-initiated changes still require Object Guard approval. Both retain native SAP authorization, system-role restrictions and CTS checks; see [[Permissions]].

If setup fails, expand **Technical details**. The endpoint may already have been created even when verification, saving its connection setting or cleanup failed. A failed operation leaves the connection path unchanged unless saving was confirmed. **Refresh**, inspect the endpoint and reconcile any cleanup before retrying.

For a remote-only system, first establish a console or extension connection in the authenticated remote SAP browser, then deploy references and use this SICF action. See [[remote-only bootstrap|Connecting-to-Remote-SAP-Sessions#remote-only-bootstrap]] for the steps and the manual alternative when browser connectors are unavailable.

## 2. Managed ABAP Reference Objects & Landscape Strategy

The running Bridge supplies the authoritative reference set. Use its current list and bundled source views when selecting components, including related class includes. The inventory below explains their purpose and transport boundary; detailed extension contracts are supplied by the skill and bundled ABAP references.

| Object | Component files | Purpose | Landscape strategy |
| --- | --- | --- | --- |
| **`ZCL_SAP_DEV_OBJECT_HDLR`** | `zcl_sap_dev_object_hdlr.clas.abap` | Base for supported custom object handlers; required by the core RPC class. | Transportable where the dependent RPC reference set is needed. |
| **`ZCL_SAP_DEV_RPC`** | `zcl_sap_dev_rpc.clas.abap` and its local definition/implementation includes | Core RPC capabilities that supplement native SAP endpoints. | Transportable where these capabilities are needed; native authorization still applies. |
| **`ZCL_SAP_DEV_RPC_EXT`** | `zcl_sap_dev_rpc_ext.clas.abap` and its local definition/implementation includes | RPC handler and registered custom extension routines. | Follows the core RPC set. Preserve and reconcile existing customizations before replacement. |
| **`ZCL_SAP_DEV_DEV_HELPER`** | `zcl_sap_dev_dev_helper.clas.abap` and its local definition/implementation includes | Development write support, including source, metadata, transaction and screen maintenance. | Local **`$TMP`** on eligible Development, Sandbox or Test connections; outside transports to Quality or Production. |
| **`Z_SAP_DEV_SICF_SETUP`** | `z_sap_dev_sicf_setup.prog.abap` | Initial RPC/tunnel endpoint setup before RPC connectivity is available. | Local **`$TMP`** on eligible Development, Sandbox or Test connections, alongside the development helper; outside downstream transports. |
| **`ZCL_SAP_DEV_TUNNEL`** | `zcl_sap_dev_tunnel.clas.abap` | ABAP-hosted remote browser connector. | Transportable when needed downstream, or local `$TMP` for local use. |
| **`Z_NAVIGATE_TO_LINE`** | `z_navigate_to_line.prog.abap` | WebGUI source navigation through transaction `Z_SAP_DEV_NAV`. | Transportable where deep linking is needed, or local `$TMP`. See [[WebGUI setup|Setup#5-setting-up-webgui-deep-linking-optional]]. |

Deploy transportable components through the intended development/transport process for Quality and Production. Keep the two development-only helpers outside those transports. A transportable component does not grant backend change authority by itself.

## Refresh browser connectors and remote GUI hosts

After updating Bridge, replace a browser extension with the supplied current ZIP, or recopy and run the current console bootstrap. Refreshing an older injected console script does not obtain new code. For ABAP-hosted mode, deploy the matching tunnel reference, then ensure the remote page is running that version and pair again when required. Follow [[Connector updates and recovery|Connecting-to-Remote-SAP-Sessions#finish-update-or-recover]].

For remote Java GUI automation, obtain the matching `sap-agent-bridge.jar` and follow [[remote host updates|Running-SAP-GUI-for-Java-in-VDI#6-finish-or-update-the-host]]. Finish managed GUI work before restarting its host; new instances need SAP login again. An attached user GUI may also require a restart when an incompatible loaded agent is reported. See [[GUI lifecycle controls|SAP-GUI-Automation#disconnect-detach-or-stop]].

Complete or reconcile native work through its original connection before switching executors. A browser or host restart can lose retained request recovery information. Verify uncertain SAP outcomes before issuing replacements.

## 3. SQLite Database Status & Migration

Under **System → System & database status**, review **Database Path**, **Active Schema Version** and **Incremental schema migrations** for the selected workspace. The installed software version and release channels are shown alongside database information, but they represent different states.

Normal schema migrations and workspace preparation retain authorized data under their recovery rules. If a migration or integrity check fails, preserve the private database, workspace files, backups and technical result. Resolve the reported cause or request recovery guidance before retrying. A successful software installation alone does not establish that every workspace conversion or backend reference update completed.

### Fresh reinstall database

Use **Fresh reinstall database** only when you intend to recreate this workspace's storage. It clears credentials, connection and authentication settings, findings, runs and version history, then returns the workspace to setup. It does not perform an ordinary software upgrade or repair the SAP backend.

The dashboard asks for confirmation and then requires **`RESET`**. A completed operation reports a private database backup filename. Keep that backup and the result; do not assume that a missing response means no reset occurred. Verify the selected workspace and preserve a separate private backup before choosing a destructive reset.

## Verify the completed upgrade

- Confirm the intended running version, instance, workspace and IDE endpoint.
- Sign in and unlock the workspace; finish or reconcile preparation and migration results.
- Refresh required SAP references and endpoints, preserving agreed customizations and transport boundaries.
- Reconnect updated browser/GUI components and confirm the intended SAP system/client with an agreed read-only check.
- Retain backups and unresolved technical evidence until the required workflows have been verified. Use [[Dashboard Diagnostics|Dashboard-Diagnostics]] and [[Diagnostics]] when further investigation is needed.
