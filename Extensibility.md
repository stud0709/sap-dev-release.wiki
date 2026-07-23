# SAP-Bridge Extensibility & Customization

The `sap-dev` AI Skill supports dynamic, on-demand extensibility to customize how objects are processed, parsed, and pushed to the backend. This wiki page provides an overview of the extensibility options in the `sap-bridge` daemon.

---

## 1. When to Choose What (Decision Tree)

```mermaid
graph TD
    A["What do you want to build?"] --> B{"Is it a 3rd-party MCP server, Fiori tool, or external CLI tool engine?"}
    B -- Yes --> C["🔌 Side-Loaded MCP Extension"]
    B -- No --> D{"Do you want to intercept sap_fetch or sap_push for specific SAP object types?"}
    D -- Yes --> E["🪝 Aspect Hook"]
    D -- No --> F{"Do you want to run a workspace-local diagnostic script or batch RFC routine?"}
    F -- Yes --> G["🧩 Workspace Plugin"]
```

---

## 2. Extensibility Paradigms Comparison

The daemon supports three execution models for extending functionality:

| Paradigm | Side-Loaded MCP Tools | On-Demand Plugins | Aspect Hooks |
| :--- | :--- | :--- | :--- |
| **Trigger** | Dynamically exposed as native MCP tools to AI IDEs | Explicit agent execution via `sap_execute_plugin` | Implicit intercept during `sap_fetch` or `sap_push` |
| **Primary Purpose** | Integrate 3rd-party MCP tools, Fiori tools, & custom runtimes | Run custom diagnostics, automated tools, or batch RPCs | Customize how specific object types and aspects are fetched/pushed |
| **Directory** | `<global-skill-dir>/<extension-name>/` | `.agents/skills/<plugin-id>/` | `hooks/<hook-id>/` |
| **Inputs** | MCP JSON-RPC parameters | Stdin payload, environment variables | Stdin JSON containing workspace metadata and active credentials |
| **Wiki Page** | [[Side-Loaded MCP Tools]] | [[Plugin Development]] | [[Hook Development]] |

---

## 2. Injected Environment Variables

All custom extensions (both plugins and hooks) execute as child processes with standard environment variables injected by the daemon:

```typescript
interface ScriptEnvironment {
  SAP_BRIDGE_URL: string;       // Base URL of the bridge server (e.g., http://127.0.0.1:62144)
  SAP_BRIDGE_TOKEN: string;     // Short-lived Bearer token authorizing loopback requests
  SAP_SYSTEM_ID: string;        // Target SAP system ID (e.g., NPL)
  SAP_WORKSPACE_DIR: string;    // Absolute path of the active workspace directory
}
```

---

## 3. Guarded Loopback APIs

To interact securely with the SAP backend and store session states, scripts make HTTP calls back to the daemon's loopback endpoints, using the active `SAP_BRIDGE_TOKEN` as a Bearer token:
*   `POST /api/guarded/rpc`: Run registered MCP tools (e.g., `sap_execute_rfc`).
*   `POST /api/guarded/request`: Execute raw HTTP/OData requests against the backend.
*   `POST /api/guarded/sql`: Run OpenSQL queries via the ADT SQL Console.
*   `GET /api/guarded/settings` / `POST /api/guarded/settings`: Retrieve or update workspace settings stored securely inside the encrypted credentials vault (`.sap_credentials.json`).

These endpoints enforce security validation, and API or Object Guards automatically.

---

## 4. Extensibility Dashboard & Security Management

All workspace extensions are visible and manageable via the **Extensibility** tab on the Web Dashboard:
*   **Cryptographic Verification**: The daemon checks the SHA256 checksum of every extension directory against a signature file (`.sap-dev.sig`) signed with your workspace vault's unique signing key detecting any modifications to your plugins immediately.
*   **Developer Mode**: While developing or tweaking scripts, you can toggle **Developer Mode** on to temporarily bypass signature checks.

![Extensibility Dashboard](./images/extensibility.png)