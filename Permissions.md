# Permissions

The `sap-bridge` Web Dashboard provides a dedicated UI to review, approve, and revoke access for the AI agent. This ensures that the agent cannot execute unauthorized actions on your SAP backend.

## General security mechanisms

- Sign in to your organization, then unlock the separate encrypted workspace vault. Saved credentials remain protected by its master password and optional vault 2FA. See [[Sign-in and organizations|Sign-in-and-Organizations]].
- **Lock UI** locks the dashboard while leaving the vault available to authorized agents. **Panic** locks both UI and vault, clears temporary approvals and blocks subsequent SAP calls; requests already running may finish.
- After restarting the bridge, unlock the vault explicitly. Remembered organization sign-in does not recover its password automatically.
- Optional **Lock workspace UI when desktop locks** applies to the desktop on the machine running SAP Bridge. It locks the human UI while allowing authorized agent work to continue with the already unlocked vault.
- Enable vault 2FA using an authenticator such as Google Authenticator when required.

![2FA](./images/2fa.png)

## Organization feature access

WorkOS sign-in establishes the selected organization and member. Feature availability and role permissions are separate controls: the organization must have the feature enabled **and** the member's assigned roles must grant its permission. A feature flag alone grants no member permission, and a role cannot enable a feature outside the organization's available set.

| Control                               | Responsibility                                                                      | Product effect                                                                                                             |
| ------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Organization and feature availability | WorkOS Administrator                                                                | Sets the organization's maximum feature set and experimental rollouts.                                                     |
| Membership and role assignments | Authorized organization administrator through **Manage organization** | Invites/removes members and assigns existing roles. Role definitions and the organization feature ceiling remain separately administered. |
| Workspace vault and target guards     | Workspace user                                                                      | Protects credentials and approves particular SAP objects, endpoints, customizing and executions.                           |
| Native SAP authorization              | Customer's SAP security administration                                              | Applies backend authorizations in addition to the bridge's controls.                                                       |

Open the external-link icon beside the selected organization for [[Manage organization|Sign-in-and-Organizations#for-organization-administrators]]. This requires the actual `widgets:users-table:manage` permission and online verification; a role name alone or an offline-access grant is insufficient.

The capability groups cover SAP GUI automation, code editing, customizing, reference deployment, tunnel access, code execution, debugging, HTTP via API Guard, OData via API Guard and SAP Notes/external portal access. General read-only SAP exploration remains an authenticated baseline subject to the vault, applicable guards and native SAP authorizations. Readers within a controlled feature, such as SAP Notes, still require that feature.

Dashboard tabs and controls follow the selected account's capabilities. The available MCP tool names stay stable across sign-in and permission changes. Connection status identifies current access and the next required action; every protected call enforces its actual required capabilities. Status and documentation remain available before sign-in.

SAP Bridge evaluates feature availability for the selected organization; user-targeted flags do not raise that organization's ceiling. ATC and Cloudification have independent organization rollout flags and both require Code editing access. For example, enabling ATC for one organization can expose its tab and related tooling while Cloudification remains hidden. These experimental flags use the existing Code editing permission rather than adding separate ATC or Cloudification execution permissions. See WorkOS's [Feature Flags](https://workos.com/docs/feature-flags), [roles and permissions](https://workos.com/docs/rbac/configuration) and [custom roles](https://workos.com/docs/rbac/custom-roles) for the provider's controls.

SAP GUI access is required when the bridge itself automates a GUI action. Without it, Customizing can still use the BC Set workflow; GUI-driven customizing needs both capabilities. Debugging can observe work that a user starts in another SAP client, so it has no blanket bridge GUI dependency. Any bridge-controlled trigger must also satisfy that trigger's own capabilities and guards.

Connection health and telemetry remain visible to signed-in users when execution features, including Tunnel access, are disabled. Internal health checks over an existing tunnel do not grant access to other SAP requests, tunnel management or agent tools. A denied feature is separate from a connection outage.

Membership and feature evidence is refreshed about every five minutes while in use, bounded also by session expiry. Every remembered native sign-in receives up to **12 hours** of outage tolerance after successful online verification, with no additional role permission. The grant is bounded by native and remembered-session deadlines. The dashboard shows **Offline access** and its expiry; a red cloud-off badge beside the signed-in account shows unavailable online verification and its technical details. The bridge retries verification while in use and clears the badge after success. Offline access adds no capabilities: vault, guards and native SAP authorizations remain in force. Local sign-out or confirmed authorization rejection invalidates the grant. Remote changes reach a disconnected client on renewed verification or expiry. New protected work pauses when no valid verification or grant remains; admitted operations may finish safely and release their owned resources.

Use **System → Daemon → Refresh permissions** to request an immediate check. An eligible offline outcome is shown separately from newly refreshed online permissions. See [[Sign-in and organizations|Sign-in-and-Organizations]] for shared sign-in and recovery.

Choosing an organization establishes the feature context; it does not isolate local folders or SAP connections by organization. Use the intended customer workspace, vault and system. See [[Organization context and local workspaces|Sign-in-and-Organizations#organization-context-and-local-workspaces]].

## Permission request tools

| Tool Name                            | Description                                                                                                                                                                                 |
|:------------------------------------ |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`sap_request_api_permissions`**    | Bulk-requests permissions for multiple raw SAP REST endpoints and specific OData CRUD entity sets by injecting them into the user's Pending Intercepts queue for approval.                  |
| **`sap_request_object_permissions`** | Submit 1-100 independent Object Guard targets in requests[]. Each item is validated and reviewed separately. Use action/batch_id for status/cancel; resubmit:true renews terminal requests. |
| **`sap_request_gui_permissions`** | Requests approval for SAP GUI automation in the relevant transactions or maintenance scope. |

Prepare known targets together for the next reviewable deployment stage. Each Object Guard target is validated and approved independently; an invalid item does not discard valid siblings. Inspect each result, including a partial batch, and approve the resulting pending objects separately. Status/cancel identifies the submission by `batch_id`; `resubmit: true` renews terminal requests while reusing still-pending siblings. API Guard endpoint/entity-set requests retain their own scopes.

## API Permissions (Pending Intercepts)

The agent may request access to raw REST API endpoints or OData services. You can review and manage these requests in the **Pending Intercepts** queue.

* **Method-Level Whitelisting**: Approvals are granted at the HTTP Method level (e.g., whitelisting `GET` only to restrict the agent to read-only queries).
* **OData-Specific Actions**: Approvals support matching on OData CRUD actions (READ, CREATE, UPDATE, DELETE) and Function Imports against service path patterns.

Business OData CRUD uses API Guard for the actual system, service, entity set and operation. Submit explicit entity-set and CRUD scope with `sap_request_api_permissions(odata_requests: ...)`. Development-object writes continue to use Object Guard and applicable transport checks. A retired `ODAT` Object Guard request returns `ODATA_API_GUARD_REQUIRED` with guidance to request API Guard consent.

![API Permissions](./images/api_permissions.png)

## Object Permissions (Pending Push & Activate)

Before the agent can push code or activate changes, it must request write access for specific SAP objects. These requests appear in the **Pending Push & Activate** queue.

![Object Permissions](./images/object_permissions.png)

Agent-initiated SICF service creation, metadata changes and activation use Object Guard for the actual service identity, together with applicable SAP transport checks. A user's **Create & Activate** submission from the [[SICF setup dialog|Upgrade#create-sicf-endpoints]] is direct consent for that dashboard action and does not enqueue a second approval from the same user. Native SAP authorization, system-role restrictions and CTS checks still apply.

The SICF dialog and reference-file deployment use the shared transport picker. Local `$TMP` objects have no transport entry field. Existing objects retain valid SAP transport assignments; the picker cannot reassign them. Resolve client-specific CTS conflicts through the intended client connection while preserving the assignment.

## Cloudification Reviews and Exceptions

The **Cloudification** tab manages optional API policy for the whole workspace landscape. Object write permissions and Cloudification exceptions are separate approvals; a push must satisfy both when applicable.

1. Select the **SAP release profile** from the dropdown, enable **Cloudification API checks**, and click **Sync SAP dataset**. The sync action saves the selected settings and downloads the dataset. Use **Save settings** for later enable/disable changes.
2. Inspect **Pending reviews** after a push returns `CLOUDIFICATION_REVIEW_REQUIRED`. The row identifies the package, source object, routine, API type/name, and current source line. **Approve exact** creates an exception for that scope.
3. Review approved rules under **Exceptions**. **Add** opens a modal for a broader rule; **Remove** revokes an exception.
4. After approval, ask the agent to retry the same staged push.

An exception matches **package → source object → class method or FORM → API type and name**. For example, `ZAPP → CLAS:ZCL_APP → ZCL_APP=>RUN → CLASS_OR_INTERFACE:CL_GUI_FRONTEND_SERVICES` approves that API in the named method. The approval covers matching references regardless of usage kind and survives changes to line numbers. Renaming or moving the routine changes an exact scope. Each field accepts explicit `*` patterns; broader patterns also approve future matching references.

The policy covers API references identified by local analysis, including tables, CDS sources, functions, classes, and interfaces. Existing disallowed usage in the stored baseline remains a warning; newly introduced disallowed usage requires review. Removing an exception subjects future introductions to review while existing baseline uses continue to warn. References missing from the selected dataset are **unverified**, rather than assumed to be unreleased.

Turning Cloudification off leaves the separate workspace lint setting, ABAP Unit test-class discovery and function-parameter validation unchanged. See [[Workspace lint and Cloudification|Code-Editing#workspace-lint-and-cloudification]] for check outcomes and source coverage.

## Customizing Guard

Open **Customizing Guard** in the dashboard to review access to customizing tables, maintenance views and view clusters. The same tab handles **BC Set (Headless)** and **GUI Automation (SM30/SM34)** requests. See [[Customizing management|Customizing-Management]] for choosing an engine and planning the change.

1. Select the intended system and inspect the pending target and description. Compare them with the change proposal in your chat. Target permission is broader than the individual rows in that proposal; confirm the intended record changes separately with the agent.
2. Open the approval action and review **Requested engine** and **Approved engine scope**. Choose **BC Set (Headless)**, **GUI Automation (SM30/SM34)** or **All Engines (GUI & BC Set)** according to the access you intend to grant.
3. Review the CTS request/task. An existing unambiguous modifiable assignment can be preselected; otherwise choose an appropriate open destination with the transport picker. Client-specific customizing requests must belong to the target client. Check any proposed assignment before approving.
4. Choose the intended authorization duration or permanent approval and grant access. Review or revoke it afterward in **Active temporary access** or **Permanent whitelists**.

Engine scope, organization features and native SAP authorization are separate controls. BC Set maintenance can run without GUI automation access; GUI-driven maintenance also needs that feature. Dedicated customizing operations retain Customizing Guard and CTS checks; separately requested general GUI navigation uses SAP GUI Guard. Native table/view, change and cross-client checks remain in force. See [[transport-release invalidation|Permissions#cts-transport-request-release-auto-invalidation]] when an approved CTS destination is released.

## SAP GUI Guard (Pending Customizing, Table Maintenance & Transactions)

Open **SAP GUI Guard** to review general transaction access and non-customizing SM30/SM34 table-maintenance permissions. Customizing target and engine approvals appear in the separate [[Customizing Guard|Permissions#customizing-guard]] tab; review any separately requested GUI navigation here.

### Three-Tier Governance Scopes

Maintenance and transaction access use three scopes across the two guard tabs:

* **`CUSTOMIZING`**: Configuration changes reviewed in [[Customizing Guard|Permissions#customizing-guard]], with the target, engine scope and applicable CTS assignment. Review a preselected existing assignment or select the intended open transport before approval.
* **`TABLE_MAINT`**: Maintenance of non-customizing application or configuration tables and view clusters via SM30/SM34 without transport request assignment.
  * Grants direct database maintenance permissions without prompting for or requiring a CTS transport request.
* **`TRANSACTION`**: General SAP transaction code access (e.g., `RZ11`, `SE16`, `SU01`, `SPRO`).
  * Protects against unauthorized dynpro transitions and arbitrary transaction calls while enabling the agent to work autonomously once approved.

### Halt-in-Place & Safe Retreat Protocol

* **Halt-in-Place**: If an unwhitelisted transaction is called directly or reached mid-flow via `CALL TRANSACTION`, the engine halts immediately in place on the active dynpro without sending `/n` or aborting the transaction stack. It returns a structured `UNAUTHORIZED_TRANSACTION` error so the agent can stay on screen while requesting user permission.
* **Safe Retreat Actions**: On unwhitelisted screens, navigation actions that exit or back out (`VKey 3` Back, `VKey 12` Cancel, `VKey 15` Exit, and `/n` / `/N`) are always permitted through. This guarantees the agent can cleanly back out to a safe screen without triggering authorization blockers.
* **`SESSION_MANAGER` Exemption**: The initial SAP Easy Access screen (`SESSION_MANAGER`) is auto-whitelisted on all systems.

### CTS Transport Request Release Auto-Invalidation

To prevent agents from modifying objects or tables under closed or released transports:

* Whenever an agent runs into an object or customizing permission check, `sap-bridge` queries SAP table `E070` to verify the active status of the assigned transport request or task.
* If the transport request or task has been released (`TRSTATUS = 'R'` or `'O'`) or if its parent request is released, the permission is **immediately invalidated**—purging both the temporary approval and any permanent whitelist rules bound to that transport.
* The tool call immediately fails-fast, alerting the agent that the assigned transport request was released in SAP CTS and automatically re-enqueuing the request into the Web UI so the user can re-approve it with an active, modifiable transport.

## Execution Guard (Pending Method & Test Approvals)

The normal approval flow requires execution permission before the agent executes ABAP extension methods (`sap_execute_ext_method`) or ABAP Unit test suites (`sap_run_tests`). These requests appear in the **Execution Guard** dashboard.

* **Method-Level Execution Whitelisting**: Approvals can be granted for specific methods on `ZCL_SAP_DEV_RPC_EXT`.
* **AUnit Granular Testing**: Controls test suite execution by object, method, and maximum allowed risk level.

For a sandbox or developer connection, the user can enable **Auto-approve Execution Guard** in **Connections → Agent Settings**. This connection-specific setting defaults to off. When enabled, future AUnit tests, including all declared risk levels, and registered method executions receive automatic consent. An explicit test risk ceiling still limits the run; native selection validation, SAP authorization and other guards continue to apply. The setting creates no permanent execution grants. Turning it off restores normal consent prompts; independently approved grants retain their own scope and lifetime.

AUnit review and execution use current source evidence and native executable selections. Review individual classes or methods and the maximum risk level before approving. Source changes invalidate temporary approvals; unavailable live evidence blocks execution while retaining grants for recovery. Review links can open test classes in SAP GUI.

## Multi-System Security & Filtering

To manage multi-system landscapes securely:

* **System-Specific Partitioning**: The dashboard isolates access permissions by SAP System Client ID.
* **System Filter Tab**: Users can filter active and permanent permission tabs by specific SAP system IDs to easily audit permissions for different environments (e.g., development vs. QA).
* **Scope Filter & Badges**: SAP GUI Guard offers **All Scopes**, **Transactions** and **Table Maint (Direct DB)** filters with scope badges. Review customizing targets and engines in the separate [[Customizing Guard|Permissions#customizing-guard]] tab.
* **Browser Session Security**: Dashboard sessions use scoped cookies and same-origin checks for state-changing requests. Organization identity and vault unlock remain separate checks.

## Available MCP Tools

| Tool Name                                 | Description                                                                                                                                                                                 |
|:----------------------------------------- |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`sap_request_api_permissions`**         | Bulk-requests permissions for multiple raw SAP REST endpoints and specific OData CRUD entity sets by injecting them into the user's Pending Intercepts queue for approval.                  |
| **`sap_request_object_permissions`**      | Submit 1-100 independent Object Guard targets in requests[]. Each item is validated and reviewed separately. Use action/batch_id for status/cancel; resubmit:true renews terminal requests. |
| **`sap_request_gui_permissions`**         | Requests SAP GUI automation permissions for transactions, table maintenance, or customizing from the user.                                                                                  |
| **`sap_request_customizing_permissions`** | Requests customizing write permissions. Specify the execution engine for this request; the user may approve the requested technology or All Engines in the Dashboard.                       |
