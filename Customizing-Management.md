# Customizing Management

The SAP-Dev agent supports maintaining SAP Customizing (tables, views, view clusters) via a Dual Customizing Architecture.

## Dual Customizing Architecture

There are two distinct engines available for customizing maintenance, each suited for different use cases:

### 1. GUI Automation Engine (sap_maintain_customizing)
- **Preferred Method**: Best for standard SM30/SM34 dialogs.
- **How it works**: Drives full Dynpro PBO/PAI logic through the SAP GUI for Java.
- **Advantages**: Triggers native Table Maintenance Generator (TMG) user-exit events (Events 01-28), ensuring that all foreign-key enrichments, field derivations, and interactive validations are executed exactly as they would be for a human user.

### 2. BC Set Engine (sap_maintain_customizing_bcset)
- **Headless Method**: Executes via the SAP BC Set engine.
- **How it works**: Fast, strictly key-addressed, multi-language dictionary synchronization with native CTS transport recording (\E071K\).
- **Critical Constraint**: **SAP standard suppresses TMG user-exit events when activating BC Sets.** You must double-check data entries and perform post-validation when using this engine, as standard derivation rules will not run.

---

## 4-Phase Customizing Lifecycle

### Phase 1: Customizing Discovery
Use sap_search_customizing to discover SPRO hierarchy locations, search activities by keywords, or resolve reverse SPRO paths for tables/views.

### Phase 2: Explore Context & Fetch Records
Use sap_explore_customizing to retrieve complete DDIC table metadata, primary keys, check tables, domain fixed values, official IMG documentation, and existing sample records.

### Phase 3: Governance Authorization
Submit targets via sap_request_customizing_permissions. 
- Provide the preferred engine ("GUI_AUTOMATION", "BC_SET", or "BOTH").
- The user approves the request in the **SAP GUI Guard** tab of the Web Dashboard.
- **Engine Badges**: The dashboard displays engine badges (\GUI Automation\ vs a warning-orange \BC Set\ badge with a tooltip alerting to TMG event suppression).

### Phase 4: Execution
Execute the change using either sap_maintain_customizing or sap_maintain_customizing_bcset.
- **Automatic CTS Binding**: Approved CTS transport requests are automatically bound to the maintenance calls.
- **Rollback Backups**: Every mutating run automatically captures the previous table state and persists a rollback snapshot.