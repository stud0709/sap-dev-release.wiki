# Connecting to Remote SAP Sessions (Nostr Relay Tunnel)

The **`sap-bridge` Tunnel** allows you to securely expose ABAP backend tools to your local AI Agent without relying on VPNs, SAP Routers, or direct ingress ports. This is highly beneficial for organizations that isolate SAP behind Citrix, Windows Virtual Desktop, or secure network silos.

The tunnel establishes an **End-to-End Encrypted (E2EE) WebSocket connection over Nostr Relays** between the local `sap-bridge` runtime and a browser session inside the secure boundary.

Choose the browser connector that fits the target system, then use the shared relay settings and pairing token below.

| Connector | SAP-side setup | SAP request execution |
| --- | --- | --- |
| **Ad-hoc** | An authenticated browser page on the target SAP origin with native ADT access. | The browser calls the available native endpoints on that same origin. |
| **ABAP-hosted** | The bundled `ZCL_SAP_DEV_TUNNEL` class and an active SICF service. | The installed tunnel handler forwards the requests. |

---

## 1. Choose the SAP-Side Setup

For the **ad-hoc connector**, continue with the relay settings and pairing token in sections 2–3, then follow [Ad-hoc browser connector](#a-ad-hoc-browser-connector). This path works without deploying the tunnel class or a new SICF service. The target system must already expose the native ADT endpoints you need. Its custom sap-dev RPC endpoint is unavailable through this connector.

For the **ABAP-hosted connector**, complete the deployment below once, then continue with sections 2–3 and [ABAP-hosted browser connector](#b-abap-hosted-browser-connector).

### ABAP-hosted deployment

When `sap-bridge` already has a working ADT connection to the target, deploy the bundled tunnel class and setup prerequisites through **System → ABAP Reference Files**. After `ZCL_SAP_DEV_TUNNEL` is active, click **SICF** in its row's **Actions** column and choose **Create & Activate**. The dialog defaults to the connection's **Agent Tunnel Path**, or `/sap/bc/zsapdevtunnel`, and saves the verified path back to that setting. See [[Create SICF endpoints|Upgrade#create-sicf-endpoints]] for package, transport and permission rules.

### Remote-only bootstrap

If the backend is reachable only from inside Citrix/VDI, establish the first tunnel from that remote session. This initial setup supplies the connection needed for later dashboard operations:

1. Connect to the target SAP system via SAP Logon or ADT inside your secure remote session (e.g. Citrix).
2. Create or navigate to the exact ABAP proxy class provided with your agent: `ZCL_SAP_DEV_TUNNEL` in your `$tmp` package.
3. In the `sap-bridge` Web UI Dashboard, click **Add System** (or edit an existing one), set Connection Auth Type to **"Tunnel"**, and click the **"Copy ABAP"** button. This copies the full `ZCL_SAP_DEV_TUNNEL` class source code directly to your clipboard. Paste it into the source code window and activate it.
4. Open SAP Transaction `SICF`.
5. Navigate to `default_host` -> `sap` -> `bc` and create a New Sub-Element named `zsapdevtunnel`.
6. Open the newly created node, navigate to the **Handler List** tab, and enter `ZCL_SAP_DEV_TUNNEL` as the handler.
7. Save the node, right-click it in the tree, and select **Activate Service**.

---

## 2. Configure Nostr Relay Settings (`nostr_settings`)

The `sap-bridge` daemon manages WebSocket transport across one or more Nostr relays using a structured JSON array (`nostr_settings`). 

![Nostr Settings](./images/nostr_settings.png)

### A. Configuration Priority & Hierarchy

Nostr settings follow a strict, non-overlaying all-or-nothing priority:

1. **Connection-Specific `nostr_settings`**:
   - If defined on the SAP connection card, it completely overrides the workspace settings.
   - The connection configuration is **100% self-contained**—there is zero field-level merging or ID-matching between connection and workspace settings.
2. **Workspace Default `nostr_settings`**:
   - If the connection card has no local Nostr JSON (left empty), the **workspace definition applies** as-is.
3. **Fallback Baseline**:
   - If neither the connection nor the workspace defines Nostr settings, the daemon automatically falls back to built-in public relays (`wss://relay.damus.io` and `wss://relay.primal.net`).

### B. Dedicated Nostr Configuration Modal

Click **"Configure Nostr..."** (or **"Configure Default Nostr..."** in Workspace Settings) to open the focused JSON editor dialog:

- **Monospace JSON Editor**: Full control over relay definitions, transport boundaries, and authentication.
- **`[Template]`**: Populates a starter template showcasing all available flags:
  ```json
  [
    {
      "id": "default",
      "relays": [
        "wss://relay.damus.io",
        "wss://relay.primal.net"
      ],
      "payload_size": 65536,
      "chunk_pacing_ms": 50,
      "identity_key": ""
    }
  ]
  ```
- **`[+ Add Group]`**: Appends an additional relay group (e.g. `corp`, `backup`) for multi-network routing.
- **`[Format JSON]`**: Validates and pretty-prints the JSON configuration.
- **`[Copy JSON]`**: One-click clipboard copy, allowing you to easily copy the workspace configuration into a connection card to customize as needed.
- **`[Nostr Identity]`**: Opens the keypair utility dialog to generate a fresh Nostr keypair or derive public keys (`npub` / hex) from an existing private key (`nsec` / hex).
- **Live Validation Badge**: Renders real-time syntax validation along with effective worst-case transport boundaries:
  - **Effective Payload Size**: $\min(\text{all groups})$ clamped to a 16 KB floor.
  - **Effective Chunk Pacing**: $\max(\text{all groups})$ delay in milliseconds to protect slower relays from rate-limiting.

> [!NOTE]
> **Channel & PSK Separation**:
> Relay groups (`nostr_settings`) govern purely the **transport layer** (where and how packets flow). Session addressing (`nostr_topic`) and end-to-end encryption (`nostr_key`, an AES-256-GCM symmetric PSK) are generated randomly per connection and stored safely in your encrypted vault. Multiple connections sharing the same relays will never cross-talk or collide.

---

## 3. Copy the Tunnel Pairing Token

In your `sap-bridge` Web UI Dashboard:

![Tunnel Connection](./images/tunnel_connection.png)

1. Ensure the system is configured with `"auth_type": "Tunnel"`.
2. On the system's connection card, click **Pairing Token** (copy icon).
3. This copies a Base64 pairing string containing the system and client, assigned Nostr topic, relay servers, and a 256-bit symmetric **Pre-Shared Key (PSK)** generated exclusively for this connection. Use the same token workflow for either browser connector.

---

## 4. Connect via Remote Session (Citrix / VDI)

### A. Ad-hoc browser connector

1. On the target system's connection card in the dashboard, click the icon-only **Copy ad-hoc tunnel bootstrap script for DevTools** button. Its **scroll-text** icon is beside **Pairing Token**.
2. In the remote browser, open a page on the intended SAP origin: the exact scheme, host and port of the target system. Prefer a trusted HTTPS connection. Any page path is suitable; `/sap/public/info` and a client query parameter are optional. For an approved HTTP connection, see [Insecure HTTP Contexts](#b-insecure-http-contexts).
3. Open that page's **DevTools → Console**, review and run the script copied from your dashboard. If the browser displays a paste-protection prompt, review the script and follow the displayed instructions. The script replaces the page with the tunnel connector.
4. Paste the **Pairing Token** into the connector and click **Connect Tunnel**. The token selects the system and three-digit SAP client. A native ADT discovery request verifies browser authentication and ADT access for that client before the connector joins the relays.
5. Confirm that the dashboard reports an active backend heartbeat and tunnel kind **`adhoc`**. Run the connection test, followed by a bounded table or source read. An agent can use `sap_bridge_status`, `sap_ping` and the corresponding read tool for these checks.
6. Keep the browser page open and awake. After navigating away or reloading the page, run the bootstrap again and reconnect.

Confirm the intended SAP origin yourself: the pairing token's system label does not independently identify the server. The browser's existing SAP authentication supplies the login, and the page's content security policy and network must permit the selected WebSocket relays. Since native SAP requests stay on the page's origin, this setup requires no cross-origin access from a development server to the target system.

#### Available operations and precise limitations

Native source and metadata reads, table queries, application logs, ST22, validation POSTs, writes and debugging retain their normal endpoint discovery, SAP authorization and configured guard checks. Support follows the actual operation's dependencies; the ad-hoc kind alone does not exclude an entire tool.

| Dependency | Ad-hoc behavior |
| --- | --- |
| Available native endpoint | Uses the browser's SAP authentication and the normal permissions for that operation. |
| Custom sap-dev RPC endpoint | RPC-dependent branches fail before dispatch with `TUNNEL_CAPABILITY_UNSUPPORTED`. This includes RPC extension methods and scratchpad execution/debugging triggers. |
| Independently owned lock context | A genuine lock needs a captured `sap-contextid` before a dependent write can continue. If that identity is missing, the acquired handle is unlocked and the operation fails before PUT. Inspect any separately reported cleanup uncertainty. Header-owned locks and resources requiring no lock retain their normal workflow. |
| Independently assigned cookies or another SAP client | Browser cookies remain browser-managed, and JavaScript cannot read `Set-Cookie`. Cookie-only context overrides and requests for a different client fail with their specific transport reason. Pair the intended client, or use a direct or ABAP-hosted connection when independent cookies are required. |

Ordinary successful responses and discovery can omit a context header. That omission alone does not reject reads or other operations. Native debugging uses its available endpoints and normal lifecycle; an RPC-backed scratchpad trigger has the separate RPC limitation above. SAP GUI automation uses the separately connected GUI agent and its normal permissions.

Use a direct or ABAP-hosted connection for an RPC-dependent action or a lock operation rejected for missing context identity.

#### Updating or switching connectors

After a product update, copy and run the current bootstrap script again; reinjection retires the previous connector. The tunnel reload action reconnects the currently injected connector, so use the copy-script button to obtain updated software. Before switching between ad-hoc and ABAP-hosted modes, finish active debugger sessions through their original connection, reset the bridge connection, and pair the selected connector.

### B. ABAP-hosted browser connector

![Tunnel UI](./images/tunnel_ui.png)

1. Within your remote VDI / Citrix environment, open the web browser (Chrome, Edge, or Firefox).
2. In SAP Transaction `SICF`, right-click your `zsapdevtunnel` service and select **"Test Service"** (or open the service URL `https://<sap-host>:<port>/sap/bc/zsapdevtunnel`). If the browser unexpectedly prompts for a username/password in a Windows Kerberos SSO environment, see [Windows Kerberos SSO Login Prompts](#6-windows-kerberos-sso-login-prompts-http-401) below.
3. Paste the Base64 **Tunnel Pairing Token** into the token input box on the page.
4. Click **"Connect Tunnel"**.
5. The browser decodes the topic and relay servers, imports the 256-bit PSK into Web Crypto API, activates **AES-256-GCM End-to-End Encryption (E2EE)**, and connects to the Nostr relays. All in-flight requests, responses, chunks, and pings are encrypted at the application layer with hardware acceleration.

---

## 5. Bidirectional File Transfer

You can securely transfer files between your local IDE workspace and the remote SAP session over the established Nostr Tunnel:

### A. Transfer a file from Local IDE to Remote Machine:

1. Open the local `sap-bridge` Web UI Dashboard.
2. On the connection tile for your system, click the **Send File** button (cloud upload icon).
3. Select the local file you wish to send. The icon will show transmission progress.
4. The connected browser tunnel receives the chunks and triggers an automatic browser download prompt to save the file on your remote machine.

### B. Transfer a file from Remote Machine to Local Workspace:

1. Open the connected browser tunnel page in your remote session.
2. In the **"Transfer File to Local IDE"** container, select a file and click **"Send File"**.
3. The browser will stream the file in chunked events. Once the local daemon reassembles and decodes the file, it will write it into your local workspace folder under `./transferred_files/`.
4. The remote UI status will update to green **"Upload complete!"** upon receiving acknowledgment from the local daemon.

---

## 6. Automating Remote SAP GUI for Java (VDI / Citrix)

If you are running **SAP GUI for Java** inside your remote desktop session (such as Citrix, Windows Virtual Desktop / Azure Virtual Desktop on Windows, or remote Mac), you can automate Dynpro screens, inspect element hierarchies, execute transactions, and perform declarative table maintenance (`SM30`/`SM34`) seamlessly across the tunnel.

The browser connectors and GUI Bridge Manager use the same timestamp and category styling in their Live Activity Logs, so relay and request activity is easier to correlate. Both browser connectors provide three helper buttons directly beneath the log to deploy and start the embedded agent:

- **`Command to start agent`**: Copies the ready-to-run startup command `java -jar sap-agent-bridge.jar <token>` with your active pairing token pre-filled.
- **`BASE64 -> Agent`**: For locked-down Windows VDI environments where browser downloads are restricted by policy, this copies a self-contained PowerShell script to your clipboard that reconstructs `sap-agent-bridge.jar` directly from in-memory Base64 without requiring external internet or file transfer access.
- **`Download SAP GUI Agent`**: If browser downloads are permitted, streams the JAR binary across the active tunnel and initiates a standard browser download.

Once `sap-agent-bridge.jar` is on your remote machine, launch SAP GUI for Java, log into your target SAP system, and start the agent (`java -jar sap-agent-bridge.jar`) in **PowerShell** (Windows) or **Terminal** (macOS). The agent automatically injects into the running SAP GUI process and hosts a local Web Manager dashboard at `http://127.0.0.1:58457/` where you can paste pairing tokens, manage system connections, and view live activity logs.

For complete setup instructions, architecture diagrams, and multi-client isolation guarantees, see the dedicated guide:  
👉 **[[Running SAP GUI for Java in VDI|Running-SAP-GUI-for-Java-in-VDI]]**

---

## Troubleshooting

### 1. Relay & Topic Configuration

- **Configuration Hierarchy (`nostr_settings`)**: If custom relay groups are defined in the SAP system card, they completely override the workspace defaults (all-or-nothing). If left empty, the connection inherits the workspace defaults.
- **Transport vs. Channel Separation**: `nostr_settings` configures purely relay transport infrastructure (`relays`, `payload_size`, `chunk_pacing_ms`, and optional `identity_key`). The channel addressing (`nostr_topic`) and payload encryption key (`nostr_key` AES-256-GCM PSK) are managed per connection and automatically encoded in the Pairing Token.
- **Firewall & Proxy Restrictions in VDI/Citrix**: If your corporate Citrix / VDI environment blocks public WebSocket relays (e.g. `wss://relay.damus.io`), configure internal corporate Nostr relays in the dedicated Nostr Configuration modal (`[Configure Nostr...]`).
- **Token Pairing Mismatch**: The **Pairing Token** encodes your effective relays, connection topic, and encryption key. If you adjust relay endpoints in `nostr_settings`, click **Pairing Token** again and paste the updated token into the browser session inside VDI/Citrix.
- **Ephemeral Security**: Tunnel messages use ephemeral Nostr events (`kind: 20000`), processed strictly in memory by WebSocket relays without persistent disk storage.
- **Large Payloads & Dynamic Arbitration**: Payloads are compressed with browser `gzip` and sliced into chunks matching the effective worst-case limit across your active relays (with dynamic NIP-11 probe clamping). If a relay drops a chunk, `sap-bridge`'s inactivity monitor automatically issues a `nack` event to fetch missing chunks from the 30-second in-memory cache.

### 2. Resolving HTTPS Host & Port on SAP (SMICM & SICF)

When executing **"Test Service"** in transaction `SICF`, the browser inside Citrix/VDI may fail to connect if SAP generates an unresolvable internal hostname or a default `HTTP` URL (e.g. `http://...:8000`).

To resolve the correct HTTPS host and port:

1. **Open Transaction `SMICM`** (ICM Monitor) in your SAP Logon session.
2. Navigate to **Goto -> Services** (or press `Shift + F1`).
3. Locate the row with **Protocol = HTTPS**. Note the **Service Name / Port** (e.g. `44300`, `443`, or `8443`) and verify that its status is **Active**.
4. **Construct the Service URL**:
   In your Citrix/VDI browser, adjust the service URL to use `https://` and the verified port from SMICM:
   `https://<sap-host-or-ip>:<https-port>/sap/bc/zsapdevtunnel`
5. **ICM Parameter Verification**: If HTTPS is inactive or missing in `SMICM`, check profile parameter `icm/server_port_<N>` in transaction `RZ11` or contact your SAP Basis Administrator to activate the HTTPS ICM service port.

### 3. Resolving "400 Session not found" Errors (SSO & Cookie Collisions)

When concurrently running multiple SAP systems (e.g., Development and Quality) via the `sap-bridge` Tunnel, ADT discovery or resource requests might fail with `400 Session not found` errors.

#### Cause:

Because the remote tunnel client page runs directly inside your browser context, it shares the browser's cookie jar. 

- If you access both systems in the same browser profile (even in different windows or tabs), the browser will send session cookies (like `sap-contextid` or `SAP_SESSIONID`) for both systems.
- If they share a parent domain (e.g. `.company.com`), or if they are routed through the same hostname, the browser sends the cookie of one system to the other.
- The SAP ADT framework rejects these mismatching/stale cookies with `400 Session not found` instead of starting a new session.

#### Solution:

You must isolate the cookie jars for each active SAP tunnel connection:

1. **Use Different Browsers (Easiest)**:
   Run one connection in **Chrome** and the other in **Edge** or **Firefox**.
2. **Use Different Browser Profiles (Best for SSO)**:
   Create a separate browser profile in Chrome or Edge. Open each tunnel client in a separate profile window. Each profile has a completely isolated cookie store and allows SSO to work independently.
3. **Use Container Tabs (Firefox Only)**:
   Install the **Multi-Account Containers** extension in Firefox. Open each tunnel connection in a separate container tab.
4. **Use Incognito Mode** in separate browser windows. 
   This won't work if your SAP system is configured with single-sign-on and you don't have separate SAP login credentials.

### 4. Browser Compatibility and Secure Contexts (Web Crypto & IE Mode)

When accessing the tunnel page in your remote session browser (Citrix/VDI), you may experience page loads that freeze on `Ready` or fail to execute cryptographic operations.

#### A. Internet Explorer (IE) Compatibility Mode

If Microsoft Edge is configured via group policy to open internal SAP sites in **IE Compatibility Mode**, the tunnel page's modern JavaScript (ES6 `const`, `Map`, arrow functions) will fail to load or compile, rendering the **Connect Tunnel** button completely unresponsive.

- **Indicators**: An Internet Explorer logo (lowercase blue "e") is visible in Edge's address bar next to the URL, or a banner says "You're in Internet Explorer mode".
- **Solution**: Copy the tunnel URL and open it in a modern browser (such as Google Chrome, Firefox, or Microsoft Edge with IE compatibility mode disabled).

#### B. Insecure HTTP Contexts

Modern browsers enforce a strict security policy that disables the **Web Crypto API** (`crypto.subtle`) in insecure contexts. Since the tunnel page utilizes `crypto.subtle` to sign events and compute chunk hashes, accessing the page over plain HTTP on a remote domain/IP (e.g. `http://sapdev.internal.corp:8000/...`) will cause script execution to fail.

- **Indicators**: The tunnel UI shows an "Insecure Context Notice" banner, or the browser console shows errors like `TypeError: Cannot read properties of undefined (reading 'digest')`.

- **Solutions**:

  For a reachable HTTP tunnel inside Citrix/VDI, try the browser-origin exception first when your organization permits that internal HTTP connection. Use the browser running inside the remote session. SSH access and PowerShell commands are optional alternatives or diagnostics for their specific scenarios.

  1. **Browser Override Flags (First HTTP Workaround)**: In Edge, open `edge://flags/#unsafely-treat-insecure-origin-as-secure`; in Chrome, open `chrome://flags/#unsafely-treat-insecure-origin-as-secure`. Under **Insecure origins treated as secure**, enter the exact SAP HTTP origin, including its port (e.g., `http://sapdev.internal.corp:8000`), and select **Enabled**. The entry contains the scheme, hostname and port; the service path and query belong in the tunnel URL. Relaunch that browser, open `http://sapdev.internal.corp:8000/sap/bc/zsapdevtunnel?sap-client=<client>`, paste the pairing token and connect. Verify that the page stays on HTTP, then run the dashboard connection test. Corporate browser policy may restrict this setting.

     The exception enables Web Crypto and preserves encrypted relay messages. The browser-to-SAP HTTP connection remains unencrypted. When SAP-side HTTPS forwarding fails certificate validation, an HTTP tunnel page selects HTTP forwarding, provided the SAP HTTP listener and service permit it. HTTPS with a valid trust chain remains the preferred secure connection.

  2. **Access via HTTPS**: Configure SSL on your SAP system and access the tunnel page via `https://` (using the HTTPS port from `SMICM`). For native HTTPS forwarding, have Basis verify the SAP SSL client trust chain as well as the server certificate.

  3. **Localhost Port Forwarding (SSH Fallback)**: When the browser exception is unavailable and you have approved SSH access to a host that can reach SAP, access the page via `http://localhost:<port>` forwarded over SSH. Browsers treat loopback addresses (`localhost` / `127.0.0.1`) as a Secure Context, fully enabling the Web Crypto and clipboard APIs even over HTTP.
     
     * **Command**:
       
       ```bash
       ssh -L 8000:<remote-sap-host-or-ip>:<remote-sap-http-port> <user>@<ssh-jump-host>
       ```
     
     * **How it works**: Run this command in your local terminal. Then navigate to `http://localhost:8000/sap/bc/zsapdevtunnel?sap-client=<client>` in your browser. The browser sees `localhost` and activates all Web Crypto APIs. The SSH client intercepts the local requests, tunnels them encrypted through the jump host, and forwards them to the remote SAP host.
  
  For an HTTP 401 login prompt, use the separate [Windows Kerberos SSO diagnostics](#6-windows-kerberos-sso-login-prompts-http-401). Those PowerShell ticket checks address authentication; the browser-origin exception addresses Web Crypto availability.

### 5. Preventing Background Tab Sleeping and Inactivity Disconnections

When running the `ZCL_SAP_DEV_TUNNEL` proxy page in a background browser tab or minimized window inside Citrix/VDI, you may observe the tunnel periodically dropping or switching from `Active` to `Stale` / `Offline` after extended periods of inactivity.

#### Cause:

Modern web browsers (Google Chrome, Microsoft Edge, Firefox, Safari) enforce aggressive power and memory-saving policies:

1. **JavaScript Timer Throttling**: After a tab has been in the background for more than 5 minutes, browsers clamp `setInterval` execution from 15 seconds down to **once every 60+ seconds**. Because the `sap-bridge` daemon expects regular heartbeats within 60 seconds, timer throttling triggers an inactivity watchdog timeout and marks the tunnel as `Stale` or `Offline`.
2. **Memory Saver & Sleeping Tabs (Tab Discarding)**: Chromium-based browsers (Chrome and Edge) automatically "freeze" or "discard" background tabs that haven't been actively viewed in 1–2 hours to reclaim system RAM. Freezing a tab terminates all active WebSocket connections immediately.
3. **Relay & NAT Timeouts**: Public or corporate Nostr relays and intermediate network firewalls drop idle WebSocket connections after 60–120 seconds of silence. If background throttling pauses outgoing heartbeats, the connection drops silently.
4. **OS Efficiency Mode & App Nap**: When browser windows are minimized, Windows places the process into Efficiency Mode (EcoQoS) and macOS engages App Nap, deprioritizing network socket processing.

#### Solutions:

1. **Exclude the SAP URL from Sleeping Tabs in Browser Settings (Recommended)**:
   Add your SAP server URL to your browser's performance and sleeping tabs exception list so the tunnel tab is never put to sleep or throttled:
   
   * **Google Chrome**: Navigate to `chrome://settings/performance` → Under **Memory Saver** / **"Always keep these sites active"**, click **Add** and enter your SAP domain/URL (e.g. `https://<sap-host>:<port>`).
   * **Microsoft Edge**: Navigate to `edge://settings/system` → Under **"Never put these sites to sleep"** (Sleeping Tabs settings), click **Add** and enter your SAP tunnel URL.

2. **Keep the Tab in a Dedicated Window**:
   Instead of minimizing the browser window or burying the tunnel page behind inactive tabs, keep the `ZCL_SAP_DEV_TUNNEL` page in its own separate small browser window on your desktop. Browsers prioritize open windows over minimized or backgrounded tabs.

3. **Auto-Recovery on Tab Focus**:
   If the browser has frozen the tab or dropped relay connections while you were away, simply clicking into or focusing the `ZCL_SAP_DEV_TUNNEL` browser tab will instantly wake the JavaScript runtime, reconnect any dropped relay WebSockets, and send an immediate catch-up heartbeat ping to restore the connection.

### 6. Windows Kerberos SSO Login Prompts (HTTP 401)

If the SAP HTTPS service unexpectedly displays a browser username/password prompt instead of logging you in automatically, authentication has not completed. This can occur before the tunnel page loads, even when another SAP system works in the same browser.

For environments using **Windows Kerberos/SPNEGO SSO**, explicitly requesting the SAP HTTP service ticket is an optional diagnostic step and possible temporary workaround:

1. Open **PowerShell on the machine where the browser runs**, inside the same Windows user session. For a browser inside Citrix/VDI, run the command inside that remote session.
2. Replace `sapqa.example.com` below with the fully qualified SAP hostname from the HTTPS service URL, then run:

   ```powershell
   & "$env:WINDIR\System32\klist.exe" get HTTP/sapqa.example.com
   ```

   The standard service principal name (SPN) is `HTTP/<sap-host-fqdn>`, including for HTTPS. DNS aliases and browser policies can change the SPN used by the browser; ask your SAP Basis/AD administrator to verify the actual SPN if this test does not match browser behavior.

3. If Windows reports that the ticket was retrieved successfully, retry the same HTTPS service URL. Once the tunnel page loads, continue with the pairing token and **Connect Tunnel** steps.

**Why this can help:** Unlike plain `klist`, which lists cached tickets, `klist get` requests a service ticket for the current Windows logon session. The browser may then use the cached ticket for SSO. Use the explicit Windows executable path because Java also provides a `klist` command with different options and does not support this `get` syntax.

**Interpretation:** A successful ticket request confirms that Windows can obtain a ticket for that SPN; it does not prove that the browser sends it or that SAP accepts and maps it to a user in the target client. If login succeeds afterward, treat this as a possible workaround rather than a confirmed root-cause fix. The command does not change SAP or Active Directory configuration and is not a required tunnel setup step.

**If the problem recurs:** Capture the failed browser authentication exchange and start a short SAP SPNEGO trace **before** rerunning `klist get`. In the target SAP system, use transaction `SPNEGO` -> **Goto -> SPNego Tracing**, or ask SAP Basis to collect the trace. Stop the trace after reproducing the issue. A trace started only after login succeeds cannot explain the earlier failure.

References: [Microsoft Windows klist documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist), [Chromium HTTP authentication and SPN generation](https://new.chromium.org/developers/design-documents/http-authentication/), [SAP SPNEGO tracing instructions](https://help.sap.com/docs/SAP_SINGLE_SIGN-ON/df185fd53bb645b1bd99284ee4e4a750/70256d228ebc44dc8ccb65e267726a50.html).
