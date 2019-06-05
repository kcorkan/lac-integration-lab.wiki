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
  * Enter the source system_ident
  * Enter the target system_ident
* Save the record.

## Add the fields that will be synced
* In the same window where the cfg_obj record was saved, click on the Cfg Obj Fld in the child panel in the lower right
* Click Insert and enter the following records into the cfg_obj_fld table

|source_value|target_value|default_value|on_create|on_update|
|------------|------------|-------------|---------|---------|
|Name        |Summary     |             |1        |1        |
|            |Project     |KC1          |1        |1        |
|Name        |Epic Name   |1            |1        |         |

* Save the record
* This may take some time as there is a rule on the cfg_obj_field table to go to each API and call a function called validateField to verify that the field exists in the system and add that field to the field_def table for the system and type.  
* Try entering a bogus field and you will get an error.
* Goto the field_def table and see the fields added for each of the systems
