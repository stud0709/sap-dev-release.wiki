# Debugging Tools & Workflows

Use the native SAP ADT debugger tools for authorized scratchpad routines, controlled HTTP requests, SAP GUI reports and prepared interactive reproductions. The runtime binds the trigger, external breakpoints, and listener to that connection's private debugger project. Include the initialized workspace's absolute `workspace_dir` and the selected `system_alias` in every call.

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_debug_trace`** | One-shot debug trace with an Execution-Guard-authorized scratchpad or controlled HTTP trigger. Captures stack and variables, optionally steps, and cleans up owned debugger resources. |
| **`sap_debug_breakpoint`** | Sets, lists, or clears this connection's owned project breakpoints. |
| **`sap_debug_attach`** | Attaches to a guarded scratchpad or HTTP trigger, launches a GUI report, or prepares and waits for a bound GUI/external reproduction in this connection's private debugger project. |
| **`sap_debug_context`** | Retrieves current call stack, local variables, and system fields for an active debug session. |
| **`sap_debug_step`** | Steps or continues an active session. Successful terminal actions retire the session and return `status: "session_closed"`. |
| **`sap_debug_evaluate`** | Evaluates ABAP expressions, variables, or internal tables in an active debug session. |
| **`sap_debug_cleanup`** | Cleans up selected owned debugger sessions and external breakpoints; complete-scope cleanup also retires the owned listener. |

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
2. Call `sap_debug_attach` with `scratchpad_params` or an authorized controlled HTTP `trigger_uri` and a bounded `timeout_seconds`. Retain the returned `session_id`.
3. Inspect with `sap_debug_context` and `sap_debug_evaluate`. Step with `stepInto`, `stepOver`, `stepReturn`, or `stepContinue`. Successful `detachDebugger` and `terminateDebuggee` actions return `status: "session_closed"` after retiring the selected session.
4. Run `sap_debug_cleanup` for the intended owned resources and inspect its confirmed outcomes.

### Owned inventory and recovery

`sap_debug_breakpoint(action: "list")` returns the connection's owned inventory. `provenance: "sap_dev_owner"` and `completeness: "owner_only"` identify that scope. An empty owned inventory establishes only the absence of acknowledged resources in that scope.

Cleanup with `session_id` selects that session; `breakpoint_uri` selects owned breakpoints at that exact URI. Both selectors combine those targets. Omitting both selects the connection's complete owned scope and retires its listener. Selective cleanup preserves unselected sessions, breakpoints, and the listener. Preserve recovery evidence and obtain developer assistance when `confirmation` remains unresolved or native cleanup fails.

## Track C: Agent-Assisted SAP GUI Debugging (Windows & Java GUI)

**Availability:** GUI report launch and prepared passive attachment are part of the restored debugger candidate. Use a coherent product release containing these capabilities and its matching backend references. A connected tool schema without `trigger_program`, `trigger_gui` or `prepare_only` requires an upgrade before using these workflows.

Ordinary SAP GUI sessions are supported over direct connections and configured encrypted tunnels. SAP Screen Personas debugging remains deferred. For automatic setup over a tunnel, pair both the browser tunnel and GUI agent to the same system/client connection. Backend readiness and GUI-agent readiness are separate: check `sap_bridge_status` and `sap_gui_status`.

### Collaborative transaction debugging: you reproduce, the agent debugs

You can operate the business transaction while the agent handles breakpoints, inspection and stepping:

1. Tell the agent the system, client, SAP username, transaction and the action to investigate. Agree on any business-data changes before reproducing them.
2. Open a **fresh SAP GUI session**, logged on as the intended target user. The agent confirms its exact system/client/user/session with `sap_gui_status`; unrelated sessions stay untouched.
3. The agent fetches fresh active source, sets the relevant breakpoint with the same target `user`, and prepares that session with `sap_debug_attach(prepare_only: true, trigger_gui: true, gui_session: <native session number>, user: "TARGET_USER")`. GUI Guard must authorize `SADT_START_TCODE` and its initial destination `SESS`.
4. Wait for the agent to confirm that preparation returned `status: "listening"` and the expected GUI target. The agent starts a bounded, triggerless `sap_debug_attach` on the **same persistent MCP connection**, with the same target user, while you reproduce the transaction in that prepared session.
5. When the breakpoint is reached, execution pauses. The agent can inspect the stack and variables, expand structures or tables, step through ABAP, and explain the findings. Coordinate further GUI actions with the agent while execution is paused.
6. The agent continues or detaches as agreed, then calls `sap_debug_cleanup` for its owned scope and verifies the outcome. Your SAP GUI session remains open.

Prepare the session **before starting the execution to capture**. This workflow does not promise attachment to an arbitrary transaction that is already running. Preparation expires after five idle minutes; confirm readiness again if it expires.

For SAP GUI for Java, keep the native new debugger and source display closed. The agent performs debugging and source inspection through the ADT tools; you use the ordinary transaction screens.

### Manual session binding

If you prefer to prepare the GUI yourself, the agent calls `sap_debug_attach(prepare_only: true, user: "TARGET_USER")` and provides the exact startup command returned in `binding.gui_commands`. Paste that command into the fresh session's command field before starting the transaction. Preserve both generated project identities and the separate target-user and ADT-login fields exactly. Keep this binding information inside the authorized working session.

The agent then waits with a triggerless attachment while you reproduce the transaction. A matching preparation and attachment use the same target user and persistent MCP connection.

### Automatic report debugging

After selecting the fresh session and setting a breakpoint, the agent can call `sap_debug_attach(trigger_program: "ZREPORT", gui_session: <native session number>, user: "TARGET_USER")`. This prepares the private binding and executes the report through SE38. GUI Guard must authorize `SADT_START_TCODE` and `SE38`; authorize the report's own effects separately. The agent inspects and steps with the standard debugger tools, then cleans up its owned scope.

Omitting `gui_session` selects a session only when system/client/user identify one unambiguous match. Use the native SAP session number when several sessions match; GUI connection/session indexes describe screen positions.

## Other users and external producers

The authenticated ADT user and the execution target user are distinct. A GUI producer must be logged on as the target user, and the ADT user needs SAP's native authorization to debug that user. Set breakpoints, prepare, attach and clean up with the same `user` on one persistent MCP connection. Changing `user` does not change the login used by an agent-triggered scratchpad or controlled HTTP request.

Prepared external attachment also returns `binding.request_headers` for an authorized HTTP producer. Forward those exact headers only within the authorized reproduction, then wait for that bound execution. Arbitrary unbound RFC/background-job capture requires a separately verified native capture workflow.

An attachment timeout or rejected authorization is a failed capture. Preserve its technical reason and clean up owned resources; an empty owned inventory does not prove the absence of unrelated SAP debugging state. Use [[Diagnostics]] for disconnected-system evidence, and [[SAP GUI Automation|SAP-GUI-Automation]] for guarded GUI navigation.
