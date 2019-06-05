# Prerequisites
Labs 1 must be completed before this.  

# Update the sync configs
* Get the rally sync_config payload from [this rally_sync_cfg_payload.json gist](https://gist.githubusercontent.com/kcorkan/30d10a3585804aec0107c3fc0d7e8cf5/raw/2cad9c422e549be07ebe7e3e3776c978206a19c1/rally_sync_cfg_payload.json)
* Update the system_ident
* update the field_def_ident
* Navigate to the REST lab in the Agile Central API
* Post the updated JSON to the syncConfig resource

# Create a feature
* Login to Rally
* In the menu, navigate to Portfolio > Portfolio Item
* Click on Add New button 
* In the New Feature box, enter a name that is memorable for you 
* Click Add 
* Observe the catalyst in the Orchestrator and the Reaction with a status of 0
* Goto the runReactionBatch resource in the Orchestrator and click the TEST button 
* Login to Jira
* Refresh the Issues to see the new feature
