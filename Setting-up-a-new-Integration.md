## High-level Setup Steps

1. [**Setup a system**](#step-1-system-setup) for each API in the planned integration workflow
2. Add a [**workflow setup**](#step-2-workflow-setup) for each direction and object type in the integration workflow
3. Add [**workflow fields**](#step-3-workflow-field-setup) to each configuration object
4. [**Add mappings**](#step-4-add-mappings) for each configuration object field where needed  <br/>
_**Manual Steps (to be automated)**_
5.  [**Add sync configurations**](#step-5-add-sync-configurations) for each API in the integration workflow
6.  [**Associate the sync config with the fields**](#step-6-associate-the-sync-config-with-the-fields) 
7.  [**Create Webhooks**](#step-7-create-webhooks) if supported by the system API.  
8.  [**Verify field def attributes**](#step-8-verify-field-def-attributes) are set correctly for each API 

### Step 1: System Setup
A system is defined as a scope for an integration.  System parameters are setup within the relevant API and differ by API type. <br>
[Setting up a JIRA System](https://gitlab.com/kcorkan/lac-integrations/wikis/Jira-System-Definition)<br> 
[Setting up an Agile Central System](https://gitlab.com/kcorkan/lac-integrations/wikis/Agile-Central-System-Definition)<br> 

### Step 2: Workflow Setup
For each object type and direction in an integration workflow, setup the configuration in the `cfg_obj` table.  Each configuration has:
* `name`, an arbitrary user friendly identifier for the workflow
* `source_system_ident`, the API specific system identifier from which a change is initiated
* `target_system_ident`, the API specific system identifier that a change is propagated to
* `source object type`, the API specific object type from which a change is initiated
* `target object type`, the API specific object type that a change is propagated to 
* `active`, a flag to indicate whether or not an integration workflow is active.  If greater than 0, the workflow is considered active.
* `last run` (system populated) this represents the last time the workflow synchronization was run successfully

### Step 3: Workflow Field Setup 
For each workflow, setup the fields that will be synced with that workflow.
* `source_field`, the field from the source object type that will be propagated to the reaction.  If this is null, then a default value can be copied into the target field.
* `target_field`, the field in the target object that data will be propagated to.
* `default_value`, the value that will be put into the target field if there is no source value mapped or specified.  
* `transform_fn`, the transform function to apply to the object to get the field value.  See transforms for more information.  
* `on_create`, default true, if true, then this field will be propagated on create from the source object to the target object.  If on_create isn't true for any fields in a workflow, then an object of source object type created in the source system will not be created in the target system.  The object will only be updated if it already exists in the target system.  
* `on_update`, default true, if true, then this field will be propagated on an update from the source to the target object.

### Step 4: Add Mappings
* (Optional) For fields where you will be mapping one value to another, add mappings. If a value in the source represents the same value in the target, then a mapping is not needed.  
* If you have mappings AND a default_value defined, then the target_value will map to the default value if there is no mapping for the source_value.  
* If you do not have mappings, but have a default_value defined, then the default_value will only be applied if the source_value is empty.  Otherwise, the source_value will become the target_value.  

### Step 5: Add Sync Configurations 
For each workflow configuration in step 2 above, add a sync configuration for each source system.  Note this only needs to be done for the source systems in the workflow.  This tells the API which fields to pull from the API or webhook content when updating content from the system.  To do this:
* Go to the Source API's Data Explorer
* Navigate to the `<system>_sync_cfg` table
* Add a new record with the following fields:  
  * `name`, an arbitrary user friendly description of the sync configuration (e.g. Epics)
  * `object_type`, the source object type, as entered in the workflow configuration in step 2 
  * `system_ident`, the source system ident
  * `query`, if there is a specific query to filter items to sync (this will only apply to polling syncs, not webhooks as the webhook is controlled by the query set in the webhook definition).  This should apply to all configurations of the type for the system.  
  * `ordinal`, the order in which this sync configuration should be run.  This applies to polling only (e.g. iterations should be fetched before user stories).  
  * `last_run`, the time that the polling should start from (e.g. start syncing items that have been updated since Friday at noon).  _**Note for polling systems, if this isn't set, then the polling will not start.**_  

### Step 6: Associate the sync config with the fields
Once the sync configuration is setup, associate the appropriate field definitions with the sync configurations: 
* Go to the sync configuration record and highlight it in the data explorer.  In the child grid on the lower right of the data explorer, insert a new record into the **<system>_sync_cfg_fld** table.
* Double-click on the new record in the **<system>_sync_cfg_fld** table and a dialog of field definitions will popup.  For each field in the sync_cfg, select the field for the object_type defined in the parent **<system>_sync_cfg** record.  

### Step 7: Create Webhooks
If the system API supports webhooks, create them for the data that you would like to have synced for that system.  Instructions for creating webhooks are system specific.  Please refer to instructions in the relevant system documentation.  
[Setting up a JIRA Webhooks](https://github.com/RallyTechServices/lac-integrations/wiki/Jira-System-Definition#creating-webhooks)<br> 
[Setting up an Agile Central Webhooks](https://github.com/RallyTechServices/lac-integrations/wiki/Agile-Central-System-Definition#creating-webhooks)<br> 

### Step 8: Verify Field Def Attributes
Additional settings on field def attributes are system specific.  The integration should provide default values for these, but if the mappings desired are different, then the attributes may need to be adjusted.  Please refer to the system specific setup documentation for more details.  
[Jira Field Def Attributes](https://gitlab.com/kcorkan/lac-integrations/wikis/Jira-System-Definition#field-def-attributes)<br> 
[Agile Central Field Def Attributes](https://gitlab.com/kcorkan/lac-integrations/wikis/Agile-Central-System-Definition#field-def-attributes)<br> 