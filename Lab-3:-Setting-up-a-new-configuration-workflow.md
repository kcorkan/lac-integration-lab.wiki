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
