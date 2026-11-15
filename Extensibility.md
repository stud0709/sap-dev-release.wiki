# Extending SAP Bridge

You can add supported SAP object workflows and reviewed ABAP routines without changing the Bridge executable. Extensions use the existing tools and remain subject to feature access, workspace guards and native SAP authorization.

## Choose the extension you need

| Need | Supported approach | What it provides |
| --- | --- | --- |
| Work with an additional repository object type | An ABAP object handler based on the supplied `ZCL_SAP_DEV_OBJECT_HDLR` reference. | The declared creation, reading, saving or activation operations for that type on the selected system. |
| Run a reusable ABAP procedure or exploratory routine | A registered routine in `ZCL_SAP_DEV_RPC_EXT`, including the supplied scratchpad workflow. | An activated ABAP operation with structured inputs/results, reviewed through Execution Guard. |
| Handle an unfamiliar artifact suffix correctly | Local file-extension classification. | Text or binary handling for the artifact; classification alone does not implement a SAP object lifecycle. |

Start by asking whether the target system already supports the operation. A custom extension may be unnecessary. For example:

> Check whether this object type can already be read and updated on our development system. If support is missing, explain the smallest supported extension, its permissions and transport requirements before implementing it.

## Before you begin

Use the complete current skill/runtime package and its matching [[ABAP reference set|Upgrade#2-managed-abap-reference-objects--landscape-strategy]]. For classic backend extensions, the intended system needs the current references and a working Bridge RPC service. Confirm the connection, system/client, existing package and transport.

Prepare and activate extension code on an eligible Development, Sandbox or Test connection through the normal [[editing workflow|Code-Editing]]. Use your landscape's transport process for delivery to other systems. Create and maintain packages in SAP yourself.

Have the SAP administrator verify service access and the authorizations for the extension's actual operations. Object Guard approval controls deployment; Execution Guard controls routine invocation. An invocation grant does not replace the native SAP checks that custom ABAP must perform before reading or changing data.

## Add support for an object type

1. **Agree on the capability.** Identify the exact object family or variant and which operations you need: a template, creation, reading, saving or activation. Availability can differ between SAP systems.
2. **Review the proposal.** Ask the agent to explain the handler, the artifacts you will edit, the SAP permissions and transport requirements, and how each save or activation will be verified. A template alone does not establish that the full workflow is implemented.
3. **Implement and activate.** Use a customer-owned direct subclass of the current supplied ABAP base class. A handler can implement the operation or delegate supported metadata operations to native ADT. If you implement it yourself, select the system under **System → ABAP Reference Files**, choose **Refresh**, then use **View ABAP** to inspect the current public typed contract.
4. **Check the selected system again.** Ask the agent to confirm the activated capability and its supported operations. Resolve unsupported, unverified or conflicting declarations before relying on the extension.
5. **Verify a bounded use.** Review the generated template or fetched artifact first, then approve the intended write and transport when needed. Ask for independent saved/active-content confirmation and cleanup results.

The supported lifecycle covers the declared template/create/read/save/activate operations. ABAP development-object deletion remains a human SAP development task. A file-format declaration or reference XML alone does not grant write access or supply missing behavior.

## Add and run an ABAP routine

Use a routine when you need a reviewed wrapper around a supported SAP API/BAPI, an exploratory calculation, or an operational procedure with explicit inputs and effects. The supplied scratchpad is an existing place for bounded exploratory work; additional behavior must be implemented and activated before it can run.

1. Agree on the input, intended result, affected data, native authorizations and failure/cleanup behavior. Separate read-only analysis from data-changing execution.
2. Review the proposed source and its exact exposed routine name. The extension must explicitly register the routine; adding a public method alone does not make it callable by the agent.
3. Deploy and activate through the ordinary Object Guard and transport workflow. Preserve custom code when updating the supplied extension class.
4. Ask the agent to request the agreed invocation. If permission is needed, review its pending request in **Execution Guard**, including the activated routine, offered scope/duration and source binding. After approval, have the agent continue the agreed invocation. Existing grants or configured automatic consent can allow it without a new pending request; see [[Execution Guard permissions|Permissions#execution-guard-pending-method--test-approvals]].
5. Inspect the invocation result and independently verify any application-data change. Preserve partial or unconfirmed outcomes and inspect the original execution before retrying it.

The routine's developer is responsible for validating the actual target and operation and retaining the native SAP authorization checks. Review those checks for each scratchpad action as well as for reusable routines. A successful invocation does not establish that an application change had the intended effect.

## Classify a file extension

If an artifact suffix is unfamiliar, ask the agent to verify its format and register it as text or binary where appropriate. This affects local artifact handling. It supplies no SAP read/write implementation, object-type routing, native capability or permission grant.

Use an object handler when new SAP lifecycle support is required; file classification serves a different purpose.

## Keep customizations through upgrades

Before deploying bundled references, use **Compare this file** where available in **System → ABAP Reference Files** and review existing custom extension changes. Preserve the source you need, reconcile it with the current supported contract, then review the selected deployment and any overwrite confirmation. See [[Upgrade]].

After activation, check capability discovery and perform the agreed focused verification again. Update routine registration and review source-bound execution approvals when the code changes. Use the coherent current runtime/reference set to resolve compatibility errors.

Current object extensions use activated ABAP handlers. Older local object-routing entries and external executable hooks are retired execution paths; retained historical data is available for preservation and migration rather than active routing.

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_get_supported_capabilities`** | Discovers supported object lifecycle operations and aspects. |
| **`sap_execute_ext_method`** | Runs an explicitly registered ABAP extension routine under Execution Guard and native SAP permissions. |
| **`sap_register_file_extension`** | Classifies a custom file extension as text or binary. |

Detailed lifecycle declarations, method signatures, type selectors, paging and invocation examples are supplied by the installed skill and current bundled ABAP references.
