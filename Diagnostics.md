# Diagnostics

Use SAP Bridge with your coding agent to investigate SAP errors, collect evidence and distinguish an application problem from a connection or tooling failure. You can work through a connected system or collect evidence yourself when the agent has no access.

## Choose the evidence you need

| Question | Useful evidence |
| --- | --- |
| Why did ABAP execution terminate? | A short dump from **ST22**, including the time, user, runtime error, source location and stack when available. |
| What error did the application record? | An **SLG1 application log**, with its object/subobject, time and technical message details. |
| What did a report or background process print? | The **spool request**, its identity and the relevant pages or output lines. |
| Which calls ran, and where was time spent? | A **SAT runtime trace**, or live [[Debugging]] when you need variables and interactive stepping. |
| Which database requests were made? | A focused **ST05 trace**, with statements, captured parameters and database-specific results. |
| Did a change reach the intended transport? | The CTS request/task, object assignment, locks and recorded table keys. |
| What did the agent or Bridge send? | The [[dashboard's MCP and HTTP logs|Dashboard-Diagnostics]]. |

Start by telling the agent the **origin system and client**, SAP user, action, approximate time with time zone, expected result and observed failure. Include identifiers such as the dump, application log, spool or transport request. Keep the original technical error alongside your description.

## Investigate a connected system

Confirm the intended Bridge instance, workspace and connection before asking for fresh evidence. A cached health display can help orient the investigation; ask the agent to run the connection test when live connectivity is in doubt. See [[Setup]] and [[Remote-session troubleshooting|Connecting-to-Remote-SAP-Sessions#troubleshooting]] for connection problems.

Ask for the narrowest useful investigation: a particular dump, a log within a time window, selected spool pages or one transport request. Access depends on the selected account's features, the connection and native SAP authorization. Readable evidence does not grant permission to change SAP data or execute a reproduction.

- **Short dumps:** some systems expose only a summary and a SAP GUI navigation target. Open that entry in **ST22** on the origin system when full details cannot be retrieved through the connection. A summary is still evidence, but is not a complete dump.
- **Application logs:** provide the known log identity or object/subobject, date, user and external reference. Ask for technical message identifiers as well as the displayed text. Check whether an empty result means no matching entries or an unavailable read.
- **Spools:** confirm the exact request and the pages/line range being reviewed. Metadata-only or partial retrieval does not establish what the complete output contains.
- **Transports:** identify the request/task and, if relevant, the particular object or table entry. Review its current state and assignments before deciding on another save or correction.

For a timed-out tunnel request, ask the agent to inspect the retained status/result of the **original operation**. This lookup does not repeat the action. Reconcile any uncertain change or execution before retrying it. Keep the connector available through native cleanup.

## Offline and disconnected systems

When only you can access the affected system, agree with the agent on a specific collection plan. Use your SAP authorization and your team's tracing process, especially on a shared or production system. Collect one bounded reproduction, then stop your trace and confirm it is no longer active even if reproduction fails.

Provide the origin system/client, SAP release, collection time, target user/action, trace settings and any limit or truncation notice with the exported evidence. A source copy from DEV or QA can help only when its relationship to the failing version is verified. Include the actual source/version from the origin system when authorized and available; identify uncertainty when it is not.

### SAT runtime analysis

Use **SAT** for ABAP call structure and timing. A call trace does not by itself reveal every application variable or explain why a branch was taken.

1. Open **SAT** and select a measurement variant appropriate to the agreed action. For a detailed call sequence, use **Aggregation: None**. Choose time/file bounds suitable for a short reproduction rather than applying a universal large-file setting.
2. Include the relevant processing blocks and database accesses. If RFC or update execution matters, use the supported measurement options and confirm which parts were actually captured.
3. Start the intended measurement, reproduce once, finish it and open the result's **Call Hierarchy** or relevant analysis view.
4. Use the export commands available in your SAP release/frontend. Supply a readable hierarchy or list where supported, retaining call order, nesting, locations and timings. Preserve the original measurement and any coverage/limit messages.

Export choices vary by frontend. If the result is a binary measurement the agent cannot read, ask which supported text export or selected display evidence is needed. See [SAP's measurement-variant documentation](https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/4a2f5b7fcfc4044fe10000000a421937.html).

### ST05 performance trace

Use **ST05** for database access and other supported performance-trace details. Agree the scope with the system owner when tracing could affect other work.

1. Select the required trace type and a narrow supported filter, such as the intended user. Record the relevant application server and test action.
2. Activate your agreed trace, reproduce the problem, then **Deactivate Trace** before displaying the result. Confirm deactivation if the reproduction is interrupted.
3. Export the detailed trace for statement sequence and captured values. A summarized SQL view is useful for aggregated performance questions; include which view you exported.
4. Return the selected time range, statements, available parameters/results and any incomplete-capture notice. Database trace return codes need their database/trace context; they are not automatically ABAP `sy-subrc` values.

See [SAP's tracing guidance](https://learning.sap.com/courses/technical-implementation-and-operation-i-of-sap-s-4hana-and-sap-business-suite/tracing-and-logging-in-the-sap-system). Use [[manual debugger-script collaboration|Debugging#manual-collaboration-without-a-live-connection]] when the investigation needs application variables that a performance trace does not capture.

### SLG1 application logs

1. Open **SLG1** on the affected system. Filter by the relevant object/subobject, time, user or external reference and select the matching log.
2. Open the message's **Technical information**, or add technical columns through the available layout controls. Retain the message type, class/ID, number and variables alongside its text.
3. Export the available log/message list and technical details. If your frontend omits those details from the export, include a separate authorized copy of the technical information.

Message identifiers help locate possible message sources; dynamically constructed messages or several callers can prevent a unique source match. See [SAP's Application Log user guidelines](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f63dd39a28bb4b90adbf9e608aff58ea/4e23ac220771417fe10000000a15822b.html).

### Transfer and review the collection

Put an authorized copy where the agent can actually read it; a path inside an inaccessible remote desktop is insufficient. Use an approved file-transfer method and keep the original measurement/export unchanged. A small text sample can establish the format before transferring a large capture.

Ask for observations, gaps and proposed next checks. Missing trace coverage or a source-version mismatch should remain explicit. Repeat collection only to resolve a specific uncertainty. Binary exports and compressed containers may need a format-specific reader or a different export; general decompression does not automatically decode an entire SAP trace or file format.

## Prepare evidence for sharing

Local working results, saved files and original diagnostics remain available for the authorized investigation. External publication uses separate sanitized copies. Ask for a diagnostic export or a sharing copy of selected text/files, then review its contents, attachments and screenshots before sending it. The [[dashboard guide|Dashboard-Diagnostics#share-evidence-with-your-agent-or-support]] explains the local log views and copying entries.

Include enough technical context to reproduce the problem while protecting credentials and unrelated customer information. Automatic sanitization helps, but does not replace your review, especially for old credentials, screenshots or unfamiliar export formats. A sanitization failure means the sharing copy is not ready; retain the original and resolve the reported problem.

## Report a sap-dev tooling problem

Use the product's reporting workflow for **sap-dev/Bridge defects** such as tool failures, crashes, protocol errors or connection problems. Customer SAP business logic and functional requirements belong in the customer's own development/support process.

1. Ask the agent to check for an existing tooling issue and prepare the title, reproduction, expected/actual behavior and relevant evidence.
2. Review the proposed report and attachments. Reports require sap-dev sign-in and include the verified organization and user identifiers automatically; sanitized customer details do not make the report anonymous.
3. Authorize publication to the configured tracker, or use an existing explicit authorization covering that reporting scope. The agent can also prepare a local draft when you are not ready to submit.
4. Check the returned issue link and attachment outcomes. Viewing the configured tracker may require repository access. If delivery is uncertain, inspect the existing issue before retrying; recover a missing attachment on that issue instead of creating a duplicate report.

## Available MCP tools

| MCP tool | Purpose |
| --- | --- |
| **`sap_bridge_status`** | Reports dashboard location, connection health and current access or change settings. |
| **`sap_ping`** | Checks connectivity to a configured SAP system. |
| **`sap_fetch_runtime_errors`** | Reads recent ABAP short dumps or detailed dump evidence. |
| **`sap_fetch_application_log`** | Retrieves SAP application logs selected by handle or filters. |
| **`sap_fetch_spool`** | Retrieves spool metadata and selected output lines. |
| **`sap_verify_transport`** | Checks transport status, tasks, object locks and recorded table keys. |
| **`sap_decompress_blob`** | Decompresses supported SAP compression streams; interpreting a containing file is a separate step. |
| **`sap_export_diagnostics`** | Creates a sanitized troubleshooting export from diagnostic logs and telemetry. |
| **`sap_sanitize`** | Creates a sanitized sharing copy while preserving the original. |
| **`sap_search_issues`** | Searches existing tooling reports before a new report is submitted. |
| **`sap_file_report`** | Submits an authorized sap-dev tooling report with optional attachments and verified organization/user attribution. |

Detailed tool parameters, local log queries, evidence ingestion and delivery/recovery procedures are supplied by the installed skill.
