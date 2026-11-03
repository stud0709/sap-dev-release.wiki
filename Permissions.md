# Permissions

The `sap-bridge` Web Dashboard provides a dedicated UI to review, approve, and revoke access for the AI agent. This ensures that the agent cannot execute unauthorized actions on your SAP backend.

## General security mechanisms

- Connection settings are encrypted and not visible to the agent. 

- Workspace settings and access to raw connection data is protected by user authentication.

- You can lock workspace at any time - this locks both the UI and all agentic tools, until you log in again (the next tool call will fail with "Vault is locked" effectively locking the agent out of SAP or any other `sap-dev` MCP tool)

![Lock Workspace](./images/lock_workspace.png)

- You can enable 2FA for the dashboard (use e.g. Google Authenticator)

![2FA](./images/2fa.png)

## Permission request tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_request_api_permissions`** | Bulk-requests permissions for multiple raw SAP REST endpoints and specific OData CRUD entity sets by injecting them into the user's Pending Intercepts queue for approval. |
| **`sap_request_object_permissions`** | Submit 1–100 exact targets in `requests`. Each target is validated and reviewed independently. Use `action` and `batch_id` to inspect or cancel requests and `resubmit: true` to renew terminal requests. |

Prepare the exact known targets for the next reviewable deployment stage together. Object Guard requests and API Guard endpoint/entity-set requests keep their own scopes; reuse requests that already cover the stage.

## API Permissions (Pending Intercepts)

The agent may request access to raw REST API endpoints or OData services. You can review and manage these requests in the **Pending Intercepts** queue.

* **Method-Level Whitelisting**: Approvals are granted at the HTTP Method level (e.g., whitelisting `GET` only to restrict the agent to read-only queries).
* **OData-Specific Actions**: Approvals support matching on OData CRUD actions (READ, CREATE, UPDATE, DELETE) and Function Imports against service path patterns.

Business OData CRUD uses API Guard for the actual system, service, entity set and operation. Submit explicit entity-set and CRUD scope with `sap_request_api_permissions(odata_requests: ...)`. Development-object writes continue to use Object Guard and applicable transport checks. A retired `ODAT` Object Guard request returns `ODATA_API_GUARD_REQUIRED` with guidance to request API Guard consent.

![API Permissions](./images/api_permissions.png)

## Object Permissions (Pending Push & Activate)

Before the agent can push code or activate changes, it must request write access for specific SAP objects. These requests appear in the **Pending Push & Activate** queue.

Open a pending object to review it individually. For a temporary approval or permanent whitelist entry, review the object name, type, package and applicable transport before submitting. You can edit the grant's name, type and package. The original request is resolved only if the approved scope covers it.

Creating or editing a transaction definition (`TRAN`) uses Object Guard. Running a transaction uses SAP GUI Guard. Both approvals can coexist. On the first authenticated unlock after upgrading, ambiguous legacy `TRAN` grants are removed. Request a fresh approval in the appropriate guard if you relied on one of those grants.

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

## SAP GUI Guard (Pending Customizing, Table Maintenance & Transactions)

Before the agent can modify customizing views, edit tables via SM30/SM34, or execute general SAP transaction codes, it must request permissions. These requests appear in the **SAP GUI Guard** queue in the Web Dashboard.

### Three-Tier Governance Scopes
The SAP GUI Guard enforces granular, scope-specific governance across three distinct access tiers:

* **`CUSTOMIZING`**: Mutating configuration changes requiring CTS Transport Requests (e.g. SPRO activities, customizing tables, view clusters).
  * **Automatic Lock Detection & Pre-Binding**: When the agent attempts customizing, `sap-bridge` automatically detects any active unreleased CTS transport locks on the target object in SAP and pre-binds the assigned transport request in the Web UI approval queue.
  * **CTS Transport Enforcement**: Approvals require an active, open CTS transport request.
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
* **Scope Filter & Badges**: The SAP GUI Guard view provides interactive scope filtering (`All Scopes`, `Customizing`, `Table Maint`, `Transactions`) with color-coded badges for rapid visual triage.
* **SameSite Session Security**: All dashboard administrative session cookies enforce `SameSite: Lax` rules to protect user authentication states.

## Available MCP Tools

| Tool Name                                 | Description                                                                                                                            |
|:----------------------------------------- |:-------------------------------------------------------------------------------------------------------------------------------------- |
| **`sap_request_api_permissions`**         | Bulk-requests permissions for multiple raw SAP REST endpoints and specific OData CRUD entity sets by injecting them into the user's Pending Intercepts queue for approval. |
| **`sap_request_object_permissions`**      | Requests independent Object Guard approvals for exact targets specified by staged file path or object name and type. |
| **`sap_request_gui_permissions`**         | Requests SAP GUI automation permissions for transactions, table maintenance, or customizing from the user. |
| **`sap_request_customizing_permissions`** | Requests customizing write permissions. Specify the execution engine for this request; the user may approve the requested technology or All Engines in the Dashboard. |
