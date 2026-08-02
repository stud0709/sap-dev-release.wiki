# Connecting to Remote SAP Sessions (Nostr Relay Tunnel)

The **`sap-bridge` Tunnel** allows you to securely expose ABAP backend tools to your local AI Agent without relying on VPNs, SAP Routers, or direct ingress ports. This is highly beneficial for organizations that isolate SAP behind Citrix, Windows Virtual Desktop, or secure network silos.

The tunnel establishes an **End-to-End Encrypted (E2EE) WebSocket connection over Nostr Relays** directly from your local Go daemon engine into a running browser session executing *inside* the secure boundary.

This document describes how to deploy the tunnel and manage the connection successfully.

---

## 1. Deploy the Proxy in SAP (One-Time Setup)

Because the bridge relies on a browser to hook the native network layer inside Citrix/VDI, you must deploy the proxy class into the target SAP system:

1. Connect to the target SAP system via SAP Logon or ADT inside your secure remote session (e.g. Citrix).
2. Create or navigate to the exact ABAP proxy class provided with your agent: `ZCL_SAP_DEV_TUNNEL` in your `$tmp` package.
3. Paste the provided class code (from `.agents/skills/sap-dev/references/zcl_sap_dev_tunnel.clas.abap`) into the source code window and activate it.
4. Open SAP Transaction `SICF`.
5. Navigate to `default_host` -> `sap` -> `bc` and create a New Sub-Element named `zsapdevtunnel`.
6. Open the newly created node, navigate to the **Handler List** tab, and enter `ZCL_SAP_DEV_TUNNEL` as the handler.
7. Save the node, right-click it in the tree, and select **Activate Service**.

---

## 2. Copy the Tunnel Pairing Token

In your `sap-bridge` Web UI Dashboard:

![Tunnel Connection](./images/tunnel_connection.png)

1. Ensure the system is configured with `"auth_type": "Tunnel"`.
2. In the `sap-bridge` Web UI Dashboard card for your system, click **"Copy Tunnel Pairing Token"**.
3. This copies a lightweight Base64 pairing string containing the assigned workspace Nostr topic and relay servers.

---

## 3. Connect via Remote Session (Citrix / VDI)

![Tunnel UI](./images/tunnel_ui.png)

1. Within your remote VDI / Citrix environment, open the web browser (Chrome, Edge, or Firefox).
2. In SAP Transaction `SICF`, right-click your `zsapdevtunnel` service and select **"Test Service"** (or open the service URL `https://<sap-host>:<port>/sap/bc/zsapdevtunnel`).
3. Paste the Base64 **Tunnel Pairing Token** into the token input box on the page.
4. Click **"Connect Tunnel"**.
5. The browser decodes the topic and relay servers, populates the fields, and connects to the Nostr relays.

---

## 4. Bidirectional File Transfer

You can securely transfer files between your local IDE workspace and the remote SAP session over the established Nostr Tunnel:

### A. Transfer a file from Local IDE to Remote Machine:
1. Open the local `sap-bridge` Web UI Dashboard.
2. On the connection tile for your system, click the **Send File** button (cloud upload icon).
3. Select the local file you wish to send. The icon will show transmission progress.
4. The remote `ZCL_SAP_DEV_TUNNEL` browser page will receive the chunks and trigger an automatic browser download prompt to save the file on your remote machine.

### B. Transfer a file from Remote Machine to Local Workspace:
1. Open the `ZCL_SAP_DEV_TUNNEL` browser page in your remote session.
2. In the **"Transfer File to Local IDE"** container, select a file and click **"Send File"**.
3. The browser will stream the file in chunked events. Once the local daemon reassembles and decodes the file, it will write it into your local workspace folder under `./transferred_files/`.
4. The remote UI status will update to green **"Upload complete!"** upon receiving acknowledgment from the local daemon.

---

## Troubleshooting

### 1. Relay & Topic Configuration
- **System Settings Configuration**: Nostr Relay URLs and Workspace Topics are configured per SAP system in the `sap-bridge` Web UI Dashboard. Edit your SAP system card settings to adjust the list of active Nostr relay servers.
- **Firewall & Proxy Restrictions in VDI/Citrix**: If your corporate Citrix / VDI environment blocks connection to public WebSocket relays (such as `wss://relay.damus.io` or `wss://nos.lol`), specify internal corporate Nostr relays or accessible WebSocket endpoints in your system settings.
- **Token Pairing Mismatch**: The **Tunnel Pairing Token** encodes your configured relays and topic. If you change relay endpoints in the Web UI Dashboard, click **"Copy Tunnel Pairing Token"** again and paste the updated token into the browser session inside VDI/Citrix.
- **Ephemeral Security**: Tunnel messages use ephemeral Nostr events (`kind: 20000`), processed strictly in memory by WebSocket relays without persistent disk storage.
- **Large Payloads & Chunking**: Payloads are compressed with browser `gzip` and sliced into 32 KB chunk events. If a relay drops a chunk, `sap-bridge`'s 3-second inactivity monitor automatically issues a `nack` event to fetch missing chunks from the short 30-second in-memory cache.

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
   Create a separate browser profile in Chrome or Edge (e.g., *"SAP DTL"* and *"SAP QTL"*). Open each tunnel client in a separate profile window. Each profile has a completely isolated cookie store and allows SSO to work independently.
3. **Use Container Tabs (Firefox Only)**:
   Install the **Multi-Account Containers** extension in Firefox. Open each tunnel connection in a separate container tab.
4. **Use Incognito Mode** in separate browser windows. 
   This won't work if your SAP system is configured with single-sign-on and you don't have separate SAP login credentials.

