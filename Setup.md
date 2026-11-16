# Setup

Use this guide to install SAP Bridge, connect your coding environment and add a SAP connection. Then enable the optional backend, WebGUI or Java GUI features you need. For an existing installation, follow [[Upgrade]] to preserve workspace data and update the complete runtime bundle together.

## 0. Prerequisites

- An account with active membership in your intended organization. Initial access is arranged through the [[registration and sign-in process|Sign-in-and-Organizations]]. Downloading the software alone does not grant organization access.
- A coding environment with MCP and skill support, plus [Node.js](https://nodejs.org/) with `npm` and `npx` available to the launcher and IDE.
- A supported computer: **Windows x64**, **Linux x64**, or **macOS on Intel or Apple Silicon**. The supplied launcher selects the matching executable.
- A SAP system and login with the native authorizations for the intended work. Use direct network access or a supported [[remote-session connector|Connecting-to-Remote-SAP-Sessions]]. Java GUI automation has additional prerequisites in section 6.

Review the [license](https://github.com/stud0709/sap-dev-release/blob/main/LICENSE.md) and [Privacy Statement](https://github.com/stud0709/sap-dev-release/blob/main/PRIVACY.md) before use. Usage reporting is automatic in telemetry-enabled releases, with no separate user-facing disable setting. It attributes usage to the registered account and organization, including their identifiers and available display names. The statement describes the full data list, destination and retention. The dashboard presents the installed legal texts; changed legal text requires acknowledgement after an update.

## 1. Install the skill in your workspace

Download the release ZIP from [sap-dev releases](https://github.com/stud0709/sap-dev-release/releases). Extract its complete `sap-dev` folder into your project's `.agents/skills/` directory, so the entry instructions are at `.agents/skills/sap-dev/SKILL.md`.

Alternatively, place the complete folder in your IDE's supported global skill location and register it there. Skill discovery differs by IDE: confirm that the project can find `sap-dev` before continuing. Keep the supplied instructions, launchers, executables and bundled references from the same release together.

Choose the intended project folder as your workspace. Its database contains the encrypted credential vault, settings, diagnostics and history. Keep that private workspace data when moving or backing up the project; see [[workspace vault storage|Upgrade#workspace-vault-storage-from-v11762]].

### One installation for multiple customer workspaces (symbolic links)

When working with several customer landscapes, keep one complete `sap-dev` installation in a central location and link it into each customer's project. This is the **one binary, many workspaces** setup: the executable, skill and bundled guides are shared, while each customer workspace keeps its own `.sap_dev.db`, encrypted credential vault, SAP connections, guards, source and history.

Extract the complete release folder into the shared location first. In the examples below, replace the installation and workspace paths with your own. The link points to the whole `sap-dev` folder. If a project's `.agents/skills/sap-dev` already exists, preserve that installation and move it aside before creating the link; keep the customer's workspace data in its project folder.

**Windows PowerShell**

Use an elevated PowerShell terminal, or a supported Windows installation with Developer Mode enabled; see [PowerShell symbolic-link requirements](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item#-itemtype).

```powershell
$installation = 'C:\SAPBridge\sap-dev'
$workspace = 'C:\Work\Customer-A'
New-Item -ItemType Directory -Path "$workspace\.agents\skills" -Force | Out-Null
New-Item -ItemType SymbolicLink -Path "$workspace\.agents\skills\sap-dev" -Target $installation
```

**macOS / Linux**

```shell
installation="$HOME/SAPBridge/sap-dev"
workspace="$HOME/work/Customer-A"
mkdir -p "$workspace/.agents/skills"
ln -s "$installation" "$workspace/.agents/skills/sap-dev"
```

Repeat with `Customer-B` and each additional project, using the same installation target. Open each project's link and confirm that `SKILL.md`, `references/` and `bin/` are available. If link creation reports that the destination exists or access is denied, resolve that condition before continuing. Keep the shared installation available whenever these projects use Bridge.

Start Bridge once from that shared installation and point each project's MCP configuration to the same running endpoint, as described in section 2. Ask the agent in **each project** for that workspace's dashboard URL; check its project path, then initialize or unlock that customer's vault separately. The shared installation folder is the software location; each customer project is its own workspace.

The selected account/organization and GUI installation settings belong to the running instance and are shared across its workspaces. For simultaneous independent sign-ins or different runtime versions, follow [[Server instances and workspace versions|Server-Instances-and-Workspace-Versions]]. Updating the shared installation moves all linked projects to that release; use the complete-bundle [[upgrade procedure|Upgrade]] and review any workspace-format changes before accepting them.

## 2. Start Bridge and connect your IDE

### Start the server

Open a terminal in the project folder. For a project-local installation, run:

**Windows PowerShell**

```powershell
& .\.agents\skills\sap-dev\references\start-server.cmd
```

**macOS / Linux**

```shell
bash .agents/skills/sap-dev/references/start-server.sh
```

For a global installation, substitute that installation's launcher path while keeping the intended working directory. The scripts select the executable and check prerequisites; inspect their output if a dependency is unavailable.

For the shared installation above, launch one server for all customer projects. You can select a stable, private instance-settings location explicitly, for example:

```powershell
& 'C:\SAPBridge\sap-dev\references\start-server.cmd' --state-dir 'C:\SAPBridge\instance-state'
```

```shell
bash "$HOME/SAPBridge/sap-dev/references/start-server.sh" --state-dir "$HOME/SAPBridge/instance-state"
```

Use the command for your operating system. The instance-settings directory holds shared sign-in and runtime settings; each customer workspace retains its separate project database. Reuse this server's endpoint in every project's MCP configuration.

SAP Bridge runs as a persistent HTTP/SSE server, independently of the IDE. A terminal launch keeps that terminal occupied; leave the process running while you work, or configure background startup through your operating system.

The default address is `127.0.0.1:58454`, with MCP at `http://127.0.0.1:58454/mcp`. Check the actual address reported at startup. If the requested port cannot be bound, Bridge may select another port; the IDE must use the actual endpoint.

For parallel installations or version comparisons, select separate complete bundles, ports and absolute `--state-dir` directories. The default `.instance-settings` directory belongs to the startup working directory. See [[Server instances and workspace versions|Server-Instances-and-Workspace-Versions]] before sharing an existing workspace with a newer runtime.

### Configure the MCP connection

The configuration below uses [`mcp-remote`](https://github.com/punkpeye/mcp-remote) to connect a local stdio MCP client to the running Bridge. Add the appropriate entry to your IDE's MCP configuration, preserving its other servers. Replace the port when your instance uses another one.

For a client using a JSON `mcpServers` configuration:

```json
{
  "mcpServers": {
    "sap-dev": {
      "command": "npx",
      "args": ["-y", "mcp-remote@latest", "http://127.0.0.1:58454/mcp"]
    }
  }
}
```

For a client using the `mcp_servers` TOML format:

```toml
[mcp_servers.sap-dev]
command = "npx"
args = ["-y", "mcp-remote@latest", "http://127.0.0.1:58454/mcp"]
```

Reload the IDE's MCP connection after saving. Confirm that the server connects and the skill is available. Then ask your agent:

> Connect to SAP Bridge for this project, confirm the runtime version and give me this workspace's dashboard link.

Open the complete workspace link it returns. A bare server address or another project's bookmark may not select the intended workspace. If the runtime requests a workspace upgrade, review the proposed layout/schema changes and backup guidance before accepting; see [[workspace upgrade consent|Server-Instances-and-Workspace-Versions#review-workspace-upgrades-before-accepting]].

## 3. Sign in, unlock the vault and add a connection

### Sign in and unlock

1. In the workspace dashboard, click **Sign in**, then **Open sign-in page**. Complete the hosted authentication, select the intended organization and confirm the device code shown by your own Bridge.
2. Return to the dashboard. On first use, create a separate **workspace master password**. For an existing vault, enter its master password and any enabled authenticator code.
3. Check the workspace, account and organization before continuing. Keep the vault password private and enter it in the dashboard. Unlock the vault explicitly after a Bridge restart, even when organization sign-in is remembered.

See the illustrated [[sign-in and vault flow|Sign-in-and-Organizations]] for registration, account selection and recovery. Organization selection controls feature access; it does not assign permanent organization ownership to a local directory.

### Add the SAP system

1. Open **Connections → Add System**.
2. Choose **Connection authentication** appropriate to the system:

   | Choice | When to use it |
   | --- | --- |
   | **Basic Auth** | Direct access using the SAP HTTP(S) host, port, user and password. Use the backend's HTTP service address rather than an SAP GUI application-server port. |
   | **Tunnel** | Access through an authenticated remote SAP browser. Follow [[Connecting to remote SAP sessions|Connecting-to-Remote-SAP-Sessions]] to select and pair a connector. |
   | **Cloud Credentials (OAuth2)** | A supported cloud connection using its service-key or OAuth settings. The editor offers **Import Service Key JSON** where applicable. |
   | **Manual / Dummy (Offline)** | Record a system context for disconnected/manual work. It does not establish live backend access. |

3. Enter the **System ID**, **Client** and **Language** as applicable. Choose the system's actual **Role**, and optionally set **Landscape** to group related connections. The landscape field suggests existing names.
4. Fill the authentication/network fields shown for that connection type. A blank saved password can require **Inject Password** for the running session. Save with **Save configuration**.
5. Ask the agent to test the intended connection and perform an agreed read-only check before starting changes. Check the returned system/client and any technical failure details.

For S/4HANA Cloud Public Edition, follow [[Cloud Basic Auth setup|Configuring-Access-to-S4HANA-Cloud-with-Basic-Auth]] when that is the selected authentication method. Cloud access may require communication users and arrangements; a personal browser login is not a substitute. For discovery endpoint choices, see [[API Root Paths|API-Root-Paths]].

![SAP connection card showing independent API, RPC and GUI status](./images/connection.png)

The connection card reports separate capabilities:

| Indicator or control | What it tells you |
| --- | --- |
| **API Root Path** | Status of the configured discovery/liveness endpoint. A successful response does not prove that every tool or RPC capability is available. |
| **Agent RPC Path** | Whether the configured RPC endpoint is ready. Set it up in section 4 when the required feature needs it. |
| **SAP GUI Bridge** | Availability of the separate GUI host/session. **Not started** is expected before GUI automation is started; healthy HTTP access does not start it. |
| **Telemetry** | Backend communication health and recent probe information; click it for **Health & Limits Details**. This card is separate from the automatic usage reporting described in the Privacy Statement. |
| **Edit system** / **Agent settings** | Edit connection details or endpoint settings, respectively. |
| **Hide from agent** / **Show system**, when available | Control connection visibility to the agent. These controls are separate from showing or hiding SAP GUI windows. |

Choose the actual system role rather than treating it as a writability switch. Repository and customizing writes are blocked on Quality and Production connections. Development, Sandbox and Test connections still require native SAP change settings and authorization, target guards and applicable CTS checks. Use the eligible upstream system and transport process for downstream changes; see [[Permissions]].

## 4. Setting Up RPC Proxy

Some features need the bundled ABAP RPC components in addition to native SAP endpoints, including registered extension routines. Native endpoint capabilities may be available before RPC setup. Confirm which features you need and whether their backend prerequisites are installed.

1. On an eligible Development, Sandbox or Test connection, open **System → ABAP Reference Files**, select the system and click **Refresh**.
2. Review the current [[reference inventory and landscape strategy|Upgrade#2-managed-abap-reference-objects--landscape-strategy]]. Select the required RPC classes and all their listed includes, including the object-handler base, core RPC class and extension class. Include the development helper and setup launcher where required for initial setup. Review existing extension changes before replacing them.
3. Set the **Target package** and applicable **Transport request (Task)**, then choose **Deploy & Activate Selected**. Keep `ZCL_SAP_DEV_DEV_HELPER` and `Z_SAP_DEV_SICF_SETUP` local in `$TMP` on the eligible development connection, outside transports to Quality or Production. Deploy them separately when other references use a transportable package. Follow the inventory's package and transport rules.
4. After the handler is active, click **SICF** beside `zcl_sap_dev_rpc_ext.clas.abap`. Review the service path, package and transport, then choose **Create & Activate**. The default RPC service path is `/sap/bc/zsapdevrpc`.
5. After verified setup, the dashboard saves **Agent RPC Path** for that connection. Refresh and confirm its status. The SICF action is hidden when the configured endpoint is already active. For a separately provisioned endpoint, set its path through **Agent settings**.

![Connection-specific Agent Settings](./images/agent_settings.png)

Use [[SICF endpoint setup|Upgrade#create-sicf-endpoints]] for the exact prerequisites, consent, transport and failure handling. Initial endpoint creation uses native ADT access; the RPC endpoint itself can be absent. For a remote-only system, first establish the browser connection described in [[remote-only bootstrap|Connecting-to-Remote-SAP-Sessions#remote-only-bootstrap]].

If deployment or setup is unconfirmed, retain the technical result and inspect the current reference/endpoint state before retrying. The endpoint may be ready even when saving its path or cleanup failed. Use **Refresh** and the reported corrective guidance to reconcile that outcome.

## 5. Setting Up WebGUI Deep Linking (Optional)

This opens supported source locations in **SAP GUI for HTML** from dashboard findings. It requires an available WebGUI service and native SAP authorization, and is separate from Java GUI automation.

1. Through **System → ABAP Reference Files**, deploy and activate the bundled `z_navigate_to_line.prog.abap` reference with the appropriate package and transport.
2. In SAP transaction `SE93`, create `Z_SAP_DEV_NAV` as a **program and selection screen (report transaction)**. Assign program `Z_NAVIGATE_TO_LINE` and selection screen `1000`, enable **SAP GUI for HTML** under **GUI Support**, then save using the applicable SAP change/transport procedure.
3. Refresh or reopen the relevant findings view. When the transaction is detected and GUI feature access is available, supported findings on eligible direct connections offer **Open in SAP GUI**. Open a known finding and verify its target and source location.

If navigation is unavailable, confirm the transaction, WebGUI service, connection type and permissions. Browser navigation does not establish a Java GUI automation session.

## 6. Setting Up SAP GUI for Java Automation (Optional)

Complete this section when you want the agent to inspect or operate Java GUI screens, use GUI-based customizing, or assist with GUI-triggered debugging. BC Set customizing and human-led debugging have their own prerequisites; Java automation is optional for those modes.

### 1. Prerequisites

- A full **JDK 17+** on the GUI computer.
- **SAP GUI for Java 8.10rev13 or newer**.

### 2. SAP GUI Preferences Configuration (One-Time Setup)

Where your organization's policy permits scripting:

1. In SAP GUI for Java, open **Preferences**.
2. Navigate to **Web AS ABAP → Scripting**.
3. Enable **Scripting: On**.
4. To allow reviewed automation to proceed without repeated SAP GUI prompts, clear **Notify when external script accesses SAP GUI** and **Notify when external script attempts to open a connection**.
5. Click **Save**. Bridge permissions and native SAP authorizations still apply.

![SAP GUI for Java scripting preferences](./images/sapgui_scripting.png)

### 3. Select the GUI and Java paths

1. Open **Workspace settings** in the Bridge dashboard. Under **SAP GUI for Java — this computer**, use **Browse…** to select the installation directory or `GuiStartS.jar`. If the chooser is unavailable, enter the absolute path.
2. Expand **Java runtime**. The optional **Java executable from a JDK 17+** field accepts the full executable path: `<JDK>\bin\java.exe` on Windows or the JDK's `bin/java` on macOS/Linux. Use **Browse…** when automatic discovery selects the wrong installation; leaving it blank uses automatic discovery.
3. Save the settings. These paths belong to the selected Bridge instance and apply to its workspaces. They refer to the computer running that local host. Configure a remote host on its own computer using [[Remote Java GUI setup|Running-SAP-GUI-for-Java-in-VDI]].
4. Changes apply when the host starts. Finish current GUI work before restarting Bridge to replace a running host. Restarting closes Bridge-managed GUI instances; their replacements need SAP login again.

### 4. Start using the GUI

Ask your coding agent to prepare SAP GUI for the intended connection. Bridge starts SAP Logon on demand; check the system/client and sign into SAP yourself when requested. Follow [[GUI preparation and optional selection controls|SAP-GUI-Automation#choose-the-gui-instance]] for the normal flow and manual alternatives, [[collaboration|SAP-GUI-Automation#work-with-your-agent]] for input coordination, and the same guide for [[window visibility|SAP-GUI-Automation#show-or-hide-windows]] and [[detach/stop controls|SAP-GUI-Automation#disconnect-detach-or-stop]].

For [[collaborative debugging|Debugging#collaborative-debugging-in-your-sap-gui]], you can reproduce in SAP GUI for Windows while the agent debugs through ADT. Choose [[assisted Java debugging|Debugging#assisted-debugging-with-sap-gui-for-java]] for automatic session preparation or report execution.

## 7. Workspace Code Checks

Workspace initialization creates `abaplint.json` when missing and preserves an existing file. Review its rules for your project's naming, code style and release requirements. Under **Workspace settings**, **Enable Local Lint** controls the local lint gate; SAP syntax checks retain their own behavior.

For optional API policy checks, open **Cloudification**, select the release profile, enable **Cloudification API checks** and choose **Sync SAP dataset**. Feature availability depends on your organization and account. See [[Workspace lint and Cloudification|Code-Editing#workspace-lint-and-cloudification]] for detailed configuration, check outcomes and reviewable exceptions.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The launcher or IDE cannot find `node`, `npm` or `npx` | Install Node.js and reopen the terminal/IDE so it receives the updated executable search path. Retain the launcher or adapter error if dependency installation fails. |
| MCP does not connect | Confirm Bridge is still running and the IDE points to its actual port and `/mcp` endpoint. Check adapter output, then reload the IDE connection after configuration changes. |
| Port `58454` is unavailable or Windows reports a socket-access error | Inspect the startup error and actual fallback address. Select an available permitted port with `--port`, update the MCP endpoint and use the new dashboard link. Consult the system administrator for reserved-port or network-policy constraints; see [[instance setup|Server-Instances-and-Workspace-Versions]]. |
| The dashboard selects another workspace or requests an upgrade | Ask the agent for the complete link for this project and verify the instance/version. Review the requested workspace upgrade before accepting it. |
| Sign-in succeeds but the vault is locked or an action is unavailable | Unlock this workspace separately. Check organization membership, enabled features, permissions and native SAP authorization through [[Sign-in and organizations|Sign-in-and-Organizations]] and [[Permissions]]. |
| API access works but RPC or GUI does not | Check each connection-card indicator separately. RPC deployment and Java GUI startup are independent setup steps. |
| Setup or a change times out | Preserve the technical result and verify the original operation's outcome before repeating it. Use [[Dashboard Diagnostics|Dashboard-Diagnostics]] or ask the agent to inspect fresh evidence. |

Once connected, agree on a small read-only task, verify the target system and review its result before authorizing changes. Use normal [[upgrade and backup procedures|Upgrade]] to retain credentials and history; **Fresh Reinstall Database** resets workspace data and is not an ordinary update step.
