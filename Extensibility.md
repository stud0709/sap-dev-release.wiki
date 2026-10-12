# SAP-Bridge Extensibility & Customization

The `sap-dev` AI Skill supports workspace-specific object mappings, ABAP object handlers, and guarded RPC extension methods. Inspect supported capabilities with `sap_get_supported_capabilities` before configuring a new workflow.

| MCP tool | Purpose |
| :--- | :--- |
| **`sap_execute_ext_method`** | Executes a public extension method in ZCL_SAP_DEV_RPC_EXT on the target SAP system with structured JSON parameter passing. Protected by zero-trust Execution Guard authorization. |

---

## 1. When to Choose What (Decision Tree)

```mermaid
flowchart TD
    Start["New SAP Capability or Object Needed"] --> Decision{"Standard ADT REST Endpoint Exists?"}
    
    Decision -- "YES" --> Pillar1["Pillar 1: ADT object variant config<br/><b>Tool:</b> <code>sap_manage_object_type_config</code><br/>• Verified native type and URI mapping<br/>• Fetch and push support checked per aspect"]
    
    Decision -- "NO" --> Decision2{"Where does the logic run?"}
    Decision2 -- "Custom Object Type" --> Pillar2["Pillar 2: Backend ABAP Object Handler<br/><b>Class:</b> Subclass of <code>ZCL_SAP_DEV_OBJECT_HDLR</code><br/>• Custom fetch and push aspects"]
    Decision2 -- "Custom RPC / Scratchpad" --> Pillar3["Pillar 3: ABAP RPC Extensions<br/><b>Class:</b> <code>ZCL_SAP_DEV_RPC_EXT</code><br/>• <code>sap_execute_ext_method</code><br/>• Execution Guard approval"]
```

| Extensibility Pillar | Trigger / Tool | Primary Purpose | Implementation Location |
| :--- | :--- | :--- | :--- |
| **1. ADT Object Variants** | `sap_manage_object_type_config` | Configure verified repository and native ADT mappings | Workspace configuration |
| **2. ABAP Backend Handlers** | `ZCL_SAP_DEV_OBJECT_HDLR` | Custom backend push/fetch/metadata logic for non-ADT objects | ABAP class inheriting from `ZCL_SAP_DEV_OBJECT_HDLR` |
| **3. In-Kernel ABAP Extensions** | `sap_execute_ext_method` | Exploratory logic, data repairs, and custom RPC methods | `ZCL_SAP_DEV_RPC_EXT` (e.g. `EXECUTE_SCRATCHPAD`) |

---

## 2. Dynamic ADT Object Type Configuration (`sap_manage_object_type_config`)

List the workspace's current native variants and migration conflicts first. Use an exact `repository_type` and `adt_type` for a native variant:

```json
{
  "workspace_dir": "C:/work/sap-project",
  "action": "create",
  "repository_type": "TABL",
  "adt_type": "TABL/DS",
  "extension": ".xml",
  "sub_type": "structures"
}
```

- **Management actions**: `list`, `read`, `create`, `update`, and `delete` manage canonical entries. `inspect_legacy`, `repair`, and `dismiss_conflict` handle migrated conflicts shown by `list`.
- **Native support**: Verify the exact type and required aspects on the target system. URI mappings operate only within supported object workflows; a mapping does not itself add backend fetch, push, lock, or versioning support.
- **Discovery**: Prefer the target system's ADT discovery information for creation collections and MIME types. Leave `creation_parent` and `creation_content_type` unset when discovery provides them.
- **Refresh**: Restart the bridge after template changes, then fetch the object again before writing.

---

## 3. Backend ABAP Handler Subclasses (`ZCL_SAP_DEV_OBJECT_HDLR`)

For object types without standard ADT REST endpoints that require custom backend extraction, serialization, or modification logic:

1. Create an ABAP class inheriting from `ZCL_SAP_DEV_OBJECT_HDLR`:
```abap
CLASS zcl_sap_dev_hdlr_custom DEFINITION
  PUBLIC
  INHERITING FROM zcl_sap_dev_object_hdlr
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    METHODS:
      supports_type REDEFINITION,
      fetch_aspect  REDEFINITION,
      push_aspect   REDEFINITION.
ENDCLASS.
```

2. Activate the subclass, then verify its supported aspects through `sap_fetch` and `sap_push` in a fresh backend context. Object Guard and transport approval still govern writes.

---

## 4. In-Kernel ABAP RPC Extensions (`ZCL_SAP_DEV_RPC_EXT`)

To execute exploratory logic, inspect live runtime structures, or perform transportable operational data repairs, `sap-bridge` provides in-kernel ABAP execution governed by the zero-trust **Execution Guard**:

```json
sap_execute_ext_method(
  workspace_dir: "<workspace_dir>",
  method_name: "EXECUTE_SCRATCHPAD",
  params: {
    "action": "ANALYZE_STOCK",
    "matnr": "MAT-100-01"
  },
  system_alias: "TD1-100"
)
```

### Dual-Purpose Scratchpad Pattern (`EXECUTE_SCRATCHPAD`)
To eliminate public class signature churn and provide a single canvas for exploratory code and operational data repair scripts:
1. `ZCL_SAP_DEV_RPC_EXT` exposes a permanent dispatcher `execute_scratchpad( iv_params )` in its public section.
2. The actual business logic is implemented inside the local class `lcl_scratchpad=>run( iv_params )` within `zcl_sap_dev_rpc_ext.clas.locals_imp.abap`.
3. Modify `lcl_scratchpad=>run` with your exploratory or data correction logic, push and activate `ZCL_SAP_DEV_RPC_EXT`, and invoke `sap_execute_ext_method(method_name="EXECUTE_SCRATCHPAD", params={...})`.
4. To fetch a boilerplate skeleton anytime, call `sap_get_creation_template(object_name="EXECUTE_SCRATCHPAD", object_type="SCRATCHPAD")`.

### Custom Public Extension Methods
For permanent reusable helper functions, declare new public methods in `ZCL_SAP_DEV_RPC_EXT` following the standard signature:
```abap
METHODS custom_action
  IMPORTING
    iv_params TYPE string OPTIONAL
  RETURNING
    VALUE(rv_result) TYPE string.
```
Generate boilerplates via `sap_get_creation_template(object_name="MY_ACTION", object_type="RPC_METHOD")`.

### Zero-Trust Governance & Transportability
- **Execution Guard**: Review and approve the intended method in the Web Dashboard before calling `sap_execute_ext_method`. Approval can be pinned to the activated code version.
- **Enterprise Transportability (`DEV` → `QAS` → `PRD`)**: Operational data repairs and reconciliation scripts staged in `ZCL_SAP_DEV_RPC_EXT` are captured in CTS transport requests, code-reviewed, and transported cleanly through the landscape.
- **Zero Dictionary Clutter**: Eliminates the need for throwaway `IF_OO_ADT_CLASSRUN` classes that bypass security checks and clutter the system dictionary.
