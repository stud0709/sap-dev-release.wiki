# Connecting to Remote SAP Sessions (Nostr Relay Tunnel)

The **`sap-bridge` Tunnel** allows you to securely expose ABAP backend tools to your local AI Agent without relying on VPNs, SAP Routers, or direct ingress ports. This is highly beneficial for organizations that isolate SAP behind Citrix, Windows Virtual Desktop, or secure network silos.

The tunnel establishes an **End-to-End Encrypted (E2EE) WebSocket connection over Nostr Relays** directly from your local Go daemon engine into a running browser session executing *inside* the secure boundary.

This document describes how to deploy the tunnel and manage the connection successfully.

---

## 1. Deploy the Proxy in SAP (One-Time Setup)

Because the bridge relies on a browser to hook the native network layer inside Citrix/VDI, you must deploy the proxy class into the target SAP system:

1. Connect to the target SAP system via SAP Logon or ADT inside your secure remote session (e.g. Citrix).
2. Create or navigate to the exact ABAP proxy class provided with your agent: `ZCL_SAPDEV_TUNNEL` in your `$tmp` package.
3. Paste the provided class code (from `.agents/skills/sap-dev/references/zcl_sapdev_tunnel.clas.abap`) into the source code window and activate it.
4. Open SAP Transaction `SICF`.
5. Navigate to `default_host` -> `sap` -> `bc` and create a New Sub-Element named `zsapdev_tunnel`.
6. Open the newly created node, navigate to the **Handler List** tab, and enter `ZCL_SAPDEV_TUNNEL` as the handler.
7. Save the node, right-click it in the tree, and select **Activate Service**.

---

## 2. Copy the Tunnel Pairing Token

Once your system is defined in your `sap-bridge` Web UI Dashboard (`http://localhost:58454`):

1. Ensure the system is configured with `"auth_type": "Tunnel"`.
2. In the `sap-bridge` Web UI Dashboard card for your system, click **"Copy Tunnel Pairing Token"**.
3. This copies a lightweight Base64 pairing string containing the assigned workspace Nostr topic and relay servers.

---

## 3. Connect via Remote Session (Citrix / VDI)

1. Within your remote VDI / Citrix environment, open the web browser (Chrome, Edge, or Firefox).
2. In SAP Transaction `SICF`, right-click your `zsapdev_tunnel` service and select **"Test Service"** (or open the service URL `https://<sap-host>:<port>/sap/bc/zsapdevtunnel`).
3. Paste the Base64 **Tunnel Pairing Token** into the token input box on the page.
4. Click **"Connect Tunnel"**.
5. The browser decodes the topic and relay servers, populates the fields, saves them to browser `localStorage`, and connects to the Nostr relays.
6. **Zero Copy-Back Required**: Unlike legacy WebRTC, you do **not** need to copy any answer SDP back! Both your local `sap-bridge` and the Citrix browser page subscribe to the same Nostr relay topic and establish communication automatically.

---

## 4. Automatic Session Persistence

- **Browser Storage**: The page saves your topic and relay settings in `localStorage`. If you refresh or re-open the browser tab in Citrix, it reconnects automatically.
- **Keep Tab Open**: Keep the proxy browser tab open in the background while working with the AI IDE.

---

## Troubleshooting

- **Ephemeral Security**: Requests use ephemeral Nostr messages (`kind: 20000`), processed purely in memory on Nostr relays without writing anything to disk.
- **Large Payloads**: Payloads are compressed with native browser `gzip` and sliced into 32 KB chunk events. If a relay drops a chunk, `sap-bridge`'s sliding 3s inactivity timer automatically issues a `nack` event to fetch the missing chunk from the browser's short 30s cache.
