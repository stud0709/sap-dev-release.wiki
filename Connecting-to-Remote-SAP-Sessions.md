# Connecting to Remote SAP Sessions (Zero-Trust WebRTC Tunnel)

The **`sap-bridge` WebRTC P2P Tunnel** allows you to securely expose ABAP backend tools to your local AI Agent without relying on VPNs, SAP Routers, or direct ingress ports. This is highly beneficial for organizations that isolate SAP behind Citrix, Windows Virtual Desktop, or secure network silos.

The tunnel establishes a physical **Zero-Trust, End-to-End Encrypted (E2EE) datachannel** directly from your local Go daemon engine into a running browser session executing *inside* the secure boundary.

This document describes how to deploy the tunnel and manage the connection successfully.

⚠️ **Remember**: With great power comes great responsibility.

---

## 1. Deploy the Proxy in SAP (One-Time Setup)
Because the bridge relies on a browser to hook the native network layer, you must deploy the proxy script into the target SAP system.

1. Connect to the target SAP system via SAP Logon or ADT inside your secure remote session (e.g. Citrix).
2. Create or navigate to the exact ABAP proxy class provided with your agent: `zcl_webrtc_tunnel` in your `$tmp` package.
3. Paste the provided class code (from `.agents/skills/sap-dev/references/zcl_webrtc_tunnel.clas.abap`) into the source code window and activate it.
4. Open SAP Transaction `SICF`.
5. Navigate to `default_host` -> `sap` -> `bc` and create a New Sub-Element named `zwebrtc_tunnel`.
6. Open the newly created node, navigate to the **Handler List** tab, and enter `ZCL_WEBRTC_TUNNEL` as the handler.
7. Save the node, right-click it in the tree, and select **Activate Service**.

---

## 2. Generate a Local Offer
Once you have defined your un-routed system in the local `.sap_credentials.json` map:
1. Ensure the system is configured with `"auth_type": "WebRTC Tunnel"`.
2. Run the AI or manually trigger the `sap-bridge` daemon locally. It will bind an ephemeral HTTP configuration port on your `localhost`.
3. Ask your AI Agent to provide the current tunnel setup URL (the agent will use its internal `sap_bridge_status` tool to retrieve the dynamic link, e.g., `http://127.0.0.1:51217`).
4. Navigate to this local URL in your web browser. Copy the large Base64 text blob displayed in the **Offer** box.

---

## 3. Authorize via Remote Session (Citrix / WebGui)
1. Within your remote Citrix / VDI environment, open the web browser (Chrome/Edge is recommended).
2. To easily launch the tunnel, right-click newly activated `zwebrtc_tunnel` service in `SICF` and select **"Test Service"**. This will open the default browser mapped to the correct endpoint URL.
   - *Note: Ensure you log into the SAP Web interface successfully first via SSO/Basic Auth!*
   - **In case of connection issues (HTTP 400/403)**: Try using `https://` instead of `http://` for the WebRTC URL.
   - *How to find the HTTPS port*: Execute transaction `SMICM` in the SAP GUI, navigate to **Goto > Services** (or press Shift+F1) to view the active ICM bindings, locate the active `HTTPS` port number, and manually update the browser URL to use that port.
   - **Important (SSO & Domain Binding)**: When using SSO (`MYSAPSSO2`) over either HTTP or HTTPS, do **NOT** use `127.0.0.1` or `localhost` in the browser's address bar (e.g. `http://127.0.0.1:8000/...`). The browser will reject the SSO cookie with `Cookie “MYSAPSSO2” has been rejected for invalid domain`. You must address the server using its actual hostname (e.g. `http://vhcalnplci:8000/...` or `https://vhcalnplci:44300/...`) so the browser accepts the cookie and routes SSO correctly.
3. The page will physically load with a header evaluating your target System ID and Client.
4. Paste the Base64 Offer you copied from step 2 into the `#offerInput` text area.
5. Click **"Generate Answer"**. 

*The browser may freeze for ~2-5 seconds. It is rigorously processing the SDP handshake and gathering local ICE network routing candidates.* 
*If you see a popup `alert("SECURITY BLOCK...")`, it means your Go backend and physical SAP environment identities do not match!* 

## 4. Bind the Tunnel Back to Go
1. Once the sequence resolves, a newly generated Base64 string will instantly populate inside the bottom `#answerOutput` box. Click the **"Copy Answer"** button to safely place the JSON payload into your clipboard.
2. Switch back to your local machine interface (`http://127.0.0.1:51217`).
3. Paste the copied Answer into the bottom text area and instantly click **Submit/Connect**.
4. The Go interface should light up **Green**: `Tunnel successfully authorized!`

---

## 5. You're Connected!
You can now safely close the local Go setup page.

**CRITICAL RULE**: Do **NOT** close, refresh, or navigate away from the proxy browser tab running actively inside your remote Citrix session!
The WebRTC tunnel is extremely ephemeral. It survives exclusively inside the execution memory of that active browser tab. If you accidentally hit F5, the P2P Datachannel shatters, and you must restart the entire generation cycle again from Step 2!

## Troubleshooting

- **`HTTP 400 / 403` Session & CSRF Errors**: Chromium-based browsers (Chrome/Edge) silently strip stateful SSO cookies (such as `MYSAPSSO2`) when executing network calls over insecure plain HTTP. If your connection throws a `400 Session Timed Out` or `403 CSRF` validation failure, change your WebRTC browser URL to use `https://` instead of `http://`. Also, ensure you use the actual SAP server hostname (e.g. `http://vhcalnplci:8000/...` or `https://vhcalnplci:44300/...`) instead of the loopback IP (`127.0.0.1` or `localhost`). Accessing via IP (over either HTTP or HTTPS) will cause the browser to reject the `MYSAPSSO2` cookie with `Cookie “MYSAPSSO2” has been rejected for invalid domain`, leading to continuous `403 Forbidden` errors.
- **`[SEC-FATAL] TUNNEL BOUNDARY VIOLATION` Error**: `sap-bridge` forces absolute Zero-Trust tracking post-connection. If the active Citrix proxy resolves `TD1-200`, but your `.sap_credentials.json` dynamically expects `DTL-100`, the connection pipe will cleanly sever itself to prevent unintended data operations crossing systems. Verify your `?sap-client=XXX` suffix physically aligns with your credentials schema!
- **`Generating...` Hangs Permanently (Firewall/STUN Block)**: The WebRTC tunnel explicitly requires outbound UDP hole-punching. Both your local IDE and the secure remote browser execute ICE candidate resolution via the public Google STUN server (`stun.l.google.com` on UDP port `19302`). If your corporate firewall strictly blocks outbound UDP traffic or blacklists the `19302` STUN port, the Answer SDP generation will lock up and fail to gather candidates. To fix this, your network engineers must permit outbound UDP egress to `stun.l.google.com:19302` across the secure proxy boundary.
