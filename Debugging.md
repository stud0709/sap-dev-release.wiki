# Debugging Tools & Workflows

For connected systems, use the native SAP ADT debugger tools for authorized scratchpad routines, controlled HTTP requests, SAP GUI reports and prepared interactive reproductions. The runtime binds the trigger, external breakpoints, and listener to that connection's private debugger project. Include the initialized workspace's absolute `workspace_dir` and the selected `system_alias` in every call. For manual/offline systems, Track D describes user-run debugger scripts and analysis of the returned data.

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_debug_trace`** | One-shot debug trace with an Execution-Guard-authorized scratchpad or controlled HTTP trigger. Captures stack and variables, optionally steps, and cleans up owned debugger resources. |
| **`sap_debug_breakpoint`** | Sets, lists, or clears this connection's owned project breakpoints. |
| **`sap_debug_attach`** | Prepares or attaches a private debugger project over direct/tunnel connections, using guarded HTTP/scratchpad triggers, fresh user-owned GUI/program execution, or a bound producer. |
| **`sap_debug_context`** | Retrieves current call stack, local variables, and system fields for an active debug session. |
| **`sap_debug_step`** | Executes single-step debugging commands (step into, step over, step return, or continue) in an active session. |
| **`sap_debug_evaluate`** | Expands a returned variable parent_id to inspect its child variables, structure components, or internal-table rows in an active debug session. |
| **`sap_debug_cleanup`** | Detaches selected sessions and clears owned breakpoints for this MCP connection. Whole-scope cleanup retires its listener. Inspect outcomes and preserve unresolved recovery evidence. |

## Supported triggers and prerequisites

Fetch fresh active source with `sap_fetch(for_editing: false)` before choosing a breakpoint. For scratchpad routines, request `aspect: "implementations"` on `ZCL_SAP_DEV_RPC_EXT` and use an executable line from the returned local implementations source.

For agent-triggered execution, select exactly one trigger form:

- `scratchpad_params` invokes the activated `EXECUTE_SCRATCHPAD` routine through the same Execution Guard as `sap_execute_ext_method`. The runtime resolves the connection's configured service path. Bundled actions are `HELLO_WORLD` and `CALC`, using exact uppercase names.
- `trigger_program` executes a report in a fresh, selected SAP GUI session after private-project preparation. See Track C.
- For another authorized HTTP reproduction, supply `trigger_request` to `sap_debug_trace`, or `trigger_uri` and optional HTTP fields to `sap_debug_attach`. The reproduced operation retains its API and object guard requirements; authorize any business-data effects as part of that reproduction.

Controlled HTTP and scratchpad triggers execute as the connected SAP user. To debug execution by another authorized user, prepare a fresh GUI session logged on as that user, or prepare a bound external producer, as described below. SAP's native debugging authorization applies. A triggerless `sap_debug_attach` waits for execution bound to the prepared private project on the same persistent MCP connection. Direct RPC URLs return `FORBIDDEN_RPC`; use the guarded scratchpad trigger for those routines.

Confirm the connected tool schema exposes `scratchpad_params` before using that form. A missing parameter calls for a complete skill/runtime update and the matching bundled ABAP reference upgrade through [[Upgrade]]. Resolve `DEBUGGER_PROJECT_LISTENER_UNSUPPORTED` against the selected backend before retrying. Preserve other developers' listeners and debugging settings.

## Track A: One-Shot Request Trace (`sap_debug_trace`)

Supply one breakpoint target (`line`, `statement`, `exception`, or `message`), one trigger, and optional watch variables. This example traces the guarded scratchpad; replace the URI and line with the executable location from the fresh implementations fetch:

```json
{
  "line": {
    "uri": "/sap/bc/adt/oo/classes/zcl_sap_dev_rpc_ext/includes/implementations",
    "line": 42
  },
  "scratchpad_params": {"action": "HELLO_WORLD", "name": "World"},
  "watch_variables": ["SY-SUBRC"],
  "auto_step_count": 2
}
```

Inspect structured status and `cleanup_applied` after the call. Captured variables establish the observed execution state; cleanup needs its own confirmed result. For `CALC`, supply optional `amount` and `rate`; omitted or zero inputs use 100 and 19, and `total` is their product.

## Track B: Interactive Stepping

1. Set a breakpoint with `sap_debug_breakpoint(action: "set")`, using one fresh-source line, statement, exception, or message target.
2. Call `sap_debug_attach` with `scratchpad_params` or an authorized controlled HTTP `trigger_uri` and a bounded `timeout_seconds`. Retain the identifier returned at `context.session_id` on a successful attachment.
3. Inspect with `sap_debug_context` and expand returned variable IDs with `sap_debug_evaluate(parent_id: ...)`. Step with `stepInto`, `stepOver`, `stepReturn`, or `stepContinue`. Successful `detachDebugger` and `terminateDebuggee` actions return `status: "session_closed"` after retiring the selected session.
4. Run `sap_debug_cleanup` for the intended owned resources and inspect its confirmed outcomes.

### Owned inventory and recovery

`sap_debug_breakpoint(action: "list")` returns the connection's owned inventory. `provenance: "sap_dev_owner"` and `completeness: "owner_only"` identify that scope. An empty owned inventory establishes only the absence of acknowledged resources in that scope.

Cleanup with `session_id` selects that session; `breakpoint_uri` selects owned breakpoints at that exact URI. Both selectors combine those targets. Omitting both selects the connection's complete owned scope and retires its listener. Selective cleanup preserves unselected sessions, breakpoints, and the listener. Preserve recovery evidence and obtain developer assistance when `confirmation` remains unresolved or native cleanup fails.

## Track C: Collaborative SAP GUI Debugging

**Availability:** Use a coherent sap-dev version with prepared passive attachment and matching bundled backend references. User-led collaboration uses `sap_debug_attach(prepare_only: true)` and its returned binding. Optional automatic preparation and report execution additionally require the `trigger_gui` and `trigger_program` selectors.

Ordinary SAP GUI sessions are supported over direct connections and configured encrypted tunnels. The collaborative baseline uses your existing native frontend, such as **SAP GUI for Windows**, and the agent's authorized ADT connection. The agent guides you through linking your session to its debugger project. SAP Screen Personas debugging remains deferred.

SAP GUI for Java, GUI-agent pairing and automatic session discovery are optional conveniences. Backend readiness uses `sap_bridge_status`; `sap_gui_status` describes Java bridge sessions when that optional bridge is available.

### Collaborative transaction debugging: you reproduce, the agent debugs

You can operate the business transaction while the agent handles breakpoints, inspection and stepping:

1. Tell the agent the system, client, SAP username, transaction and the action to investigate. Agree on any business-data changes before reproducing them.
2. Open a **fresh session in your SAP GUI**, such as SAP GUI for Windows, logged on as the intended target user. Confirm its system, client and username to the agent.
3. The agent fetches fresh active source, sets the relevant breakpoint with the same target `user`, and calls `sap_debug_attach(prepare_only: true, user: "TARGET_USER")`.
4. The agent gives you the exact startup command returned in `binding.gui_commands` and guides you to paste it into the fresh session's command field and press Enter. This links your session to the agent's private debugger project. Confirm that setup completed before starting the transaction.
5. Coordinate reproduction with the agent. It starts a bounded, triggerless `sap_debug_attach` on the **same persistent MCP connection**, with the same target user, while you start the agreed transaction or report in that bound session.
6. When the breakpoint is reached, execution pauses. The agent can inspect the stack and variables, expand structures or tables, step through ABAP, and explain the findings. Coordinate further GUI actions with the agent while execution is paused.
7. The agent continues or detaches as agreed, then calls `sap_debug_cleanup` for its owned scope and verifies the outcome. Your SAP GUI session remains open.

Use the same target `user` for breakpoints, preparation, attachment and cleanup. Coordinate who controls GUI input during each phase; the bridge provides no enforced human-input lock.

Prepare the session **before starting the execution to capture**. This workflow does not promise attachment to an arbitrary transaction that is already running. Preparation expires after five idle minutes; confirm readiness again if it expires.

For SAP GUI for Java, keep the native new debugger and source display closed. The agent performs debugging and source inspection through the ADT tools; you use the ordinary transaction screens.

### The startup command that links your session

The agent supplies the complete command for your session; use that returned value. Its form is:

```text
/n*SADT_START_TCODE D_AIE_TCODE=SESS;D_TID=<project-ID>;D_IDE_ID=<project-ID>;D_REQUEST_USER=<target-user>;D_IDE_USER=<ADT-login>
```

Paste the returned command into the fresh session's command field before starting the transaction. Preserve both generated project identities and the separate target-user and ADT-login fields exactly. Keep this binding information inside the authorized working session. The agent guides setup and interprets any technical rejection before attempting attachment.

The agent then waits with a triggerless attachment while you reproduce the transaction. A matching preparation and attachment use the same target user and persistent MCP connection.

### Optional Java bridge preparation and report debugging

If you choose automation and have a Java bridge, the agent can identify a fresh target session with `sap_gui_status` and prepare it with `sap_debug_attach(prepare_only: true, trigger_gui: true, gui_session: <native session number>, user: "TARGET_USER")`. GUI Guard must authorize `SADT_START_TCODE` and `SESS`. Continue with the same coordinated reproduction and triggerless attachment. For automatic setup over a tunnel, pair both the browser tunnel and GUI agent to the same system/client connection.

After selecting the fresh session and setting a breakpoint, the agent can call `sap_debug_attach(trigger_program: "ZREPORT", gui_session: <native session number>, user: "TARGET_USER")`. This prepares the private binding and executes the report through SE38. GUI Guard must authorize `SADT_START_TCODE` and `SE38`; authorize the report's own effects separately. The agent inspects and steps with the standard debugger tools, then cleans up its owned scope.

Omitting `gui_session` selects a session only when system/client/user identify one unambiguous match. Use the native SAP session number when several sessions match; GUI connection/session indexes describe screen positions.

## Track D: Manual/offline collaboration with debugger scripts

When you can access SAP but the agent has no live connection to that system, you can collaborate through native **ABAP Debugger Scripting**:

**Agent generates a script → you run it in the debugger → you collect and share the results → the agent evaluates them.**

1. **Describe the problem.** Give the agent the SAP release, system/client, transaction or program, reproduction steps and relevant active source or source excerpt. Agree on the breakpoint, variables or table fields to collect and limits on hits, steps and rows. You remain in control of executing the transaction and any business-data changes.
2. **Receive the script.** The agent supplies a script with an identifier/version, setup instructions, trigger, collection limits and expected output. It uses your release's native script template and Script Wizard services. If compatibility is uncertain, provide the template or service signatures generated by your debugger so the agent can adapt the script. Collection reads the agreed values by default; changing application variables or execution flow needs a separate decision.
3. **Run it yourself.** Enter the native New ABAP Debugger at the agreed location. In its Script tool, create or load the supplied script, check its syntax and start the agreed collection. You control continuing the application and ending the script. Use a frontend that supports the native debugger's scripting tool, such as **SAP GUI for Windows**; SAP GUI for Java's unsupported native new debugger/source display is unsuitable. Available loading and saving options depend on your release and permissions.
4. **Collect and return the results.** Display the script output or trace; native debugger traces can also be analyzed with transaction `SAS`. Export or copy the results using the facilities available in your system, preferably as text or tabular data. Include the script version, source location, run identity and whether collection completed, reached a limit or failed. Keep the original and share an authorized diagnostic copy with passwords, tokens and unrelated sensitive data removed; identify redactions and omissions.
5. **Review the agent's evaluation.** The agent correlates the returned data with your source, explains the observations and distinguishes them from hypotheses. If more evidence is needed, it supplies a revised bounded script or asks for a precise additional observation. Finish the scripting session and restore temporary debugger settings after collection.

This workflow uses SAP's native debugger scripting facilities under your control. Generating a script does not establish that it passed syntax checks or ran successfully on your system; return those outcomes with the data. A live agent connection is unnecessary for evaluating the evidence.

SAP documentation: [Debugger Scripting](https://help.sap.com/docs/SAP_NETWEAVER_740/ba879a6e2ea04d9bb94c7ccd7cdac446/68c9bbb62be34d2eaac1c5d3ccd2ba48.html), [Creating and Executing a Script](https://help.sap.com/docs/PRODUCT_ID/ba879a6e2ea04d9bb94c7ccd7cdac446/21f8f3a2a7af44a38d8f3bc572312ad0.html?version=7.52.0), and [SAS trace analysis](https://help.sap.com/docs/SAP_NETWEAVER_731_BW_ABAP/ba879a6e2ea04d9bb94c7ccd7cdac446/2a132d112ea84ef99c2ca8607e79852b.html).

## Other users and external producers

The authenticated ADT user and the execution target user are distinct. A GUI producer must be logged on as the target user, and the ADT user needs SAP's native authorization to debug that user. Set breakpoints, prepare, attach and clean up with the same `user` on one persistent MCP connection. Changing `user` does not change the login used by an agent-triggered scratchpad or controlled HTTP request.

Prepared external attachment also returns `binding.request_headers` for an authorized HTTP producer. Forward those exact headers only within the authorized reproduction, then wait for that bound execution. Arbitrary unbound RFC and genuine scheduled-background-job capture remain unverified and outside this prepared workflow.

An attachment timeout or rejected authorization is a failed capture. Preserve its technical reason and clean up owned resources; an empty owned inventory does not prove the absence of unrelated SAP debugging state. Use [[Diagnostics]] for disconnected-system evidence, and [[SAP GUI Automation|SAP-GUI-Automation]] for guarded GUI navigation.
