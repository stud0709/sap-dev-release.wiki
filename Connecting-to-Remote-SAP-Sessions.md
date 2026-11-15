# Connecting to remote SAP sessions

Use a tunnel when SAP is reachable from a remote desktop, such as Citrix or AVD, while your coding agent and SAP Bridge run on your own computer. A browser in the remote session forwards requests through an encrypted relay connection. Your computer needs no direct inbound connection to the SAP network.

## Choose your connector

| Connector | Choose it when | What you need |
| --- | --- | --- |
| **Chrome/Edge extension** | You want to reuse a SAP browser login, including native debugging contexts held in HttpOnly cookies. | The supplied extension, a logged-in SAP tab and permission to load the extension. No SAP tunnel-class deployment is needed. |
| **Console script** | You want an ad-hoc connection without installing an extension. | A logged-in page on the intended SAP address and access to its browser console. Debugging needs a separate support check. |
| **ABAP-hosted** | You want the deployed tunnel service, including access to installed Bridge RPC capabilities. | The bundled tunnel class and an active SICF service, deployed through your approved landscape process. |

All three use the system/client's **Pairing Token** and relay settings. Native SAP endpoints, your SAP login and the Bridge's permissions determine which operations are available. The extension and console connectors use native endpoints; operations requiring the custom Bridge RPC endpoint need an ABAP-hosted or direct connection with that endpoint installed.

## 1. Prepare the connection

1. In your local Bridge dashboard, add or edit the intended SAP system and choose **Tunnel** under **Connection authentication**. Check its system ID and three-digit client.
2. For the ABAP-hosted connector, **Copy ABAP** copies the class source for deployment. **Browser Extension** downloads the extension ZIP; the console-script copy button is on the connection card. **Guide** opens setup instructions.
3. In the remote browser, establish the intended SAP login and verify the SAP address. Use a trusted HTTPS connection where available. The browser and network must permit the selected WebSocket relays; your organization's browser policy can restrict consoles or extensions.

![Tunnel authentication and deployment options in the system editor](./images/tunnel_deployment.png)

### Relay settings

Leave custom relay settings empty to use the supplied defaults, or choose **Configure** beside **Nostr Relay** in the system editor. The **Configure** button beside **Nostr relay** in workspace settings sets the workspace default.

- A connection's relay definition replaces the workspace definition in full.
- With no connection definition, the workspace definition applies.
- With neither definition, the current defaults are `wss://relay.nostr.net` and `wss://relay.snort.social`.

Public relays can be used, but **we recommend running your own Nostr relay for privacy and stability**. Operating it yourself gives you control over access, logging, capacity and maintenance, with less dependence on public-service quotas or policy changes.

For example, the upstream [nostr-rs-relay Docker image](https://hub.docker.com/r/scsibug/nostr-rs-relay/) provides `scsibug/nostr-rs-relay:0.9.0` as a stable deployment option. Follow its [deployment instructions](https://github.com/scsibug/nostr-rs-relay/blob/master/README.md) and [TLS reverse-proxy guide](https://github.com/scsibug/nostr-rs-relay/blob/master/docs/reverse-proxy.md), then use your own `wss://` relay address in the connection or workspace settings. Both the local Bridge and remote browser must be able to reach it. Copy a fresh pairing token after changing the relay definition.

![Relay configuration dialog](./images/nostr_settings.png)

Use **Template** for a starting configuration, **+ Add Group** for another relay group, and **Format JSON** to validate and format it. To use only your own relay, replace the public relay entries rather than adding it alongside them. For example:

```json
[
  {
    "id": "default",
    "relays": ["wss://relay.example.com"],
    "payload_size": 65536,
    "chunk_pacing_ms": 50,
    "identity_key": ""
  }
]
```

The dialog shows effective payload and pacing limits across your groups. **Copy JSON** helps you reuse a configuration. **Nostr Identity** supplies the optional relay identity-key utility; keep private keys private. Use an approved corporate relay if your remote network blocks public relays.

## 2. Copy the pairing token

On the local connection card, click **Pairing Token**. It contains the target system/client, selected relays and private encryption information. Keep it within your authorized working session and out of shared screenshots, messages and reports.

![Connection card with pairing-token and console-script controls](./images/tunnel_connection.png)

Copy a fresh token after changing relay settings. If the connector rejects a token, copy it again from the intended Bridge instance rather than editing its encoded contents. The token's system label does not by itself prove that you opened the correct SAP server.

## 3. Connect in the remote browser

### A. Ad-hoc browser connector

1. On the local connection card, click the **scroll-text** button beside **Pairing Token**. Its tooltip is **Copy ad-hoc tunnel bootstrap script for DevTools**.
2. In the remote browser, open a page on the intended SAP origin: its exact scheme, hostname and port. Any page path is suitable; `/sap/public/info` and a client query are optional. Complete SAP login for the intended client.
3. Open **DevTools → Console**, review the copied script and run it there. Follow any browser paste-protection instructions after reviewing it. The script replaces that page with the connector.
4. Paste the pairing token and choose **Connect Tunnel**. The connector checks native ADT access before joining the relays.
5. Review any target-identity warning. A reported system/client mismatch prevents pairing. If identity could not be verified automatically, confirm the SAP address and client yourself before using the connection.
6. Check the local dashboard's **Backend Ping**, run the connection test and ask the agent for a small source or table read. Keep this page open and the remote desktop awake.

Before debugging, choose **Check debugging support** from a fresh SAP browser session, with other browser ADT activity closed and no requests running. This creates and closes a temporary SAP context. A successful ordinary read does not establish debugging support. If support is unknown or unavailable, use the extension or ABAP-hosted connector as appropriate; HttpOnly-only contexts need one of those alternatives.

### B. ABAP-hosted browser connector

#### 1. Deploy the proxy in SAP (one-time setup)

With a working native ADT connection, open **System → ABAP Reference Files**, select the target and deploy the current bundled tunnel references and setup prerequisites. This connection can be direct or an already connected console/extension tunnel providing the required native operations. After `ZCL_SAP_DEV_TUNNEL` is active, choose **SICF** in its **Actions** column and **Create & Activate**.

The default path is `/sap/bc/zsapdevtunnel`; an existing **Agent Tunnel Path** setting supplies the dialog's default. Review the package and transport. Successful setup verifies the endpoint and saves its path to the connection. See [[SICF endpoint setup|Upgrade#create-sicf-endpoints]] for prerequisites and landscape rules.

#### Remote-only bootstrap

When SAP is reachable only from the remote session, start with a browser connector that needs no ABAP tunnel service:

1. Establish the [console connector](#a-ad-hoc-browser-connector) or [extension connector](#c-extension-browser-connector) in the authenticated remote SAP browser.
2. Through that connection, use **System → ABAP Reference Files** to deploy and activate the current tunnel references and setup prerequisites.
3. Choose **SICF → Create & Activate** beside the active tunnel class. Review its package/transport; the dashboard creates and verifies the service, then saves the connection's **Agent Tunnel Path**.
4. Finish any work and cleanup through the initial connector before resetting the connection and pairing the ABAP-hosted service below.

The dashboard performs service setup after the first connection is available; **Copy ABAP** itself only copies source.

##### Manual installation when browser connectors are unavailable

If browser policy or endpoint availability prevents that first connection, use your approved SAP development process inside the remote session:

1. In the local system editor, choose **Tunnel** and **Copy ABAP** to obtain the current bundled `ZCL_SAP_DEV_TUNNEL` source.
2. In SAP development tools inside the remote session, create or update that class, review its package/transport and activate it. Use `$TMP` only for an appropriate local installation; follow your transport process for landscape delivery.
3. In transaction `SICF`, create `zsapdevtunnel` beneath `default_host → sap → bc`, or use your agreed service path beneath an existing parent.
4. Assign `ZCL_SAP_DEV_TUNNEL` in **Handler List**, save and activate the service. Have SAP Basis resolve inactive parents or missing authorization.

#### 2. Open and pair

1. In the remote browser, open the service's HTTPS URL, for example `https://<sap-host>:<port>/sap/bc/zsapdevtunnel`, or use **Test Service** in `SICF`.
2. Complete SAP login, paste the pairing token and select **Connect Tunnel**.
3. Check the local dashboard's backend status and run its connection test. Keep the service page open through work and cleanup.

![ABAP-hosted tunnel page and file-transfer controls](./images/tunnel_ui.png)

### C. Extension browser connector

1. In the local system editor under **Tunnel**, click **Browser Extension** between **Copy ABAP** and **Guide**. Transfer the ZIP into the remote desktop and extract it.
2. Open `chrome://extensions` or `edge://extensions` in the remote browser, enable **Developer mode**, choose **Load unpacked**, and select the folder containing `manifest.json`. Ask IT if browser policy prevents loading it.
3. Activate the tab logged into the intended SAP origin and click the extension's toolbar action. In the extension tab, paste the pairing token and choose **Connect Tunnel**.
4. Grant the requested cookie access for that SAP host. Fill **Shared SSO cookie domain, if used** only when your login uses cookies shared across subdomains, then grant access to that domain. Identify the domain from cookie attributes without copying authentication values.
5. Verify the target and local dashboard's connection test. Requests stay on the selected SAP origin and client. Keep the extension tab open through execution and cleanup.

If you cannot transfer the ZIP directly, an already connected console tunnel offers **Download tunnel extension ZIP** and **Copy extension ZIP as Base64**. These retrieve the same bundled ZIP over the encrypted tunnel. Copy the displayed Base64 manually if clipboard access fails, then decode it to `sap-dev-tunnel.zip` before extraction. A failed or timed-out download is reported on the page; inspect its diagnostics before starting a fresh transfer.

## 4. Know which work is available

| Task | What to check |
| --- | --- |
| Source/table reads, logs, validation and supported writes | The target system needs the native endpoint and your login needs its SAP authorizations. Bridge feature access and target guards still apply. |
| Stateful writes and debugging | Console support depends on the SAP context it can retain. Use the support check before debugging; the extension supports contexts held in HttpOnly cookies. Ask the agent to confirm readiness before reproduction. |
| Custom RPC methods and scratchpad execution/debugging | Use an ABAP-hosted or direct connection providing the installed RPC endpoint. Console and extension connections do not provide that endpoint. |
| SAP GUI automation | Connect the separate Java GUI host on the remote computer; the browser tunnel alone does not control GUI windows. |

See [[Debugging]] for live collaboration and manual debugger-script exchange. Ask the agent to explain a capability failure and its supported alternative. A connection to a relay establishes transport, while a successful SAP request establishes access to the backend.

## 5. Transfer files between computers

**Local computer to remote desktop:** in the local dashboard, use the connection card's cloud-upload button, with tooltip **Send file to tunnel**, and choose the local file. The connected remote browser receives it as a download. Confirm that it was saved on the intended remote computer.

**Remote desktop to local workspace:** in the remote connector's **Transfer File to Local IDE** area, choose the file and click **Send File**. Ask the agent to verify that the complete file arrived in the local workspace's `transferred_files` directory. The connector's sent/waiting progress alone does not confirm that the local file was saved.

Review what you are transferring and verify completion at the destination before using the file. Transfer status is separate from any later SAP execution.

## 6. Automate remote SAP GUI for Java

The browser connector supplies backend access; a separate **SAP GUI Host** on the remote computer supplies GUI automation. Pair both to the intended connection for assisted debugging.

Follow [[Remote Java GUI setup|Running-SAP-GUI-for-Java-in-VDI]] to get the matching JAR using **Download SAP GUI Agent** or **BASE64 → Agent**, start it with **Command to start agent**, and configure that computer's installation and Java paths. That guide also covers the private host address, pairing, updates and remote diagnostics.

For ongoing work, use [[GUI selection|SAP-GUI-Automation#choose-the-gui-instance]], [[window visibility|SAP-GUI-Automation#show-or-hide-windows]] and [[disconnect/stop controls|SAP-GUI-Automation#disconnect-detach-or-stop]].

## Finish, update or recover

Finish pending requests and ask the agent to confirm native debugger/lock cleanup before closing a connector, switching modes, updating the extension or restarting Bridge. A timeout does not establish whether the original action ran; inspect its outcome before repeating it.

After a product update, reinstall the supplied extension or recopy and run the current console script. Reloading an older injected console connector does not obtain new software. For ABAP-hosted mode, review the bundled references through [[Upgrade]], preserve custom extension edits and reload the service after deployment.

If extension work was interrupted, end the SAP test transaction, then use **Recover previous tunnel HTTP contexts** before pairing again. This closes the contexts retained by the extension and reports remaining failures. Ask the agent to recover and verify its debugger records separately. A stuck old route may require reconnecting Bridge before that recovery. Preserve technical failures and keep the original connector available when possible; browser restart, extension update/reload or disabling it clears its retained session storage.

## Troubleshooting

### 1. Relay & Topic Configuration

If relays are disconnected or blocked, check the remote network and the configured relay addresses. Use an approved reachable relay, then copy and pair with a fresh token after changing settings. A connection-level relay definition replaces the entire workspace default.

Relay traffic is encrypted between the endpoints. Choose relays under your organization's policy; encryption does not remove the relay operator's visibility of connection metadata or guarantee how an independently operated relay stores traffic.

### 2. Resolving HTTPS Host & Port on SAP (SMICM & SICF)

If **Test Service** opens an unreachable hostname or HTTP port, ask SAP Basis for the browser-reachable HTTPS address. With appropriate SAP access, transaction `SMICM → Goto → Services` shows the HTTPS listener and port. Use the approved hostname and active port in the service URL. A configured listener still needs browser reachability and a trusted certificate.

If the page connects to relays but native SAP requests fail, retain the numeric error and protocol for Basis. Ask it to check the local ICM listener, authenticated user/client and, for HTTPS forwarding, SAP's outbound TLS trust. See [[Dashboard Diagnostics]] for sharing a reviewed diagnostic copy.

### 3. Resolving "400 Session not found" Errors (SSO & Cookie Collisions)

Stale or overlapping SAP cookies can cause this error, especially with shared domains or multiple clients. Preserve any active work and cleanup before changing login state. Retry in a dedicated browser profile or another browser with the intended SAP login, and confirm the system/client again.

Separate tabs or windows in the same profile do not provide independent cookie stores. Additional Chrome Incognito windows share the same Incognito session; use distinct profiles for parallel isolation. Incognito can also change SSO behavior. See [Chrome's Incognito session guidance](https://support.google.com/chrome/answer/95464).

### 4. Browser Compatibility and Secure Contexts (Web Crypto & IE Mode)

#### A. Internet Explorer (IE) Compatibility Mode

Use a modern supported browser. If Edge opens the SAP site in IE compatibility mode and the connector cannot start, ask IT to open the approved tunnel page outside that mode. The extension workflow requires Chrome or Edge with extension loading permitted.

#### B. Insecure HTTP Contexts

Web Crypto requires a secure browser context. Prefer the approved HTTPS service and its valid trust chain.

For a reachable internal HTTP service explicitly permitted by your organization, the browser-origin exception is an option where policy allows it:

1. In the remote browser, open `edge://flags/#unsafely-treat-insecure-origin-as-secure` or `chrome://flags/#unsafely-treat-insecure-origin-as-secure`.
2. Under **Insecure origins treated as secure**, enter only the exact HTTP origin, including its port, for example `http://sapdev.example.com:8000`, and enable it. The service path and client query belong in the URL you later open.
3. Finish any current browser work, relaunch it as requested and reopen the intended SAP page. Pair and run the connection test.

This exception enables browser features without encrypting the browser-to-SAP HTTP connection. Relay messages remain encrypted. See [Chromium's secure-origin guidance](https://new.chromium.org/Home/chromium-security/deprecating-powerful-features-on-insecure-origins/).

Where approved SSH access is available, an alternative is a localhost forward from the computer running the browser:

```bash
ssh -L 127.0.0.1:8000:<sap-host>:<sap-http-port> <user>@<jump-host>
```

Then open `http://127.0.0.1:8000/sap/bc/zsapdevtunnel?sap-client=<client>` in that browser. Have IT verify routing and login behavior when replacing the SAP hostname with loopback. This is an optional network setup, not a required tunnel step.

### 5. Preventing Background Tab Sleeping and Inactivity Disconnections

Keep the remote computer awake and the connector tab open. Browser memory-saving policies, remote-session suspension and network timeouts can interrupt the connection; timing varies by environment.

In Chrome, open `chrome://settings/performance` and add the SAP site to **Always keep these sites active** where policy permits. In Edge, search settings for sleeping-tab exclusions and add the site. Keeping the connector visible in its own window can help, but does not guarantee uninterrupted operation. See [Chrome's performance settings](https://support.google.com/chrome/answer/12929150).

After an interruption, bring the tab forward and inspect both relay and backend status. Confirm native cleanup and the original application's outcome before reconnecting or retrying work.

### 6. Windows Kerberos SSO Login Prompts (HTTP 401)

An unexpected SAP login prompt means authentication has not completed. For Windows Kerberos/SPNEGO SSO, an optional diagnostic is to request the HTTP service ticket from the same Windows user session and computer as the browser:

```powershell
& "$env:WINDIR\System32\klist.exe" get HTTP/sapqa.example.com
```

Replace the example with the SAP hostname from the HTTPS URL. The normal SPN starts with `HTTP/` even for HTTPS; aliases and browser policy can change the actual target. The explicit executable selects Windows `klist`, rather than Java's different command. See [Microsoft's klist reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) and [Chromium's SPN explanation](https://new.chromium.org/developers/design-documents/http-authentication/).

A successful ticket request does not prove that the browser sends it or that SAP accepts and maps it to the intended user/client. Retry the same URL; treat a successful login as a possible workaround, not proof of a root-cause fix. This is separate from Web Crypto and the HTTP-origin exception.

For a recurring failure, ask Basis to start a short trace **before** reproducing or repeating `klist get`, using `SPNEGO → Goto → SPNego Tracing`, then stop it after collection. See [SAP's SPNEGO troubleshooting guide](https://help.sap.com/docs/SAP_Secure_Login_Client/8ac26ac20064447ba9e65b18e1bb747e/e58654de7f104ce9b3902a2648881c0e.html). Preserve the original diagnostics and share a separately reviewed copy.

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_bridge_status`** | Reports connection health and current access settings. |
| **`sap_ping`** | Checks that the selected SAP system is reachable through its configured connection. |
| **`sap_tunnel_request`** | Retrieves a retained tunnel request status or result after a timeout without repeating the original operation. |

Agent connection checks, context ownership and recovery procedures are supplied by the installed skill.
