# Code Editing Tools

This set of tools enables the agent to effectively edit and syntax-check ABAP sources. The editing workflow:
- Fetch the file from SAP
- Edit and check syntax in a **local** file
- **With write permission**: push, activate. **Without write permission**: the user is responsible for pushing the source to SAP
- **Automated Shell Creation**: Stage the appropriate metadata or source artifact, then include its exact returned path in `sap_push(source_file_paths: ["..."])`. Dictionary metadata can establish a missing backend shell. Create classes through the returned native template workflow, which verifies the backend shell before reporting success. Classic Dynpro screens are represented and edited locally.
- Every code push is recorded in the internal version control system. 

![Version Control](./images/version_control.png)

- You can diff the versions and restore them to SAP system whenever needed.

![Diff](./images/diff.png)

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_activate_object`** | Activates the explicit targets array together on one SAP system and returns native diagnostics plus individual outcomes. A single target is a list of one. |
| **`sap_check_syntax`** | Runs a native ADT syntax check matching Eclipse engine logic to validate ABAP or native DDIC DDL source without saving. |
| **`sap_diff_versions`** | Computes unified diffs between revisions of an ABAP object (local draft vs. active, or between historical version numbers). |
| **`sap_fetch_inactive_objects`** | Fetches the list of all inactive objects currently held by the authenticated user from the SAP backend. |
| **`sap_fetch`** | Stages complete repository artifacts. Returns file_path, artifact hash/size/line count and bounded ABAP index; revision is the backend signature. Use sap_inspect_source for bounded local inspection. |
| **`sap_inspect_source`** | Inspects staged text: ABAP block index, exact block, lines or literal search with context. Bounds output by lines and bytes; continue with page.next_offset, next_byte_offset and expected_sha256. |
| **`sap_get_creation_template`** | Prepares object, screen, or extension templates. For sap_object use target.adt_type for a native variant, or target.repository_type for a handler without an ADT type. Select other flows by kind. |
| **`sap_push`** | Saves the explicit source_file_paths list and returns per-file outcomes. Optionally activate the complete saved set together after all saves succeed. |
| **`sap_run_tests`** | Executes ABAP Unit (AUnit) tests for classes, programs, or packages and returns test results. |
| **`sap_syntax_quick_fix`** | Retrieves or applies syntax quick-fix suggestions for ABAP compiler diagnostic messages. |

## Workspace lint and Cloudification

Workspace **Settings → Enable Local Lint** controls the local rule check and defaults to enabled. With it enabled, lint returns and gates on Error findings whose reported line was added or replaced relative to the stored backend baseline. Inspect `workspace_checks.lint_scope`; `baseline_available: false` means all current lines are checked. Fetch an editing baseline before making a focused change to legacy code. Disabling lint skips its rules and gate while SAP syntax checks, deep parameter validation, ABAP Unit discovery and optional Cloudification keep their existing behavior.

When enabled, workspace abaplint analysis runs before `sap_check_syntax` and `sap_push`. Workspace initialization creates `abaplint.json` when missing and preserves existing configurations. The default profile supports partial SAP checkouts: `parser_error` and configured `avoid_use` checks are Errors, `obsolete_statement` checks are Warnings, and `unknown_types` is disabled. Customize the workspace file for the customer landscape, retaining each rule's options when changing its severity. ABAP Unit test-class discovery and deep function-parameter validation remain enabled independently of Cloudification; the function-parameter checker validates calls against SAP signatures.

To adopt current defaults, back up your configuration, remove the workspace's `abaplint.json`, then restart the daemon or reopen its dashboard. Review the regenerated profile before restoring custom rules. Dependency URLs in the configuration supply no extra sources to local analysis; SAP resolves backend types and references.

The checks analyze the outgoing staged ABAP file and report its coverage. Locally available companion class aspects supply parsing context and are checked when staged separately. Source storage and editing continue under `./src/<system_alias>/`; a complete local repository is unnecessary, and unseen sources remain outside the check's coverage.

| Finding | Syntax check | Push |
| :--- | :--- | :--- |
| Configured abaplint error within the enabled lint scope | Returns the error before the SAP syntax request. | Stops with `ABAPLINT_RULES_FAILED`; correct the source and retry. |
| Configured abaplint warning | Excluded from the returned lint finding list. | Does not block by itself. |
| Incomplete local analysis | Reports the incomplete check. | Stops until the source can be analyzed. |
| Disallowed API already in the stored baseline | Cloudification warning. | Warning; existing use can remain. |
| Newly introduced disallowed API | Cloudification warning. | Stops with `CLOUDIFICATION_REVIEW_REQUIRED` and creates a pending review. |
| API absent from the selected dataset | Reported as **unverified**. | Does not require an exception by itself. |

Cloudification API checks run only when the developer enables them in the dashboard and syncs the selected SAP release profile. If the stored baseline cannot be parsed, disallowed usage requires review without being described as newly introduced. See [[Cloudification reviews and exceptions|Permissions#cloudification-reviews-and-exceptions]] for approval and retry steps. A multi-aspect push checks every changed source before its first write.

SAP syntax checks and ATC remain the authoritative backend checks. The Cloudification profile controls API policy for the workspace's Dev → Quali → Prod landscape. SAP determines the object's supported ABAP language version; see [[Dynamic ABAP Version Resolution|Dynamic-ABAP-Version-Resolution]].

## Staged identity and save confirmation

Use the exact `file_path` returned by fetch or template creation. Native filenames retain the complete lowercase ADT type: `/ACME/CL_ROUTER` becomes `#acme#cl_router.clas_oc.abap`, and its test classes use `#acme#cl_router.clas_oc.testclasses.abap`. Namespace slashes become `#`; the separator in an ADT type such as `CLAS/OC` becomes `_`. Owning containers remain explicit, for example `zgroup~zfunc.fugr_ff.abap` for a function module. Canonical native editing and inspection paths supply their identity directly. Separate translation, screen and repository-only formats retain their required companions.

`sap_push` and `sap_check_syntax` take an explicit `source_file_paths` array and infer the system, object and aspect from each path. List every intended class aspect separately. Use `parent_container` when an include needs its owning program or function group. Retired single-file selectors and `allAspects` requests return guidance to this list-based workflow before a write.

After updating, unlock each workspace and allow its pending native filename preparation to finish. Preparation verifies backups and preserves unresolved drafts for review. Follow [[Upgrade#automatic-workspace-preparation|automatic workspace preparation]] before continuing edits from older paths.

Native source saves and activation verify backend readback before refreshing the editing baseline. `SOURCE_FRESHNESS_UNVERIFIED`, `SOURCE_BASELINE_CONFLICT`, `saved_activation_unverified`, or activation `status: "unverified"` require inspection of active/inactive source and history before another write. After accepting inspected backend content, an editing fetch may use that read-only fetch's exact `revision` as `expected_revision`; a changed revision requires fresh inspection.

Discover supported creation, fetch, push, and activation operations with `sap_get_supported_capabilities` before extending an object workflow. Create and maintain packages manually in SAP. See [[Extensibility]] for the activated backend lifecycle contract.

Native table (`TABL/DT`) and structure (`TABL/DS`) source is staged as `<name>.tabl_dt.asddls` and `<name>.tabl_ds.asddls`. Use the returned source path for inspection, SAP syntax checks, and pushes; XML under `metadata/` describes repository metadata and creation shells. Preserve drafts from older `.tabl.xml` or `.tabl.abap` source paths, fetch the source again, and apply intended edits to the returned path. SAP's compiler validates this DDL; procedural ABAP lint and function-call analysis apply to ABAP source.

Function-module and function-group include creation verifies the owning group and its package on the selected system before permission and transport selection. Keep the function-group identity separate from its inherited package when preparing a creation template.

## SICF service lifecycle

ICF services use the `SICF` repository type in the existing create, fetch, push and activate workflow. Discover the selected backend's support with `sap_get_supported_capabilities`, obtain a metadata template with `sap_get_creation_template`, and retain the returned service identity and companion artifacts. An existing service is inspected with `sap_fetch` using its metadata aspect. Save the explicit metadata paths with `sap_push(source_file_paths: ["..."])`, then activate the returned target through `sap_activate_object(targets: ["..."])`.

The service identity includes its parent, so the same leaf name under different parents identifies different services. The lifecycle supports independent services beneath existing parents and exact-node activation. Handler classes keep their separate class deployment and activation workflow. Inspect `service_state.node_active`, `service_state.effective_active` and `service_state.inactive_ancestors` after activation; an inactive parent can prevent effective activation. Aliases, recursive activation, logon/security-setting changes and development-object deletion are outside this workflow.

Agent changes require Object Guard approval for the actual SICF object and applicable CTS checks. For the supplied Agent RPC and tunnel endpoints, the human-facing [[SICF setup action|Upgrade#create-sicf-endpoints]] creates the endpoint and synchronizes its connection path in one operation.

## ABAP Unit verification

Use `sap_run_tests` fields `passed` and `outcome` for automated verification. `passed` is true only for a `PASSED` outcome with at least one method result and no blocking method or higher-level alert. Other outcomes are `FAILED`, `NO_TESTS`, `ABORTED`, and `ERROR`; inspect alerts and spillovers even when method counters show no failures. Discovery that finds no tests returns `NO_UNIT_TESTS` before execution.

Execution and the AUnit Permission Wizard share active-source declarations and native executable selections. Inspect `aunit_discovery` for source, evaluation, or capability failures. Select supported classes or methods with an explicit risk ceiling; a whole-object approval is a separate unchecked choice. Normal Execution Guard review includes HARMLESS declarations. Bound class approvals cover every advertised active source aspect, including main source, definitions, implementations, macros, and test classes. Renew older include-only approvals when prompted. Changed source revokes temporary grants; unavailable live evidence blocks execution while preserving the grant for recovery. Review links can open test classes in SAP GUI. Connections with explicit [[automatic execution consent|Permissions#execution-guard-pending-method--test-approvals]] use that connection setting instead of individual consent prompts.

