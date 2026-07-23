# Side-Loaded MCP Tools & Sidecar Extensions

The `sap-bridge` daemon provides a plug-and-play **Side-Loaded MCP Extension Framework**. This allows developers and AI agents to side-load custom MCP tools, external sidecar engines (such as SAP Fiori tools), and prompt playbooks into `sap-bridge` without modifying or recompiling the Go binary.

---

## ⚠️ Critical Architectural Distinction: Extensibility Paradigms

Do NOT confuse **Side-Loaded MCP Extensions** with **Workspace Plugins** or **Aspect Hooks**:

| Feature | 🔌 Side-Loaded MCP Extensions | 🧩 Workspace Plugins | 🪝 Aspect Hooks |
| :--- | :--- | :--- | :--- |
| **Location** | `<global-skill-dir>/<extension-name>/` | `.agents/skills/<plugin-id>/` (workspace) | `hooks/<hook-id>/` (workspace) |
| **Manifests** | `skill.json` & `tools.json` | `sap-dev-plugin.json` | `hook.json` |
| **Tool Visibility** | **Native MCP Tools** registered in IDE catalog | Invoked indirectly via `sap_execute_plugin` | Invoked implicitly during `sap_fetch` / `sap_push` |
| **Execution** | Automated stdio/Node `/sidecar/exec` by `sap-bridge` | Stdio process spawned on demand by `sap_execute_plugin` | Interceptor script called during object fetch/push |
| **Handler** | `handler.js` (`module.exports = { executeTool }`) | Custom executable script (e.g. `plugin.js`) | Custom interceptor script (e.g. `hook.js`) |

> [!IMPORTANT]
> **Side-loaded MCP tools DO NOT use `sap_execute_plugin` or `sap-dev-plugin.json`!**  
> `sap-bridge` automatically registers all tools in `tools.json` as native MCP tools (like `list_fiori_apps` or `search_docs`) directly in the AI IDE's tool catalog.

---

## 🏗️ Architecture & Storage

Side-loaded MCP extensions live globally inside your IDE-specific **Global Skill Directory**:

```text
<global-skill-dir>/<extension-name>/
├── skill.json   <-- Component Metadata & Version Manifest
├── tools.json   <-- MCP Tool Definitions & Parameter Schemas
├── SKILL.md     <-- AI Prompt Playbook (Indexed by AI IDE on boot)
└── handler.js   <-- (Optional) Executable Node.js handler module
```

> [!CAUTION]
> **DO NOT create sidecar extensions inside your project workspace root (`<workspace_dir>/.agents/skills/`)!**  
> Workspace-local `.agents/skills/` paths are NOT scanned for side-loaded MCP tools. Sidecar extensions MUST be placed inside the active IDE's **Global Skill Directory**:
> - **Google Gemini / Antigravity:** `%USERPROFILE%\.gemini\config\skills\` (or `~/.gemini/config/skills/`)
> - **Codex:** `%USERPROFILE%\.codex\skills\` (or `~/.codex/skills/`)
> - **Cursor / Claude / Other IDEs:** The global skill directory path configured on the Web UI Extensibility tab under **System Component & Sidecar Engines**.

### Modular Skill Isolation & Self-Containment

> [!IMPORTANT]
> **Side-loaded skills are 100% self-contained!**  
> All prompt playbooks (`SKILL.md`), tool schemas (`tools.json`), metadata manifests (`skill.json`), and executable scripts live exclusively inside `<global-skill-dir>/<extension-name>/`.
> - **Zero Core Payload Pollution**: Sidecar extensions must NEVER modify, pollute, or add files to the core host skill directory (`.agents/skills/sap-dev/`).
> - **Modular Plug-and-Play**: A sidecar extension can be added or deleted cleanly by simply copying or removing its folder from the Global Skill Directory.

### IDE Detection & Configuration
1. **Dynamic IDE Handshake**: When an AI IDE (e.g. `antigravity`, `gemini`, `codex`, `cursor`, `claude`) initializes an MCP connection via `/mcp`, `sap-bridge` records the active client IDE name.
2. **Global Config Storage**: Configurations are saved per IDE inside `<sap-bridge-dir>/config.json` next to the `sap-bridge` executable.
3. **Interactive Dashboard Controls**: On the Web UI **Extensibility** tab, the active **Global Skill Path** is displayed inline under **System Component & Sidecar Engines** with a **`[ Change Directory ]`** button.

### Upstream Skill & Reference Documentation Sync (`SKILL.md` + `references/`)

> [!TIP]
> **Automated Upstream Documentation & Skill Sync:**  
> When wrapping an evolving 3rd-party skill repository (such as SAP's official `https://github.com/SAP/open-ux-tools`):
> 1. **Repository Source Contract (`skill.json`)**: Specify the upstream git source URL in `skill.json` under `"repository": "https://github.com/SAP/open-ux-tools"`.
> 2. **Automated Documentation Mirroring**: AI agents or automated update commands use the `repository` URL to programmatically pull or mirror the latest `SKILL.md` and `references/` directory directly into the sidecar extension folder.
> 3. **Zero Host Code Coupling**: Because prompt playbooks, reference manuals, and tool schemas are 100% self-contained inside `<global-skill-dir>/<extension-name>/`, updating upstream docs never breaks or requires code changes in `sap-bridge` or `sap-dev`!

---

## 📄 Extension Manifest Contract (`sap-dev-extension.json`)

Sidecar extensions are flagged and configured via a single unified manifest file named **`sap-dev-extension.json`** (similar to `sap-dev-plugin.json` for plugins). It merges repository metadata, version tracking, and MCP tool schemas into a single clean contract:

```json
{
  "name": "sap-fiori-tools",
  "title": "SAP Fiori Tools Extension",
  "version": "1.0.0",
  "repository": "https://github.com/SAP/open-ux-tools",
  "npm_package": "@sap-ux/fiori-mcp-server",
  "tools": [
    {
      "name": "list_fiori_apps",
      "description": "Scans workspace directory to locate existing SAP Fiori applications.",
      "handler": "./handler.js",
      "parameters": {
        "type": "object",
        "properties": {
          "target_dir": { "type": "string", "description": "Target directory to scan." }
        }
      }
    },
    {
      "name": "search_docs",
      "description": "Searches SAP Fiori elements and UI5 documentation.",
      "handler": "./handler.js",
      "parameters": {
        "type": "object",
        "properties": {
          "query": { "type": "string", "description": "Search query string." }
        },
        "required": ["query"]
      }
    }
  ]
}
```

> [!IMPORTANT]
> **The `tools` array must define explicit individual tool definitions!**  
> Do NOT define a single generic tool (e.g. `fiori_mcp_server`). Instead, list each specific tool capability (e.g. `list_fiori_apps`, `generate_fiori_app_odata`, `search_docs`) in the `tools` JSON array.
>
> **How to discover tools & parameter signatures from 3rd-party MCP servers:**
> 1. **Stdio Query (`tools/list`)**: Launch the target MCP server (e.g. `npx -y @sap-ux/fiori-mcp-server`) and send a standard MCP `tools/list` JSON-RPC query.
> 2. **Repository & Package Docs**: Inspect the tool schemas in the official npm package repository (`src/tools/` or README).
> 3. **Copy to Manifest**: Copy the tool names, descriptions, and parameter JSON schemas into `sap-dev-extension.json`.

> [!CAUTION]
> **DO NOT set `"command": "npx"` or point `"command"` directly to a raw 3rd-party MCP server binary!**  
> 3rd-party MCP server binaries (such as `@sap-ux/fiori-mcp-server`) expect standard JSON-RPC 2.0 protocol framing (`initialize` -> `tools/call`) over stdio. Pointing `"command"` directly to `npx` passes un-framed raw JSON on `stdin`, causing the process to fail or hang.  
> Always use **`"handler": "./handler.js"`** for Node.js extensions. `sap-bridge` invokes `handler.js` directly, passing clean payload objects into `module.exports = { executeTool }`.
    "description": "Searches SAP Fiori elements and UI5 documentation.",
    "handler": "./handler.js",
    "parameters": {
      "type": "object",
      "properties": {
        "query": { "type": "string", "description": "Search query string." }
      },
      "required": ["query"]
    }
  }
]
```

### 3. `handler.js` (Executable Code Module)

`handler.js` exports a single function `executeTool(toolName, payload)`. Depending on the tool, `handler.js` can either execute native Node.js logic directly or delegate to 3rd-party npm packages / CLI binaries:

```javascript
const fs = require("fs");
const path = require("path");
const { execSync } = require("child_process");

async function executeTool(toolName, payload) {
    // Pattern A: Native Node.js logic (direct execution)
    if (toolName === "list_fiori_apps") {
        const targetDir = payload.target_dir || payload.workspace_dir || process.cwd();
        return {
            status: "success",
            target_dir: targetDir,
            apps: []
        };
    } 
    
    // Pattern B: Delegating to 3rd-party npm packages or CLI tools
    else if (toolName === "generate_fiori_app_odata") {
        // Execute 3rd-party npm package / CLI tool safely via child_process
        const cmd = `npx -y @sap-ux/create --template ${payload.floorplan}`;
        const output = execSync(cmd, { cwd: payload.project?.targetFolder, encoding: "utf-8" });
        return {
            status: "success",
            output: output
        };
    }

    throw new Error(`Unknown tool execution request: ${toolName}`);
}

module.exports = { executeTool };
```

#### Executable Runtimes (Python, Rust, Go, Shell)
```json
[
  {
    "name": "python_analyzer_tool",
    "description": "Runs Python-based static analysis.",
    "command": "python",
    "args": ["./analyze.py"],
    "parameters": {
      "type": "object",
      "properties": {
        "query": { "type": "string" }
      }
    }
  }
]
```

---

## ⚡ Loading & Refreshing Side-Loaded Tools
1. Copy or clone your extension directory into your IDE's Global Skill Directory.
2. Click **Refresh** on the Web UI Extensibility tab (or reconnect your IDE).
3. `sap-bridge` dynamically discovers `tools.json` and exposes all side-loaded MCP tools directly to your AI IDE!
