# Running SAP GUI for Java in VDI / Remote Desktops

Use SAP Bridge to work with SAP GUI for Java inside Citrix, Azure Virtual Desktop (AVD) or another remote desktop. Your coding agent can inspect screens, read supported tables and perform approved GUI actions while you log into SAP and review the work from that desktop.

The **SAP GUI Host** runs on the remote computer alongside SAP GUI for Java. It pairs with the SAP connection in your local Bridge dashboard through an encrypted Nostr tunnel. A browser connector provides separate access to SAP backend requests; connecting it alone does not make GUI windows available for automation. For assisted debugging, pair both to the intended connection. See [[remote-session connections|Connecting-to-Remote-SAP-Sessions]] and [[Debugging]].

## 1. Prepare the remote desktop

- Install a full **JDK 17+** and **SAP GUI for Java 8.10rev13 or newer** on the remote computer. Follow the scripting preferences in [[Java GUI setup|Setup#6-setting-up-sap-gui-for-java-automation-optional]]. SAP GUI for Windows can support human-led debugging, but this automation setup uses SAP GUI for Java.
- Have a permitted way to save and run the supplied JAR on that computer. Ask the desktop administrator when application controls restrict Java, process attachment or file transfer.
- Check that both your local Bridge and the remote computer can reach the configured Nostr relays over secure WebSockets. Proxy, firewall, TLS and remote-desktop policies still apply. See [[relay settings|Connecting-to-Remote-SAP-Sessions#relay-settings]] for configuration and the recommendation to use a relay you operate for privacy and stability.
- In the local dashboard, select the intended connection, system and client. Your account needs GUI automation access; individual actions remain subject to the relevant guards and native SAP authorizations. See [[Permissions]].

Local **Workspace settings** configure the GUI host on the local Bridge computer. Configure the remote installation and Java paths in the remote **SAP GUI Host** page instead.

## 2. Get the current GUI agent

In the remote browser, connect an ad-hoc, extension or ABAP-hosted connector as described in [[Connecting to remote SAP sessions|Connecting-to-Remote-SAP-Sessions]]. Below its activity log:

| Control                    | What you do                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Download SAP GUI Agent** | Save the supplied `sap-agent-bridge.jar` to a folder on the remote computer.                                                                                                          |
| **BASE64 → Agent**         | If your organization's approved transfer method uses text, copy the supplied PowerShell command and run it in the intended destination folder on Windows to reconstruct the same JAR. |
| **Command to start agent** | Copy a startup command containing the connection's pairing token. Run it from the folder containing the JAR with the intended JDK 17+ executable.                                     |

Use the JAR supplied by the Bridge version you are connecting to. Keep pairing tokens and commands containing them private. Download or reconstruction completion is separate from starting and pairing the host; verify that the file exists before continuing.

## 3. Starting the Agent



Open PowerShell or a terminal **inside the remote desktop**, in the folder containing the JAR. Use the copied startup command to pair immediately, or start without a token and pair through the host page:

```shell
java -jar sap-agent-bridge.jar
```

Here `java` must resolve to a full JDK 17+ on the remote computer. If it selects another installation, use the full Java executable path. For example, in PowerShell:

```powershell
$guiJava = Read-Host 'Full path to the JDK 17+ bin\java.exe'
& $guiJava -jar .\sap-agent-bridge.jar
```

The host opens a browser page on the remote computer and prints its complete address in the terminal. If the browser does not open, copy that address into the remote browser. Keep the entire address, including its private `#token=…` fragment. A bare loopback address or an old bookmark does not supply host access. This host-access credential is separate from the connection pairing token.

Next, configure the remote installation and pair the intended connection. Your coding agent can then start its managed SAP Logon instance on demand. Selecting an existing user-opened GUI is an optional alternative.

![](C:\Users\YuriyDzhenyeyev\git\sap-dev-release.wiki\images\remote_gui_agent.png)

## 4. Select the installation and GUI

1. In **SAP GUI Host → GUI installation**, use **Browse…** beside **Installation directory or GuiStartS.jar** to select the remote installation folder or its `GuiStartS.jar`. Choose either of these inputs rather than an executable or startup wrapper. If a chooser is unavailable, enter the absolute path manually.
2. Expand **Java runtime** if you need a different JDK. **Java executable from a JDK 17+ (optional)** accepts that computer's full executable path. Leaving it blank uses the Java runtime shown as detected from the host.
3. Click **Save installation**. These launch settings apply to new GUI instances; running instances keep their settings until restarted.
4. Under **Paired connections**, confirm the intended system/client. If it was not paired by the startup command, paste its token into **Connection pairing token** and click **Pair connection**. Additional tokens can pair other connections; check each target separately.
5. Ask your coding agent to prepare SAP GUI for that paired connection; it starts a managed instance when needed. Confirm the system/client in the logon window, sign into SAP yourself when requested and wait for the agent's readiness check. Use the optional [[GUI selection controls|SAP-GUI-Automation#optional-choose-or-launch-a-gui-yourself]] when you want to launch manually or attach an existing frontend.

## 5. Work together and inspect results

Follow [[Work with your agent|SAP-GUI-Automation#work-with-your-agent]] for permission review, input coordination and result verification. The same guide covers [[window visibility|SAP-GUI-Automation#show-or-hide-windows]], [[reusable routines|SAP-GUI-Automation#review-and-reuse-routines]] and the [[available GUI tools|SAP-GUI-Automation#available-mcp-tools]]. For collaborative reproduction or automatic debug preparation, use [[Debugging]].

The remote host page shows paired connections, relay connectivity and GUI instances. Its **Activity log** refreshes while connected; use **Refresh log** or **Copy log** to inspect or retain diagnostics. **Send log** transfers a diagnostic copy through the selected paired connection. Ask the agent to confirm receipt before treating the transfer as complete. Review any sharing copy for private information before publishing it. See [[Diagnostics]] for evidence handling.

## 6. Finish or update the host

Use the shared [[disconnect, detach and stop guidance|SAP-GUI-Automation#disconnect-detach-or-stop]] for the effects of each control and unconfirmed cleanup. Finish open SAP work before using **Stop host** on this standalone remote host: it closes its paired connections and the GUI instances it started, while attached user GUI processes stay open.

If you cannot access the host page, the command-line stop option is:

```shell
java -jar sap-agent-bridge.jar --stop
```

Use the same Java executable and optional `--config` path as startup. Finish managed GUI work first, since stopping the host can close those instances. An unconfirmed stop or cleanup remains a recovery task; preserve the failure details rather than assuming completion.

After a product update, obtain the matching JAR from the updated Bridge, stop the old host and start the new one. Managed instances need SAP login again. If attachment reports an incompatible loaded agent, save work in that user-opened GUI and restart it before attaching with the current bundle. See [[Upgrade]].

## 7. Troubleshooting

| Symptom                                                                            | What you can do                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Java reports an unsupported class version, or attachment cannot find the JDK tools | Select a full JDK 17+ for the startup command. A different Java on `PATH` or a minimal JRE does not satisfy the prerequisite. Retain the exact error if it persists.                                                                                   |
| **Host access required** or access was rejected                                    | Reopen the complete address printed by the running host on the remote computer, including its private fragment. Confirm that you opened the intended host.                                                                                             |
| The installation path is invalid                                                   | Correct it in the remote host page and **Save installation**. A successful path choice is separate from saving the settings or launching a GUI.                                                                                                        |
| The relay is connected but SAP login/readiness is pending                          | Log into the intended system/client, then ask the agent to check that session again. Relay health and SAP readiness are separate checks.                                                                                                               |
| The browser tunnel works, but the GUI host has no relay connection                 | Inspect the host's activity log for DNS, TLS, timeout or handshake failures. Its Java network settings are separate from the browser's. Check the Windows guidance below and involve your network administrator for policy or authentication failures. |
| Work stops after the remote desktop is suspended or disconnected                   | Restore the desktop and check host, relay and SAP-session status with the agent. Remote-desktop policies may suspend or terminate processes; reconcile any outstanding action before retrying it.                                                      |

### Use the Windows system proxy

The current standalone host enables Windows system-proxy discovery unless you explicitly override `java.net.useSystemProxies`. Starting SAP GUI with a proxy option is not a replacement for configuring the separate host's relay access. Browser connectivity alone does not verify Java proxy, authentication or certificate access.

If your administrator asks you to set the Java option explicitly, finish managed GUI work and stop the host first. From its JAR folder in PowerShell:

```powershell
$guiJava = Read-Host 'Full path to the JDK 17+ bin\java.exe'
& $guiJava '-Djava.net.useSystemProxies=true' -jar .\sap-agent-bridge.jar
```

Reopen the complete host address, confirm its installation and pair the intended connection. Java checks this property when the JVM starts; it does not resolve every proxy-authentication or WebSocket restriction. See [Java networking properties](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/doc-files/net-properties.html). Keep technical failures available for your administrator or agent, and follow your organization's approved network configuration.
