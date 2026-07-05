# SAP-Bridge Extensibility & Customization

The `sap-dev` AI Skill supports dynamic, on-demand extensibility to customize how objects are processed, parsed, and pushed to the backend. This wiki page provides an overview of the extensibility options in the `sap-bridge` daemon.

---

## 1. Extensibility Paradigms: Plugins vs. Hooks

The daemon supports two execution models for running custom code, depending on whether the action is triggered explicitly or intercepts standard workflows:

| Paradigm | On-Demand Plugins | Aspect Hooks |
| :--- | :--- | :--- |
| **Trigger** | Explicit agent execution via `sap_execute_plugin` | Implicit intercept during `sap_fetch` or `sap_push` |
| **Primary Purpose** | Run custom diagnostics, automated tools, or batch RPCs | Customize how specific object types and aspects are fetched/pushed |
| **Directory** | `.agents/skills/<plugin-id>/` | `hooks/<hook-id>/` |
| **Inputs** | Stdin payload, environment variables | Stdin JSON containing workspace metadata and active credentials |
| **Wiki Page** | [[Plugin Development]] | [[Hook Development]] |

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

To interact securely with the SAP backend, scripts make HTTP calls back to the daemon's loopback endpoints, using the active `SAP_BRIDGE_TOKEN` as a Bearer token:
*   `POST /api/guarded/rpc`: Run registered MCP tools (e.g., `sap_execute_rfc`).
*   `POST /api/guarded/request`: Execute raw HTTP/OData requests against the backend.
*   `POST /api/guarded/sql`: Run OpenSQL queries via the ADT SQL Console.

These endpoints enforce API and Object Guards automatically to prevent unauthorized access.

---

## 4. Extensibility Dashboard & Security Management

All workspace extensions are visible and manageable via the **Extensibility** tab on the Web Dashboard:
*   **Cryptographic Verification**: The daemon checks the SHA256 checksum of every extension directory against a signature file (`.sap-dev.sig`) signed with your workspace vault's unique signing key detecting any modifications to your plugins immediately.
*   **Developer Mode**: While developing or tweaking scripts, you can toggle **Developer Mode** on to temporarily bypass signature checks.

![Extensibility Dashboard](./images/extensibility.png)