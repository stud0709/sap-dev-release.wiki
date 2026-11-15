# Editing ABAP code

SAP Bridge helps you develop ABAP with your coding agent while keeping drafts available locally and SAP changes under your control. You can ask it to explain existing code, prepare a change, check it against SAP, and save and activate the reviewed result when permissions allow.

## What you can do

| Capability | What you can ask for |
| --- | --- |
| Understand and change existing code | Explain a class or report, prepare a focused correction, or refactor an agreed part of it. |
| Create supported objects | Prepare new repository objects from the target system's available templates, using an existing package and the agreed transport. |
| Work beyond main ABAP source | Edit supported class includes, test classes, text elements, translations, classic screen definitions and Dictionary source. Availability depends on the target SAP system. |
| Check a proposed change | Run local rules, SAP syntax validation, function-parameter checks and optional API-policy checks. Request [[ATC findings|Processing-ATC-Findings]] or ABAP Unit tests where appropriate. |
| Review and recover versions | Compare recorded changes in the dashboard and restore an earlier supported source version as an inactive SAP draft. |

For example:

> In the development system, investigate this report and prepare a fix for the incorrect total. Explain the diff and check results before saving. Include a regression test, and ask me before running it.

## Before you begin

Open the intended workspace dashboard, sign in and unlock its vault. Confirm the SAP system and client with the agent. Code editing requires the relevant organization feature and member permission; backend changes additionally depend on the connection's write settings, **Object Guard**, SAP authorization and applicable transport checks.

Choose an eligible Development, Sandbox or Test connection for repository writes. Quality and Production connections are protected from repository changes; use your landscape's transport process to deliver approved changes there. For a new object, agree on its name, existing package and transport before creation. Create and maintain packages in SAP yourself.

With read access, you can still investigate and prepare local changes. If the agent cannot write to SAP, ask for a clear handover and apply the reviewed change through your normal SAP development tools.

## Work through a change

1. **Agree on the result.** Identify the object, expected behavior, reproduction and limits of the change. Include any tests or dependent objects that matter.
2. **Prepare a local draft.** The agent fetches current SAP source and keeps an editing baseline. Review the draft in your editor; local edits have not yet changed SAP. Tell the agent if another developer is working on the same object.
3. **Review the proposal and checks.** Ask for the diff, check results and any remaining uncertainty. Resolve missing validation or dependencies before saving. A syntax pass checks compilation; tests and reproduction establish behavior.
4. **Approve the intended SAP change.** Review pending **Object Guard** requests in the dashboard and confirm the package/transport where required. Check that the target is the intended system and object. See [[Permissions]].
5. **Save, activate and verify.** Saving source and activating it are separate outcomes. Ask for confirmation of both, followed by the agreed tests or reproduction. An activation failure can leave an inactive draft in SAP even though the save succeeded.

For a change spanning several class parts or objects, ask the agent to identify the complete set before saving. If only part of a save completes, review what reached SAP before trying again. A timeout or lost confirmation is a reason to inspect the current state; repeating the save can overwrite work.

## Review history and restore a draft

Open **Versioning** in the dashboard and select the system and object. The recorded history helps you review saved changes, their source differences and available transport information. Local history covers work recorded in this workspace; it is separate from your team's Git repository and SAP transport process.

![Version history](./images/version_control.png)

Open a version's diff to compare the source and discuss the change with your agent.

![Source comparison](./images/diff.png)

When an earlier supported source version is needed:

1. Review its diff against the current source and confirm the target system/object.
2. Open the restore action and review the selected version and applicable transport.
3. Choose **Restore Draft**. This creates an **inactive draft in SAP**; it does not complete activation.
4. Inspect the restored draft, run the appropriate checks, and activate it through the agreed development workflow.

If the dashboard reports that restoration reached SAP but local history or cleanup is incomplete, preserve that result and ask the agent to reconcile it before another restore.

## Workspace lint and Cloudification

These checks help you review a change before it reaches SAP. They have different purposes and controls.

| Check | Purpose | Your control |
| --- | --- | --- |
| Local lint | Applies the workspace's ABAP style and code rules. | **Settings → Enable Local Lint**, plus the workspace's `abaplint.json` configuration. |
| SAP syntax and function-parameter validation | Checks compilation and supported call signatures against the target system. | Ask the agent to run validation and explain any errors or incomplete checks. |
| Cloudification | Reviews API usage against the selected SAP release profile. | **Cloudification** settings, dataset synchronization and exception reviews. |
| ABAP Unit and ATC | Tests behavior and checks backend quality findings. | Agree on the scope and review any execution approval. |

### Configure local lint

**Enable Local Lint** defaults to enabled. Its configured Error findings block checks and saves when reported on lines added or replaced since the stored SAP baseline. Existing findings on unchanged lines are excluded. Without an editing baseline, all current lines are checked. Ask the agent to fetch current source before starting a focused change to legacy code.

The workspace creates `abaplint.json` when it is missing and preserves an existing configuration. Edit that file to adapt the rules and their options to your landscape. The default profile accommodates partial SAP checkouts: parser errors and configured prohibited-use rules are Errors, obsolete statements are Warnings, and unknown-type checks are disabled. Configured lint Warnings are excluded from the returned lint finding list and do not block a save by themselves.

Local checks cover the files being submitted, using available companion class files as context. They do not certify unseen source or replace SAP's knowledge of backend types and dependencies. An incomplete analysis needs attention before saving. To regenerate the current default profile, back up your configuration, remove `abaplint.json`, then restart Bridge or reopen the workspace dashboard and review the new file.

Turning local lint off skips its rules and save gate. SAP syntax checks, function-parameter validation, test discovery and separately enabled Cloudification retain their own behavior.

### Configure API policy

When Cloudification is available for your organization, open its dashboard tab, select the **SAP release profile**, enable **Cloudification API checks**, and click **Sync SAP dataset**. Use **Save settings** for later enable/disable changes. This policy applies to the workspace's development-to-production landscape.

| API-policy result | What it means for your change |
| --- | --- |
| Disallowed API already in the stored baseline | Reported as a warning; the existing use can remain. |
| Newly introduced disallowed API | Saving waits for a review in **Cloudification → Pending reviews**. Inspect the API and scope before approving an exception or changing the proposal. |
| API absent from the selected dataset | Reported as **unverified**; absence alone does not require an exception or prove that the API is released. |
| Baseline cannot be analyzed | A disallowed use requires review without a reliable claim that it is new. |

API-policy exceptions and object write permissions are separate approvals. See [[Cloudification reviews and exceptions|Permissions#cloudification-reviews-and-exceptions]] for exact and broader exceptions. SAP syntax checks and ATC remain the authoritative backend checks.

## ABAP language compatibility

SAP determines the language versions and syntax supported by the target system, package and object. For a new object, confirm the intended package and language version with the agent. If SAP rejects that choice, review the technical error and choose a version supported by the package before retrying.

The Cloudification release profile selects API policy; it does not change the object's ABAP language version. Local lint rules are an additional check. Use SAP syntax validation and ATC to verify compatibility with the actual backend.

## Run ABAP Unit tests

Agree with the agent on the object or package, test classes/methods and maximum permitted risk. In **Execution Guard**, review the current test source, supported selections and **Maximum allowed risk level policy** before approving. Whole-object execution is a separate choice. Even tests declared harmless require approval under the normal consent flow.

Source changes can require renewed approval. If current source or executable selections cannot be verified, resolve that failure before running tests. See [[Execution Guard|Permissions#execution-guard-pending-method--test-approvals]] for approval options and the optional connection-specific automatic consent setting.

Ask for the overall outcome and any class-level or run-level errors as well as method counts. Zero failures with no executed tests is not a passing test run. An aborted run or unavailable result still needs investigation.

## Other supported editing tasks

- **Dictionary tables and structures:** ask to inspect and edit their native DDL source. Metadata used to create an object is distinct from its editable source; SAP's compiler checks this DDL.
- **GUI status and title:** ask to inspect a program or function group's Menu Painter definitions and propose one named standard status/title pair. Existing definitions are preserved; the reviewed source, original language, Object Guard and transport requirements apply.
- **ICF services:** ask to inspect or maintain a specific independent service beneath an existing parent. Confirm the full service path because names can repeat beneath different parents. Handler classes are deployed separately, and inactive ancestors can prevent a service from becoming reachable. Aliases, recursive activation, security/logon-setting changes and development-object deletion are outside this workflow. For the supplied Bridge endpoints, use the dashboard's [[SICF setup action|Upgrade#create-sicf-endpoints]].

## When a change is blocked or unconfirmed

| Situation | Your next step |
| --- | --- |
| SAP source changed since the draft was fetched | Ask for a comparison of current SAP source and your draft. Agree which changes to retain before refreshing the editing baseline. |
| Save succeeded but activation failed | Inspect the inactive draft and activation diagnostics. Correct or activate the saved work rather than repeating the original save blindly. |
| Source readback or cleanup could not be confirmed | Keep the draft and technical details. Ask the agent to inspect active/inactive source and history before another write. |
| Older workspace drafts need preparation | Follow [[workspace upgrade review|Upgrade#automatic-workspace-preparation]]. Preserve its backups and review files, then reconcile intended edits with freshly fetched source. |
| A capability is unavailable on this SAP system | Ask for the supported alternative or manual handover. Use the [[complete supported upgrade|Upgrade]] when bundled references need updating. |

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_get_creation_template`** | Prepares a starting template for a supported object, screen or extension. |
| **`sap_fetch`** | Retrieves repository artifacts for inspection or editing. |
| **`sap_inspect_source`** | Inspects selected parts of retrieved source. |
| **`sap_push`** | Saves reviewed local drafts to SAP, with optional activation of the saved set. |
| **`sap_check_syntax`** | Checks source with the native SAP syntax checker without saving it. |
| **`sap_syntax_quick_fix`** | Retrieves or applies available syntax corrections. |
| **`sap_activate_object`** | Activates an agreed set of objects and reports individual outcomes. |
| **`sap_fetch_inactive_objects`** | Lists inactive objects held by the connected SAP user. |
| **`sap_list_versions`** | Lists locally recorded object history. |
| **`sap_list_remote_versions`** | Lists historical object versions retained in SAP. |
| **`sap_fetch_remote_version`** | Retrieves a selected historical SAP version. |
| **`sap_diff_versions`** | Compares drafts, active source or historical versions. |
| **`sap_get_element_info`** | Retrieves type information and help for source symbols. |
| **`sap_generate_gui_status`** | Adds an agreed standard GUI status and title while preserving existing definitions. |
| **`sap_run_tests`** | Runs ABAP Unit tests and returns their results. |
| **`sap_verify_transport`** | Checks transport status, tasks, object locks and recorded table keys. |

Detailed file identities, tool parameters and save/activation procedures are supplied by the installed skill.
