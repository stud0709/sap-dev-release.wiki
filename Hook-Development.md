# Hook Development & Aspect Extensibility

The `sap-dev` AI Skill supports implicit extensibility through **Aspect Hooks**. 

An **Aspect** represents a specific metadata perspective, sub-component, or textual representation of an SAP development object (such as short description texts or translation keys) that is fetched or deployed separately from the core object source code. By extracting these properties as scoped structured files, agents can edit them cleanly without downloading or editing the entire main object.

Hooks are project-local scripts (Python, Node.js, PowerShell, etc.) residing under the `hooks/` directory in your workspace. The standard showcase reference is the **`fugr-descriptions`** hook package (managing Function Module short texts), available in the repository `stud0709/sap-dev-release` under `./hooks/fugr-descriptions/`.

---

## 1. System Integration: How it Works

Unlike plugins which are called explicitly by the agent, hooks are **implicitly intercepted** by the `sap-bridge` daemon when standard tool handlers (`sap_fetch` or `sap_push`) are invoked for matching object types and aspects.

### Directory Structure
Hooks live by default under the `hooks/` directory at the root of your active workspace. 

> [!TIP]
> The hooks folder location is fully configurable via the `hooks_directory` workspace setting, which can be modified under the Extensibility tab of the Web Dashboard.
```text
your-workspace/
├── .sap_credentials.json       <-- Secured project vault (contains signing key)
├── hooks/
│   └── fugr-descriptions/     <-- Hook package directory
│       ├── sap-dev-plugin.json  <-- Hook metadata descriptor
│       ├── fetch.py             <-- Script called during sap_fetch
│       ├── push.py              # Script called during sap_push
│       └── .sap-dev.sig         # Cryptographic verification signature
└── src/
    └── NPL-001/
        └── fugr/
            └── z_my_group.descriptions.txt  <-- Staged aspect file
```

### Event Interception Mechanism
1. **Tool Interception**: The agent calls `sap_fetch` or `sap_push` for an aspect.
2. **Hook Matching**: The daemon reads each hook package's `sap-dev-plugin.json` to match the target object type and aspect.
3. **Execution**: The daemon launches the hook script (`fetch.py` or `push.py`) as a child process and pipes a JSON configuration block containing workspace metadata and active loopback tokens directly to the script's `stdin`.
4. **Processing & Callback**: The script executes, using the loopback endpoints (`/api/guarded/rpc`, `/api/guarded/sql`) to talk to SAP, and prints the final result block to `stdout` to be consumed by the daemon.

---

## 2. Secure Data Flow

The following sequence diagram outlines how the aspect fetch event flow routes through the hook script to stage custom aspects locally:

```mermaid
sequenceDiagram
    autonumber
    actor Agent as AI Agent
    participant Daemon as sap-bridge Daemon
    participant Hook as Hook Process (Python)
    participant SAP as SAP Backend

    Agent->>Daemon: Call sap_fetch (Aspect: descriptions)
    Note over Daemon: Match hook by aspects/can_handle<br/>Verify signature OR Developer Mode
    
    rect rgba(0, 150, 255, 0.05)
        Note over Daemon: Generate ephemeral SAP_BRIDGE_TOKEN
        Daemon->>Hook: Launch fetch.py (Pass context JSON on stdin)
        
        Hook->>Daemon: POST /api/guarded/sql (Request active descriptions)
        Daemon->>SAP: Query tables via active session
        SAP-->>Daemon: Return raw database rows
        Daemon-->>Hook: Return JSON rows
        
        Hook-->>Daemon: Exit (Write final structured content JSON to stdout)
    end
    
    Daemon-->>Agent: Stage result in workspace file
```

---

## 3. Extensibility Dashboard & Security

For details on enabling hooks, calculating HMAC-SHA256 signatures (`.sap-dev.sig`), and toggling Developer Mode, please refer to the high-level **[[Extensibility]]** portal page.


---

## 4. Hook Events & Lifecycle

The bridge daemon invokes hooks at specific lifecycle intervals during fetch and push operations. The hook script or package directory is named after the target event:

| Event Name | Invocation Point / Trigger | Expected Behavior / Purpose |
| :--- | :--- | :--- |
| `fetch` | Standard `sap_fetch` (aspect extraction) | Intercept fetch to return staged file content. |
| `push` | Standard `sap_push` (aspect deployment) | Intercept push to deploy edited files to SAP. |
| `pre_fetch` | Before daemon fetches raw object from SAP | Perform pre-fetch tasks (e.g. status checks, environment preparation). |
| `post_fetch` | After daemon successfully fetches raw object | Modify, format, or process fetched data before storing it. |
| `check_permission` | Before write operations start | Execute custom backend security or authorization rules. |
| `pre_push` | Before data is sent to the SAP backend | Validate, lint, or run static checks (e.g., custom linter or ATC). |
| `custom_transport` | During transport request selection | Resolve or generate transport request numbers dynamically. |
| `resolve-object` | Inside Object Guard evaluation | Rewrite/map custom sub-objects to their parent container objects. |

---

## 5. Sequential Step Chaining (Script Pipelines)

If your hook requires multiple steps (e.g., linting, then static validation, then pre-push compilation), you can organize it as a **script pipeline chain** instead of a single script:

1.  **Chaining Directory Structure**:
    Instead of creating a file named `<event_name>.<ext>` (like `pre_push.py`), create a **directory** named after the event:
    ```text
    hooks/my-hook-package/
    └── pre_push/
        ├── 01_lint.py
        └── 02_check_style.js
    ```
2.  **Sequential Execution**:
    The daemon automatically scans all files in the subdirectory, sorts them alphanumerically, and executes them in sequence.
3.  **Pipeline Data Flow**:
    ```mermaid
    graph LR
        input["Initial Input JSON"] --> s1["01_lint.py"]
        s1 -->|"stdout"| pipe["(Piped in memory)"]
        pipe -->|"stdin"| s2["02_check_style.js"]
        s2 --> output["Final Output JSON"]
    ```
    The final script in the chain must print the expected JSON result block matching the execution contract.


---

## 6. Reference Case Study: "FUGR Descriptions"

The **[FUGR Descriptions](https://github.com/stud0709/sap-dev-release/tree/main/hooks/fugr-descriptions)** hook serves as our standard reference implementation:
*   **Purpose**: Manages the short description texts of Function Modules within a Function Group (stored in standard SAP table `TFTIT`).
*   **Aspect Name**: `"descriptions"`
*   **Fetch Lifecycle**: Executes `fetch.py`, which queries `TFDIR` to locate the group's module list, extracts active descriptions from `TFTIT` via loopback SQL, and formats them into a local staged JSON text file.
*   **Push Lifecycle**: Executes `push.py`, which sends the edited JSON mapping to the custom `save_fugr_descriptions` RPC endpoint on `ZCL_SAP_DEV_RPC_EXT` to deploy the new texts.

---

## 7. Technical Specifications

For full JSON descriptors, input/output schemas, environment parameters, and code blocks, refer to the developer documentation:

👉 **[HOOK_GUIDE.md](https://github.com/stud0709/sap-dev-release/blob/main/.agents/skills/sap-dev/references/HOOK_GUIDE.md)** inside the skill references directory.
