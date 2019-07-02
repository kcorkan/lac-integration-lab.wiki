A JIRA system represents a scope for a particular set of integration workflows.  

A JIRA system can be as large as an entire Jira Instance and as small as a jql query within a single JIRA project. 

A JIRA system may have multiple integration workflows associated with it.  A system should only have one  integration workflow per object and direction. 

### JIRA System Parameters _(to be entered into the `jira_system` table)_
* **`name`**
  _an arbitrary name to identify the system with.  This is only for user identification and is not used as a key_
* **`webhook_id`**
  _A string that is appended to the end of an incoming jira webhook to help Live API Creator determine which system to route the incoming data to.  For example, a jira webhook endpoint for a system may be defined as http://myDomain.elasticbeanstalk.com/http/default/jira/widgetorg.  In this case, the **`webhook_id`** for the system would be equal to_ `widgetorg`  
* **`username`**
  _JIRA username for the integration user, this is also the username used for authentication of the Jira system to make integration updates.  This user must have privileges to create, edit and delete object types included in the integration workflow._ 
> NOTE that any changes made by this user will be ignored by the integration, so this account should not be used by anyone else in the organization. 
* **`pwd`**
  _password for the provided username_
* **`url`** 
  _url for the jira host, including http protocol (e.g. https://myJira.myCloud.com)_
* **`Invalid Status`** 
  _The status in the jira system that represents an invalidated work item.  If on_delete is selected and this field is populated, then invalidated Jira work items will be deleted in Agile Central._
* **`Blocked Status`** 
  _The status in the jira system that represents a blocked work item._
* **`epic_link_field_name`** 
  _The name of the Epic Link field.  In default Jira instances this is likely Epic Link.  However, in instances that have Jira Portfolio Plugin, this may be named Feature Link.  Verify that what the field name is by going to the jira field definition rest api_
* **`epic_link_name`** 
  _In all Jira Instances this appears to default to `Epic-Story Link`, however this may change.  To see what this is, look at the issue link webhook and look at IssueLinkType.name field._



### Creating Webhooks 
System Administrator privileges are needed in Jira to create webhooks.  
A webhook is created for a system in the Integration.  The last fragment of the webhook url should be equal to the webhook_id for the system record.  

- In Jira, goto Jira Settings > System > Webhooks (may vary depending on Jira Version)
- In the webhooks panel, select **Create a Webhook** 
- Give the webhook a Name to identify it
- In the URL box, add the url.  The url will be the Live API Creator custom endpoint with the webhook_id from the system record.  
- Ensure the webhook is enabled
- In the query box, add a query to narrow down the number of webhooks sent to the end point.  This may include narrowing the criteria by Project, Project Category, User (not equal to integration user), Issue Type, or any other JQL query.  
- Select the events for firing the webhook.
- Do **NOT** choose to exclude the body of the webhook.  
- Click the **create** button
- Any events that match the criteria entered will send a webhook to the integration. 

> Note that Webhooks that are changed by the integration user (in the system table) will be ignored, regardless of whether or not they are sent.

### Wiki Fields
Fields that contain rich text are formatted using a style of wiki formatting in Jira, but Rally uses html formatting.  You can enable translation between the two by modifying the Schema Type of the field definition to be "wiki" instead of "string."  In these fields going forward, the system will set the user value to be html-formatted and the system value to be wiki-formatted.

### Field Def Attributes
Fields that are not straight text or number fields may need additional configuration in the field def.  A default configuration is built into a rule on the `jira_field_def` table.  Depending on the requirements or integration mappings defined for the field, the attributes may need to be tweaked.    

Attributes automatically set on the jira field def are: 
* `name`
* `id`
* `schema_type`

These are pulled from the field definition in Jira (can be found at `<jira server>/rest/api/2/field`)

For more complex attribute types, the following fields are automatically set on the jira_field_def table to indicate how to get to the user friendly value of a field and the system value of a field.  

In Jira, some fields (Project, for example) cannot be updated using their user values and require a key or an id to be updated.  

Other fields (fields with a schema_type = option) need a specific object format in order to update the rest interface.  

In these cases, the integration makes use of the following fields on the jira_field_def table: 

* `user_attribute` - The value that is used when mapping to another system - typically the user friendly value 
* `system_attribute` - The value that is used when updating (or querying) the jira system.  

Default Assignments of user_attribute and system_attributes are set for the fields below: 

|schema_type | user_attribute                | system_attribute |
|------------|-------------------------------|------------------|
|project     | name<sup>1</sup> or key                  | key              |
|priority    | name                          | id               |
|user        | displayName or emailAddress<sup>2</sup> | key              |
|issuetype   | name                          | id               |
|option      | value                         | value            |
|status      | name<sup>3</sup>                          | id |


<sup>1</sup> To map project by name, use the name field.<br/>
<sup>2</sup> What attribute is used depends on what attribute of the user is used in the mappings to other systems.  
<sup>3</sup> To map by status category, see [this post on mapping by statusCategory instead of name in Jira](https://github.com/RallyTechServices/lac-integrations/wiki/Jira---Mapping-statusCategory-instead-of-status).
