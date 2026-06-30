# Permissions

The sap-bridge Web Dashboard provides a dedicated UI to review, approve, and revoke access for the AI agent. This ensures that the agent cannot execute unauthorized actions on your SAP backend.

## API Permissions (Pending Intercepts)

The agent may request access to raw REST API endpoints or OData services. You can review and manage these requests in the **Pending Intercepts** queue.

*   **Method-Level Whitelisting**: Approvals are granted at the HTTP Method level (e.g., whitelisting `GET` only to restrict the agent to read-only queries).
*   **OData-Specific Actions**: Approvals support matching on OData CRUD actions (READ, CREATE, UPDATE, DELETE) and Function Imports against service path patterns.

![API Permissions](./images/api_permissions.png)

## Object Permissions (Pending Push & Activate)

Before the agent can push code or activate changes, it must request write access for specific SAP objects. These requests appear in the **Pending Push & Activate** queue.

![Object Permissions](./images/object_permissions.png)

## Multi-System Security & Filtering

To manage multi-system landscapes securely:
*   **System-Specific Partitioning**: The dashboard isolates access permissions by SAP System Client ID.
*   **System Filter Tab**: Users can filter active and pending permission tabs by specific SAP system IDs to easily audit permissions for different environments (e.g., development vs. QA).
*   **SameSite Session Security**: All dashboard administrative session cookies enforce `SameSite: Lax` rules to protect user authentication states.


## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_request_api_permissions`** | Bulk-requests permissions for multiple raw SAP REST endpoints by injecting them into the user's Pending Intercepts queue for approval. |
| **`sap_request_object_permissions`** | Bulk-requests permissions for multiple SAP objects by injecting them into the user's Pending Push & Activate queue for approval. |
