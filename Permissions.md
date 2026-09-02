# Permissions

The `sap-bridge` Web Dashboard provides a dedicated UI to review, approve, and revoke access for the AI agent. This ensures that the agent cannot execute unauthorized actions on your SAP backend.

## General security mechanisms

- Connection settings are encrypted and not visible to the agent. 

- Workspace settings and access to raw connection data is protected by user authentication.

- You can lock workspace at any time - this locks both the UI and all agentic tools, until you log in again (the next tool call will fail with "Vault is locked" effectively locking the agent out of SAP or any other `sap-dev` MCP tool)

![](C:\Users\YuriyDzhenyeyev\git\sap-dev-release.wiki\images\lock_workspace.png)

- You can enable 2FA for the dashboard (use e.g. Google Authenticator)

![](C:\Users\YuriyDzhenyeyev\git\sap-dev-release.wiki\images\2fa.png)

## API Permissions (Pending Intercepts)

The agent may request access to raw REST API endpoints or OData services. You can review and manage these requests in the **Pending Intercepts** queue.

* **Method-Level Whitelisting**: Approvals are granted at the HTTP Method level (e.g., whitelisting `GET` only to restrict the agent to read-only queries).
* **OData-Specific Actions**: Approvals support matching on OData CRUD actions (READ, CREATE, UPDATE, DELETE) and Function Imports against service path patterns.

![API Permissions](./images/api_permissions.png)

## Object Permissions (Pending Push & Activate)

Before the agent can push code or activate changes, it must request write access for specific SAP objects. These requests appear in the **Pending Push & Activate** queue.

![Object Permissions](./images/object_permissions.png)

## Customizing Permissions (Pending Customizing)

Before the agent can modify customizing tables, view clusters, or execute declarative GUI customizing sequences, it must request write permissions. These requests appear in the **Pending Customizing** queue.

* **View & Table Level Whitelisting**: Approvals are granted per customizing table/view or view cluster.
* **CTS Transport Binding**: When approving changes, users can bind them directly to an open CTS Transport Request.

## Execution Guard (Pending Method & Test Approvals)

Before the agent can execute ABAP extension methods (`sap_execute_ext_method`) or ABAP Unit test suites (`sap_run_tests`), it must request execution permissions. These requests appear in the **Execution Guard** dashboard.

* **Method-Level Execution Whitelisting**: Approvals can be granted for specific methods on `ZCL_SAP_DEV_RPC_EXT`.
* **AUnit Granular Testing**: Controls test suite execution by object, method, and maximum allowed risk level.

## Multi-System Security & Filtering

To manage multi-system landscapes securely:

* **System-Specific Partitioning**: The dashboard isolates access permissions by SAP System Client ID.
* **System Filter Tab**: Users can filter active and pending permission tabs by specific SAP system IDs to easily audit permissions for different environments (e.g., development vs. QA).
* **SameSite Session Security**: All dashboard administrative session cookies enforce `SameSite: Lax` rules to protect user authentication states.

## Available MCP Tools

| Tool Name                                 | Description                                                                                                                            |
|:----------------------------------------- |:-------------------------------------------------------------------------------------------------------------------------------------- |
| **`sap_request_api_permissions`**         | Bulk-requests permissions for multiple raw SAP REST endpoints by injecting them into the user's Pending Intercepts queue for approval. |
| **`sap_request_object_permissions`**      | Bulk-requests permissions for multiple SAP objects by injecting them into the user's Pending Push & Activate queue for approval.       |
| **`sap_request_customizing_permissions`** | Bulk-requests permissions for customizing tables or views by injecting them into the user's Pending Customizing queue for approval.    |
