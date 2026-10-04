# SAP-Bridge Extensibility & Customization

The `sap-dev` AI Skill supports dynamic, on-demand extensibility to customize how SAP objects are processed, parsed, and pushed to the backend, or to execute custom backend logic without modifying Go daemon source code.

---

## 1. When to Choose What (Decision Tree)

```mermaid
flowchart TD
    Start["New SAP Capability or Object Needed"] --> Decision{"Standard ADT REST Endpoint Exists?"}
    
    Decision -- "YES" --> Pillar1["Pillar 1: Dynamic ADT Object Type Config<br/><b>Tool:</b> <code>sap_manage_object_type_config</code><br/>• No ABAP coding, SQLite-persisted<br/>• URI templates & regex matching<br/>• Full ADT Lock, Versioning & Push lifecycle"]
    
    Decision -- "NO" --> Decision2{"Where does the logic run?"}
    Decision2 -- "Custom Object Type" --> Pillar2["Pillar 2: Backend ABAP Object Handler<br/><b>Class:</b> Subclass of <code>ZCL_SAP_DEV_OBJECT_HDLR</code><br/>• Custom database manipulation & CTS logic<br/>• Dynamic discovery via <code>SEOMETAREL</code>"]
    Decision2 -- "Custom RPC / Scratchpad" --> Pillar3["Pillar 3: In-Kernel ABAP RPC Extensions<br/><b>Class:</b> <code>ZCL_SAP_DEV_RPC_EXT</code><br/>• <code>sap_execute_ext_method</code><br/>• Method-level AST Guarding & Dual-Purpose Scratchpad"]
```

| Extensibility Pillar | Trigger / Tool | Primary Purpose | Implementation Location |
| :--- | :--- | :--- | :--- |
| **1. Dynamic ADT Object Types** | `sap_manage_object_type_config` | Add ADT endpoints for unmapped SAP object types | SQLite DB (`sap_custom_object_types`) |
| **2. ABAP Backend Handlers** | `ZCL_SAP_DEV_OBJECT_HDLR` | Custom backend push/fetch/metadata logic for non-ADT objects | ABAP class inheriting from `ZCL_SAP_DEV_OBJECT_HDLR` |
| **3. In-Kernel ABAP Extensions** | `sap_execute_ext_method` | Exploratory logic, data repairs, and custom RPC methods | `ZCL_SAP_DEV_RPC_EXT` (e.g. `EXECUTE_SCRATCHPAD`) |

---

## 2. Dynamic ADT Object Type Configuration (`sap_manage_object_type_config`)

When you need to work with an SAP object type that has an ADT REST endpoint but is not built into the bridge binary:

```json
sap_manage_object_type_config(
  action: "create",
  object_type: "SFIR",
  adt_type: "SFIR/S",
  extension: ".xml",
  use_full_xml: true,
  creation_parent: "/sap/bc/adt/sfir",
  creation_content_type: "application/vnd.sap.adt.sfir.v1+xml",
  adt_templates: [
    {
      "pattern": "^.*$",
      "template": "discovery:http://www.sap.com/adt/categories/sfir:/sap/bc/adt/sfir/$0"
    }
  ]
)
```

- **Zero-Code Lifecycle**: `sap_fetch` and `sap_push` immediately use these templates for lock, fetch, push, and unlock operations without restarting the daemon or modifying Go source.
- **Persistence**: Configuration is persisted locally in the workspace SQLite database (`sap_custom_object_types`).
- **Management Actions**: Supports `create`, `update`, `delete`, and `list`.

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

2. **Runtime Discovery**: The central RPC dispatcher `ZCL_SAP_DEV_RPC` automatically detects all active subclasses via `SEOMETAREL` at runtime. No bridge proxy recompilation or SICF reconfiguration is needed.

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
- **Method-Level AST Guarding**: The Go Bridge extracts *only* the specific `METHOD <name> ... ENDMETHOD` block, generates localized method diffs and SHA-256 fingerprints, and requires user approval in the Web UI **Execution Guard** before execution.
- **Enterprise Transportability (`DEV` → `QAS` → `PRD`)**: Operational data repairs and reconciliation scripts staged in `ZCL_SAP_DEV_RPC_EXT` are captured in CTS transport requests, code-reviewed, and transported cleanly through the landscape.
- **Zero Dictionary Clutter**: Eliminates the need for throwaway `IF_OO_ADT_CLASSRUN` classes that bypass security checks and clutter the system dictionary.