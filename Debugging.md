# Debugging ABAP

SAP Bridge lets you investigate ABAP execution with your coding agent. You can reproduce a problem in SAP GUI while it inspects the running code, ask it to trace a controlled test, or exchange debugger-script results when it has no live connection.

## Choose how to work

| Mode | What you do | What you get |
| --- | --- | --- |
| **Collaborative SAP GUI debugging** | Open a fresh SAP GUI session, complete a short preparation form and reproduce the agreed action. | Breakpoint stops, call-stack and variable inspection, structure/table expansion and stepping with the agent. |
| **Assisted SAP GUI for Java** | Configure Java and GUI paths, log into SAP and approve the requested automation. | Automatic preparation of the selected session and optional report execution. |
| **Controlled request or test routine** | Describe a bounded HTTP test or ABAP scratchpad routine and approve its execution and effects. | A trace or interactive investigation, including selected variables and repeated stops. |
| **Manual collaboration without a live connection** | Run a supplied debugger script yourself and return its output. | Analysis of the captured data and, when needed, a revised collection script. |
| **RFC investigation** | Agree on the SAP user and controlled RFC reproduction, then approve the explained user-wide scope. | Investigation of an RFC execution outside the usual private preparation. |

Ask for breakpoints at a source line, statement, exception or message. At a stop, you can ask the agent to inspect a variable, expand an internal table, explain the stack, step into or over a call, or continue to the next stop. Agree before terminating a test execution rather than resuming it.

For example:

> Help me investigate this report. I will reproduce it in a fresh SAP GUI window. Stop before the calculation, inspect the inputs and total, and explain each change before continuing.

## Before you begin

- For live debugging, sign in to the intended Bridge instance and unlock the workspace vault. Your account needs Debugging access; the SAP connection needs native ADT debugging support and the necessary SAP authorizations. Manual script exchange needs your own native debugger access instead of a live Bridge connection.
- Confirm the **system, client and SAP logon user**, transaction/report and action to investigate. Agree on any changes the reproduction may make to business data.
- For live debugging, use the complete current skill/runtime package and review its bundled backend references through [[Upgrade]]. Keep the same Bridge connection and tunnel open through the investigation.
- Prepare before starting the live execution to capture. This workflow does not attach to an arbitrary transaction that is already running.

**Java automation is optional for manual collaboration.** You can use SAP GUI for Windows with the agent's ADT connection. Ordinary SAP GUI for Java transaction screens are also supported. SAP Screen Personas and scheduled background-job capture are outside these workflows.

## Collaborative debugging in your SAP GUI

### 1. Agree on the reproduction

Tell the agent your system, client and SAP user, what you expect, and where the result differs. It prepares debugging and sends a clipboard block for the startup form. Wait for that block before proceeding.

### 2. Open a fresh prepared window

In the SAP GUI command field, enter:

```text
/oSADT_START_TCODE
```

In the new window's startup form:

1. Click at the start of **Transaction** and press **Ctrl+A**.
2. Paste the complete multiline block supplied by the agent. Preserve its two empty rows after `SESS`; they leave Parameters and Eclipse project blank.
3. Check that Transaction, TID, IDE-ID, IDE user and Request user are filled as directed. Leave the final GUID and Trace-ID fields blank. If your frontend fills the form differently, ask for help entering those same values individually.
4. Press **Enter** to submit it. Tell the agent when the session manager appears.

Use this short command and form: some frontends truncate a longer combined startup command. The supplied values link this window to this investigation. Keep them private and request a fresh block if preparation expires or the investigation restarts.

### 3. Reproduce when the agent is ready

Stay in the same prepared window. Open the agreed transaction or report; `/nSE38` preserves the preparation for a report. Enter its name, then wait until the agent is ready before pressing **F8** or performing the action being investigated.

At a breakpoint, SAP GUI can look busy because ABAP execution is paused. Follow the findings in your chat and coordinate who is typing while you inspect, step and continue. A waiting window is not a reason to start the reproduction again.

For SAP GUI for Java, use ordinary transaction screens and let the agent provide source and debugger inspection. Its native new debugger and source display are unsuitable for this workflow.

### 4. Finish the investigation

Agree whether to continue, detach and let the application run, or terminate the test execution. Ask the agent to confirm debugger cleanup. Your SAP GUI session remains yours; check the application's result separately.

Preparation expires after five idle minutes. If setup takes longer, request renewed preparation before reproducing. After a timeout or interruption, first establish whether the original action completed before trying it again.

## Assisted debugging with SAP GUI for Java

Choose this when you want the agent to prepare a selected session or start a report. First complete [[SAP GUI for Java setup|Setup#6-setting-up-sap-gui-for-java-automation-optional]], which covers installation, scripting preferences, Java/GUI paths, starting the host and SAP login.

1. Confirm the system, client, SAP user, selected session and intended reproduction with the agent.
2. Review **SAP GUI Guard** requests: session preparation uses `SADT_START_TCODE` and `SESS`; automatic report execution uses `SADT_START_TCODE` and `SE38`. Approve the intended targets and application effects.
3. Wait for the agent to confirm readiness, then coordinate the agreed reproduction, input, inspection and continuation.

You decide when to run, pause for input, continue or end the test. You can use [manual session preparation](#collaborative-debugging-in-your-sap-gui) instead.

For Citrix or another remote desktop, follow [[remote GUI host setup|Connecting-to-Remote-SAP-Sessions#6-automate-remote-sap-gui-for-java]]. Assisted remote preparation needs the backend tunnel and GUI host paired to the same intended system/client.

## Debugging through a browser tunnel

First establish the [[console, Chrome/Edge extension or SICF connection|Connecting-to-Remote-SAP-Sessions]].

- For the **console connector**, run **Check debugging support** from a fresh SAP browser session, with other browser ADT activity closed and no requests running. An ordinary read does not establish stateful debugging support.
- For **HttpOnly cookie contexts**, use the **Chrome/Edge extension** or **SICF connector**. Shared SSO-domain cookie access is optional and needed only when the login uses a shared parent-domain cookie.
- Keep the original connector open and the remote desktop awake through cleanup. Complete cleanup before switching connectors, reloading the extension or restarting Bridge.

Console and extension connections use native endpoints and can support prepared GUI or controlled HTTP reproductions. RPC-backed scratchpad execution needs a connection providing that endpoint. Ask the agent to confirm the selected connection's capabilities before choosing a mode.

## Manual collaboration without a live connection

When only you can access SAP:

1. **Describe the problem.** Provide the SAP release, transaction/report, reproduction and source you are authorized to share. Agree on the breakpoint, values to collect and limits on hits, steps and table rows.
2. **Get a debugger script.** Ask for a versioned script and instructions for your release. If needed, supply your debugger's Script Wizard template or service signatures so the agent can use the correct interface.
3. **Run it yourself.** Open SAP's native New ABAP Debugger at the agreed point. In its **Script** tool, create or load the script, check syntax and start the agreed collection. Use a frontend supporting debugger scripting, such as SAP GUI for Windows. You control application execution and when collection stops.
4. **Return the evidence.** Display or export the output; transaction `SAS` can analyze native debugger script traces. Include the script version, location, completion/limit status and any error. Preserve the original and share an authorized copy with passwords, tokens and unrelated sensitive values removed.
5. **Review and iterate.** The agent explains the observations and can revise the script or request a precise additional check. Finish the scripting session and restore temporary debugger settings afterward.

A generated script still needs syntax and execution checks on your release. Return those outcomes with the data. Reading the agreed values is the normal scope; changing application variables or execution flow needs a separate decision.

## RFC debugging

For an agreed RFC execution outside the private preparation, the agent can request **user-wide external debugging**. Review the system, client, debugger login and target user before approving it. Activation and cleanup can affect external debugging settings used by SAP GUI, Eclipse or other debuggers for that user scope.

Start the reproduction after the agent confirms readiness. Keep the agreed user and connection throughout, then confirm cleanup and the application's outcome. Prefer private preparation for ordinary GUI and HTTP investigations.

## When something does not work

| What you see | What you can do |
| --- | --- |
| Java is missing, too old or incorrectly selected | Review **Workspace settings → Java runtime** on the computer running that host. Select a JDK 17+ executable and apply it by restarting the owning Bridge after finishing GUI work. |
| The collaborative breakpoint is not reached | Check system/client/user, a fresh submitted startup form, the same prepared window and that the agent was ready before reproduction. Request renewed preparation if it expired. |
| `DEBUGGER_USER_REQUIRED` | Verify the SAP browser login/client with the agent; relay connectivity alone does not verify the debugger user. |
| Console context support is unknown or unsupported | Run **Check debugging support** under its setup conditions, or use extension/SICF for HttpOnly contexts. |
| A tunnel or GUI operation times out | Keep the connection and evidence. Ask the agent to establish the original outcome before another attempt. |
| Cleanup is unconfirmed | Ask the agent to complete supported recovery. Extension **Recover previous tunnel HTTP contexts** and recovery of the agent's debugger records are separate steps. |

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_debug_attach`** | Prepares or attaches a debugging session for the agreed reproduction. |
| **`sap_debug_breakpoint`** | Sets, lists or clears the investigation's breakpoints; account-wide scope needs human approval. |
| **`sap_debug_context`** | Reads the current call stack, local variables and system fields. |
| **`sap_debug_evaluate`** | Expands structures, objects or internal-table variables for inspection. |
| **`sap_debug_step`** | Steps into, over or out of code, or continues execution. |
| **`sap_debug_trace`** | Captures a bounded debug trace from an authorized controlled trigger. |
| **`sap_debug_cleanup`** | Detaches debugging sessions and clears the investigation's breakpoints. |

Agent execution instructions and tool contracts are supplied by the installed skill.
