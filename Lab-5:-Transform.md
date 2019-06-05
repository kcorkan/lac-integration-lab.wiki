# Prerequisites

# Setup the Jira Config Object
* Get the rally sync_config payload from here
* Update the identifiers
* Post to the syncConfig resource

# Update the sync configs
* Get the Jira sync_config payload from here
* Update the identifiers
* Post to the syncConfig resource

# Post Jira Webhook
* Get the webhook content from here: [jira webhook](https://gist.githubusercontent.com/kcorkan/540ef8a42f78434a1bffa17a55b0e52b/raw/561690f875d3899193cc68994bdf2462092e60e6/jira_webhook.json)
* Paste into the REST Lab
* Update the Epic Link field to match the Epic in Jira (key)
* POST to the webhook endpoint
* Login to Rally and see the story
