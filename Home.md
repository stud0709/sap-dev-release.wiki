# sap-dev: an SAP ABAP MCP server

Welcome to the sap-dev-release wiki!

This project delivers a specialized [MCP](https://modelcontextprotocol.io/) server designed to bridge the gap between AI and SAP. We provide your coding agents with the ABAP tools they’ve been waiting for! 

## The ABAP Challenge

While AI-driven development is a revolutionary paradigm shift, LLMs face the same hurdles as human developers: writing code in a vacuum is prone to error. Just as you wouldn't expect a hand-written sketch to compile perfectly, an LLM cannot succeed without a feedback loop.

Because of context window limitations, AI agents require precise, high-quality tools even more than humans do.

And then there is the "SAP Factor." Much like *Isla de Muerta* from *Pirates of the Caribbean*, you can only find your way there if you already know where it is. 

## Features and guides

- [[Sign-in and organizations|Sign-in-and-Organizations]]
- [[Server instances and workspace versions|Server-Instances-and-Workspace-Versions]]
- [[Code Editing]]
  - [[ABAP language compatibility|Code-Editing#abap-language-compatibility]]
- [[Explorative Tools]]
- [[SAP GUI Automation|SAP-GUI-Automation]]
  - [[Running SAP GUI for Java in VDI|Running-SAP-GUI-for-Java-in-VDI]]
- [[Connecting to Remote SAP Sessions (Tunnel)|Connecting-to-Remote-SAP-Sessions]]
- [[Configuring Access to S/4HANA Cloud with Basic Auth|Configuring-Access-to-S4HANA-Cloud-with-Basic-Auth]]
- [[Processing ATC Findings|Processing-ATC-Findings]]
- [[Diagnostics]]
- [[Debugging]]
- [[Permissions]]
- [[Dashboard Diagnostics]]
- [[Upgrade Assistant|Upgrade]]
- [[Non-SAP]]

## Extensibility & Customization

- [[Extensibility]]

## A typical `sap-dev` workflow

Open the project you intend to work on and use its dashboard link. Your agent supplies the project context when using tools; the dashboard lets you review that workspace's connections and permissions.

### Step-by-Step Workflow

1. **Start the `sap-bridge` Server FIRST**:  
   Always start the `sap-bridge` background server **before** launching your AI IDE (VS Code, Cursor, Antigravity, etc.). Use the provided helper scripts:
   - **Windows**: `references/start-server.cmd`
   - **macOS / Linux**: `references/start-server.sh`  
   *Starting the server first ensures the persistent HTTP/SSE daemon (`http://127.0.0.1:58454/mcp`) is active when your IDE's `mcp-remote` adapter connects at startup.*

2. **Open Your AI IDE & Project Workspace**:  
   Launch your IDE with your project directory open. The IDE connects automatically to the running `sap-bridge` server via MCP.

3. **Access the Web Dashboard via Workspace Links**:  
   When your agent initiates a workspace session, `sap-bridge` automatically generates convenient URL shortcut links directly in your project root directory (e.g. `open-dashboard.url` on Windows or `open-dashboard.desktop` on Linux). Double-clicking this link opens the Web Dashboard in your browser with your project's `?workspace_id=...` pre-populated. Alternatively, ask your AI agent for the Dashboard link - this will also create the shortcut. 

4. **Sign in and Unlock the Credentials Vault**:
   Open the Web Dashboard link, sign in to your organization through WorkOS, and confirm the bridge's device code. Then enter the separate workspace master password created during [[Setup]]. Organization sign-in can be remembered for up to 30 days; vault unlock remains explicit after a bridge restart. See [[Sign-in and organizations|Sign-in-and-Organizations]] for the illustrated flow.

Once the workspace is unlocked, the AI agent can use your configured SAP systems within the organization's available features, the signed-in member's permissions, workspace guards and native SAP authorization.

> [!NOTE]
> When unlocking the workspace on the login screen, verify that the workspace directory displayed matches your active project folder.
