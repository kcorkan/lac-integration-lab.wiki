# Prerequisites

# Setup the Jira Config Object in the Orchestrator
* Navigate to the Orchestrator API
* Navigate to the Data Explorer
* From the entity drop down, select `cfg_obj`
* Click Insert to insert a new record
* In the right window, select the appropriate parameters:
  * Select the source and target API definitions (source = Jira (2), target = Rally (1))
  * Enter the source and target object types 
      - Source_object_type = Story
      - target_object_type = HierarchicalRequirement
  * Set Active = 1
  * Enter the source system_ident
  * Enter the target system_ident
* Save the record.

## Add the fields that will be synced
* In the same window where the cfg_obj record was saved, click on the Cfg Obj Fld in the child panel in the lower right
* Click Insert and enter the following records into the cfg_obj_fld table

|source_value|target_value|default_value|transformFn|on_create|on_update|
|------------|------------|-------------|---------|---------|----|
|Summary        |Name     |            | |1        |1        |
|Project            |Project     |         | |1        |1        |
|Epic Link        |PortfolioItem  |    |transformXRef         |1        |1        |

* Save the record
* This may take some time as there is a rule on the cfg_obj_field table to go to each API and call a function called validateField to verify that the field exists in the system and add that field to the field_def table for the system and type.  
* Goto the field_def table and see the fields added for each of the systems

# Update the sync config for the source (Jira in this case)
* Get the Jira sync_config payload from the [jira_sync_cfg_payload gist here](https://gist.githubusercontent.com/kcorkan/c84a925234d58f2bcde18e5f9d6d3cb2/raw/df4c51c293d884395b5859885460ec8522e3d623/jira_sync_cfg_payload.json)
* Update the jira_field_def_ident identifiers
* Update the jira_sync_cfg parameters
* Navigate to the REST lab in the Jira API
* Post to the syncConfig resource in the Jira API 

# Post Jira Webhook
* Get the webhook content from here: [jira webhook](https://gist.githubusercontent.com/kcorkan/540ef8a42f78434a1bffa17a55b0e52b/raw/561690f875d3899193cc68994bdf2462092e60e6/jira_webhook.json)
* Paste into the REST Lab
* Update the Epic Link field to match the Epic in Jira (key)
* POST to the webhook endpoint
* Login to Rally and see the story
