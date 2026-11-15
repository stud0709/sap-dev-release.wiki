# SAP GUI automation

SAP Bridge lets your coding agent inspect and operate **SAP GUI for Java** with your permission. You can watch it work, provide input at agreed points, and reuse routines for repetitive tasks.

## What you can do

| Capability | Examples |
| --- | --- |
| Inspect a screen | Understand fields, menus, toolbars and trees; read table rows; request a screenshot. |
| Navigate a transaction | Enter values, select tabs and tree nodes, press buttons, and follow a bounded workflow. |
| Maintain customizing | Work with authorized SM30 tables and SM34 view clusters, including agreed row changes and translations, with the applicable guards and transport checks. |
| Reuse a routine | Ask for a parameterized sequence or JavaScript program, with checks and useful stopping points. |
| Debug collaboratively | Reproduce a transaction yourself while the agent inspects ABAP, or have it prepare a Java GUI session and start a report. See [[Debugging]]. |

For example:

> Read the selected transaction's table and explain what you find. Show me the proposed changes before saving anything.

## Set up and select your GUI

Follow [[Java and GUI setup|Setup#6-setting-up-sap-gui-for-java-automation-optional]] to enable scripting and select the GUI installation and JDK 17+ executable. You can choose the Java path explicitly when automatic discovery selects the wrong installation.

For a GUI in Citrix or another remote desktop, follow [[Remote Java GUI setup|Running-SAP-GUI-for-Java-in-VDI]]. Its Java and GUI paths are configured on that computer.

### Choose the GUI instance

Normally, ask your coding agent to prepare SAP GUI for the intended connection and task. Bridge starts a managed SAP Logon instance on demand when one is needed; you can begin with no GUI instances running.

> Prepare SAP GUI for my chosen system and client. Ask me to sign in when the logon window is ready, then confirm the session before continuing.

Check the target shown in the logon pad and sign into SAP yourself when requested. The agent then verifies the session and continues the agreed work. For a remote desktop, first configure and pair its GUI host using [[remote host setup|Running-SAP-GUI-for-Java-in-VDI]]; the coding agent can then request its managed GUI in the same way.

![Local SAP GUI Host controls; managed GUI instances can start on demand](./images/gui_bridge_manager.png)

#### Optional: choose or launch a GUI yourself

Use the host controls when you want to launch manually, select an existing user-opened frontend or share an already attached one. On the local Bridge computer, open **Connections → SAP GUI automation**. On a remote computer, use the intended **Paired connections** entry in **SAP GUI Host** after completing [[remote host setup|Running-SAP-GUI-for-Java-in-VDI]]. These controls require GUI automation permission for your signed-in account.

| Choice | What happens |
| --- | --- |
| **Launch GUI** | Starts a Bridge-managed instance for the connection. Check the intended system/client in its logon-pad title and sign into SAP yourself. |
| **Attach existing GUI** | Discovers eligible user-opened frontends. One candidate attaches directly; with several, temporary PID labels help you select the matching window. The labels clear after selection, cancellation or expiry. |
| **Use connected GUI** | Explicitly shares an already attached GUI engine with another connection. Those connections share the physical engine and its automation access. |

The standalone remote host also provides installation and pairing controls. Configure these on the GUI computer as described in [[remote host configuration|Running-SAP-GUI-for-Java-in-VDI#4-select-the-installation-and-gui]].

![Standalone remote SAP GUI Host with installation, pairing and diagnostic controls](./images/remote_gui_agent.png)

For an existing GUI, confirm that SAP GUI for Java is running in the same desktop/user context as the host. Managed, already attached and unverifiable processes are excluded from discovery. If an existing frontend has an incompatible loaded agent, finish its work and restart it with the matching current runtime bundle before retrying. Reopen **Attach existing GUI** if a selection expires.

Confirm the actual SAP system, client and user with the agent before work starts. A paired relay connection does not confirm SAP login or session readiness. **Login verification pending** remains until the agent completes its readiness check.

## Work with your agent

1. Agree on the system, client, transaction, records and intended result. Ask the agent to prepare the GUI, or identify an existing session you have explicitly selected. Complete SAP login yourself when requested and wait for readiness confirmation before reproducing a problem.
2. Review the dashboard's permission requests. Transaction automation uses **SAP GUI Guard**; customizing changes also require the applicable **Customizing Guard** and transport checks. Native SAP authorization still applies.
3. Coordinate keyboard and mouse input. The agent's reservation coordinates automation callers; it does not prevent you from typing into the same GUI. If another caller owns the engine, your agent waits or withdraws its request.
4. Review the application's result before treating the task as complete. A successful button press or script run does not establish that a business change was saved.

When the agent finishes, releasing its automation access leaves your SAP sessions and open work in place.

If an operation times out, keep the window and ask the agent to inspect its current state before repeating it. A dispatched action may already have taken effect. An unavailable screenshot can also be separate from the operation's result.

## Show or hide windows

Fresh managed instances open visibly for login. On the connection card, the eye control beside **SAP GUI Bridge** shows or hides that connection's sessions and popups. Other connections retain their visibility. Newly opened windows inherit the chosen state.

Hidden windows keep their SAP login and remain available for automation and off-screen inspection. Showing them restores ordinary desktop focus behavior. Hiding a window does not pause execution or revoke permission.

## Review and reuse routines

Reusable step sequences are ordinary `.sequence.json` workspace files. You can ask the agent to explain, edit or parameterize one before execution. They retain the ordinary GUI permissions; creating a file grants no access.

JavaScript routines are `.js` files. When a script requires review, open **Execution Guard**, find the **SAP GUI** entry and use **source** to read the complete program and its comparison with the approved version. Its **approval** action offers:

- **Run once** for the reviewed source.
- **Allow until changed** to keep approval while that source stays identical.
- **Always allow** for that script path on that system, including later edits.

Choose the scope appropriate to the script's effects. Ask for bounded execution, clear checkpoints and confirmation of the final application result. See [[Permissions]] for the broader guard controls.

## Debugging options

- [[Collaborative debugging in your SAP GUI|Debugging#collaborative-debugging-in-your-sap-gui]]: you reproduce in a freshly prepared window. Java automation is optional; SAP GUI for Windows can be used.
- [[Assisted Java debugging|Debugging#assisted-debugging-with-sap-gui-for-java]]: the agent prepares the selected session and can start the agreed report.
- [[Manual debugger-script collaboration|Debugging#manual-collaboration-without-a-live-connection]]: run a reviewed script in a suitable native debugger and return its output when no live agent connection is available.

## Disconnect, detach or stop

Finish open SAP work and ask the agent to release its automation access and confirm cleanup before stopping or updating a host.

| Action | Effect and follow-up |
| --- | --- |
| Host **Disconnect** | Closes the selected tunnel's command channel, requests script cancellation and restores its known windows while preserving SAP GUI. Inspect any reported incomplete cleanup before reconnecting. |
| **Retry Cleanup** | Appears when disconnect could not confirm that scripts stopped or windows were restored. Preserve the GUI and visible work, resolve the reported cause, then retry cleanup. |
| **Detach GUI** on an attached user GUI | Restores hidden windows and leaves the user-opened process and SAP sessions open. |
| **Stop GUI** on a managed instance | Closes that instance. Finish its open work first. |
| Stop or restart the host/Bridge | Can close managed instances and require SAP login again. Attached user processes remain open when detached. |

Cancellation can take time when a script is already running inside SAP GUI. Treat a closed command channel, a stopped script and restored windows as separate outcomes; a lost reply does not confirm that the application action stopped.

On a local Bridge-managed host, **Stop host** is disabled because Bridge owns its lifecycle. Finish GUI work before restarting Bridge, including when applying a changed Java or GUI installation path. On a standalone remote host, **Stop host** asks for confirmation, closes its paired connections and managed GUI instances, and leaves attached user GUI processes open. For remote command-line stop and updating the JAR, see [[remote host maintenance|Running-SAP-GUI-for-Java-in-VDI#6-finish-or-update-the-host]].

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_gui_status`** | Lists connected sessions, current transactions and windows, including incomplete observations. |
| **`sap_gui_access`** | Starts a managed GUI when needed and coordinates exclusive automation access to its connection. |
| **`sap_gui_visibility`** | Shows or hides a connection's SAP GUI for Java windows and popups while preserving login. |
| **`sap_gui_inspect`** | Inspects screen controls, available choices, toolbars and menus. |
| **`sap_gui_action`** | Enters values, presses buttons and performs other interactive screen actions. |
| **`sap_gui_read_table`** | Reads ALV or visible table-control rows and reports capture or viewport limitations. |
| **`sap_gui_execute_sequence`** | Runs a prepared sequence of GUI steps with checks and checkpoints. |
| **`sap_gui_eval`** | Runs a GUI script under Execution Guard approval. |
| **`sap_gui_login_playground`** | Supports automated login only to verified private NPL/A4H playground systems; productive and borrowed systems use manual login. |

Detailed execution and ownership procedures are supplied by the installed skill.
