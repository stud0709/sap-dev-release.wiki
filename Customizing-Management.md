# Customizing management

SAP Bridge helps you find SAP customizing activities, inspect existing settings and prepare reviewed changes to supported tables, maintenance views and view clusters. You choose the target, changes, execution engine and transport before granting access.

The two maintenance tools are:

| MCP tool | Purpose |
| :--- | :--- |
| **`sap_maintain_customizing`** | Maintains customizing tables and views using SAP GUI automation. Use sap_maintain_customizing_bcset when possible. |
| **`sap_maintain_customizing_bcset`** | Applies BC Set record changes (insert, update, delete) to customizing tables and views with transport request tracking. |

Related discovery and approval tools:

| MCP tool | Purpose |
| --- | --- |
| **`sap_search_customizing`** | Finds SPRO activities and customizing paths. |
| **`sap_explore_customizing`** | Inspects customizing structure, relationships, documentation and current entries. |
| **`sap_request_customizing_permissions`** | Requests the target and engine approval reviewed in Customizing Guard. |

## Choose the maintenance engine

| Engine | When to use it | What you need |
| --- | --- | --- |
| **BC Set (Headless)** | Preferred for supported table/view changes that can be expressed with exact keys and values, including supported language-dependent texts. | Current bundled backend references, native SAP authorization and Customizing Guard approval. SAP GUI automation is unnecessary. |
| **GUI Automation (SM30/SM34)** | Use native maintenance dialogs when the activity needs their screen logic or Table Maintenance Generator (TMG) events, or the BC Set workflow cannot cover it. Supported view-cluster maintenance also uses this engine. | A ready SAP GUI for Java session, GUI automation feature access and the applicable customizing/GUI permissions. See [[GUI setup|Setup#6-setting-up-sap-gui-for-java-automation-optional]]. |

BC Set processing follows its activation workflow, which can differ from interactive SM30/SM34 maintenance. Review required derivations and consistency checks before choosing it; use GUI maintenance when the activity depends on dialog or TMG logic. Confirm the intended settings with the agreed backend and application checks afterward. See [SAP's BC Set check and activation guidance](https://help.sap.com/docs/ABAP_PLATFORM_NEW/521cd184dd2f491a9a4179edb66951c3/4da53b72327f212fe10000000a42189e.html?version=202210.000).

A BC Set preview validates the supplied target, fields, keys and values and estimates affected rows. It is read-only: it does not prove that productive activation, saving or transport recording will succeed. Review the result and the required application checks before applying a change.

## Work through a change

1. **Find the activity.** Tell the agent the business setting, SPRO activity or known table/view. Ask it to identify the actual maintenance target and explain the relevant IMG documentation.
2. **Review the records.** Confirm the system/client, complete keys, current values, proposed additions/updates/deletions and languages. Discovery returns bounded samples; an empty or partial sample does not prove the target is empty. Ask for the exact affected rows before authorizing the change.
3. **Choose and approve the engine.** Review the target, requested engine, authorization duration and CTS transport through the [[Customizing Guard|Permissions#customizing-guard]]. Include any GUI transaction permissions needed by the chosen workflow.
4. **Apply and verify.** Ask the agent to read the affected records back from SAP and confirm the intended values, deleted-row absence and applicable transport recording. Then perform the agreed application-level check. A completed script or activation alone does not establish the business result.

For example:

> Find the maintenance activity for this setting in our development client. Show the exact keys and proposed values, explain whether BC Set or GUI maintenance is appropriate, and confirm the needed checks and permissions before applying changes.

## Governance

See [[Customizing Guard permissions and transport approval|Permissions#customizing-guard]] for the dashboard workflow. Approvals identify the actual target and engine; **All Engines (GUI & BC Set)** is available when you intend to allow both. Broader engine approval does not enable an unavailable organization feature or bypass SAP authorization.

Review the proposed transport before approving, even when an existing modifiable assignment is preselected. Client-specific customizing requests must belong to the intended target client. When a bound request/task or its parent is released, access needs renewed review with an appropriate open destination; see [[transport-release invalidation|Permissions#cts-transport-request-release-auto-invalidation]].

Use an eligible change-enabled connection and your landscape's transport process. Native SAP permissions and applicable client/cross-client checks remain in force. A target with row-level restrictions can require native maintenance so those checks are respected.

## Texts and view clusters

- **Language-dependent descriptions:** a description visible beside a table row may need a concrete maintenance view before it can be changed. Ask the agent to verify the writable target and supported fields before approval; preserve the requested text change when choosing another view or a manual handover.
- **View clusters:** GUI maintenance supports the verified root or an immediate child under one selected parent. Deeper paths, ambiguous parent keys and cluster-level translations are outside that workflow. Use a verified concrete SM30 view for supported translation maintenance.
- **Other customizing transactions:** when an activity needs a proprietary transaction outside the supported SM30/SM34 workflows, ask for the exact manual steps in SAP.

## History, recovery and uncertain outcomes

Before the first productive change, maintenance reads the affected existing rows and records a baseline in local version history when available. Review **Versioning** and current SAP rows before restoring earlier data. A customizing restore changes live rows and requires the applicable permissions and transport; select the exact records and parent context.

If a save or activation times out, keep the technical result and ask the agent to reconcile current rows, language texts and transport recording before another attempt. Cleanup can fail after the data change completed. A missing reply, cleanup error or unavailable readback is not evidence that nothing changed, and an automatic retry can repeat a completed operation.

Detailed agent invocation, target metadata and ownership/recovery procedures are supplied by the installed skill. See [[Customizing discovery tools|Explorative-Tools#available-mcp-tools]] for discovery tools and [[Permissions#customizing-guard]] for customizing approval controls.
