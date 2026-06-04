# Processing ATC Findings

This feature enables the agent to process ATC findings. Swarm mode is supported (agents are instructed to generate a unique ID)

## Import ATC Run

- Execute ATC run.
- Display Header data from the transaction menu
- Copy Run ID

![SAP ATC Findings Header](./images/ATC%20findings%20SAP.png)

- In sap-dev dashboard, go to "ATC Runs", click "Import"
- Select source system, enter Run ID to import

![Import](./images/ATC%20import.png)

- The findings will be imported and stored in the local database.

![ATC Run after import](./images/ATC%20run%20after%20import.png)

- Instruct the agent to process findings of ATC run `<job_id>`.
- You can track the progress using the "Findings" button

![ATC Progress](./images/ATC%20overview.png)

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| **`sap_atc_documentation`** | Allows the agent to dynamically fetch the fully parameterized HTML remediation documentation for a specific finding on the fly. |
| **`sap_atc_quick_fix`** | Evaluates available SAP ATC Automated Quick Fixes for a specific finding.<br>- Output: Returns a list of structural fix suggestions.<br>- Safety: This tool does NOT automatically apply the fixes to the backend; it only surfaces the remediation arrays. |
| **`sap_fetch_atc_queue`** | Allows the agent to poll OPEN warnings/errors from the offline database cache dynamically joining the extracted remediation texts. Automatically fetches and stages the associated ABAP source code to ./src/<system_id>/. Returns a queue list of findings. |
| **`sap_update_atc_status`** | Allows the agent to mark a known ATC finding as LOGIC_REWRITTEN, SUPPRESSED, STALE, REVIEW_REQUIRED or IN_PROGRESS offline. |