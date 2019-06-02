# Prerequisites
Labs 1 & 2 must be completed before this.  
A source system_ident and target system_ident is needed from Lab 2.  

# Setting up a new configuration workflow 
## Create the cfg_obj record
* Navigate to the Orchestrator API
* Navigate to the Data Explorer
* From the entity drop down, select `cfg_obj` 
* Click Insert to insert a new record 
* In the right window, select the appropriate parameters: 
* Select the source and target API definitions
* Enter the source and target object types (The Rally object type must be the TypePath for the type definition not display name)
* Set Active = 1
* Enter the source and target system_idents
* Save the record.

## Add the fields that will be synced 
* In the same window where the cfg_obj record was saved, click on the Cfg Obj Fld in the child panel in the lower right 
* Click Insert
* For the Source Field, enter the field name of the field in the source in Rally [Name]
* For the Target Field, enter the field name of the target field in Jira [Summary]
* For on_create enter 1 
* For on_update enter 1 
* Save the record. 
* This may take some time as there is a rule on the cfg_obj_field table to go to each API and call a function called validateField to verify that the field exists in the system and add that field to the field_def table for the system and type.  
* Try entering a bogus field and you will get an error. 

# Update the Sync Config in the SOURCE System Specific API 
* When the validateField was called for both APIs, the fields for the object type and system were added into the system specific field_def table.  
* For the source system, we need to associate those fields with a specific sync_cfg.  
* The sync_cfg tells the source system which system, object and fields the integration is interested in.  In the case of polling, this configuration is used to query the API.  
* In the case of using webhooks, this configuration is used to pick out the relevant portions of the webhook payload.  
* Navigate to the system specific API for the source system (Agile Central API) 
* Click on the Data Explorer
* Navigate to the Entity ac_sync_cfg 
* Click the insert button
* Add the following to the record:
* Descriptive Name
* Object Type (PortfolioItem/Feature)
* system_ident for the system (1)
* Query in Rally format (Project.Name = "My ART")
* And Ordinal - The ordinal sets the order in which the sync configurations run if polling.  If a particular item type is dependent on another item type, it should be run after the object type it is dependent on and thus have a higher ordinal.  
* Enter last run in ISO format.  This indicates how far back the system will look for items.  Everytime a sync is successfully run, this will be updated. 
* Save the sync_config 

# Associate fields with the sync_config
* Field defs were added when the cfg_obj was setup
* These field defs need to be associated with the sync config 
* Click on the sync_config 
* In the child window, select Insert to add a sync_cfg_fld record 
* In the empty record, double click on the ac_sync_cfg_fld to get a dialog that will allow you to choose a field.
* Select all the fields to sync for the object type and system.  
* Save the records.  
