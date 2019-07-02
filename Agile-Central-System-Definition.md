In Agile Central, a system can be as large as an entire workspace or as small as a single project. 
In Agile Central, a system can be defined as a project hierarchy by setting the project and project scope down = true.  

An Agile Central system represents a scope for a particular set of integration workflows.  

An Agile Central system may have multiple integration workflows associated with it.  A system should only have one  integration workflow per object and direction. 

### Agile Central System Parameters _(to be entered into the `ac_system` table)_
* **`name`**
  _an arbitrary name to identify the system with.  This is only for user identification and is not used as a key_
* **`webhook_id`**
  _A string that is appended to the end of an incoming agile central webhook to help Live API Creator determine which system to route the incoming data to.  For example, an agile central webhook endpoint for a system may be defined as http://myDomain.elasticbeanstalk.com/http/default/caagc/widgetorg.  In this case, the **`webhook_id`** for the system would be equal to_ `widgetorg`  
* **`username`**
  _Agile Central username for the integration user, this should be the same user whos API Key is used for authentication.  This user must have privileges to create, edit and delete object types included in the integration workflow._ 
> NOTE that any changes made by this user will be ignored by the integration, so this account should not be used by anyone else in the organization. 
* **`api_key`**
  _api key_
* **`url`** 
  _url for the agile central webservices API, including http protocol (e.g. https://rally1.rallydev.com/slm/webservice/v2.0)_
* **`workspace`** 
  _workspace ObjectUUID for the workspace that items will be synced from. See [finding ObjectUUID for an object](#finding-objectuuid-for-an-object) below for how to find the ObjectUUID for a workspace._

### Creating Webhooks 

Webhooks can only be created through the API at this endpoint: https://rally1.rallydev.com/apps/pigeon/api/v2

Webhooks documentation for Agile Central is here: https://rally1.rallydev.com/apps/pigeon/docs/webhooks

To create a webhook for use with the integration:


### Field Def Attributes
Fields that are not straight text or number fields may need additional configuration in the `ac_field_def` table.  A default configuration is built into a rule on the `ac_field_def` table.  Depending on the requirements or integration mappings defined for the field, the attributes may need to be tweaked.    

Attributes automatically set on the `ac_field_def` are: 
* `name`
* `id`
* `attribute_type`

These are pulled from the field definition in Jira (can be found at `<jira server>/rest/api/2/field`)

For more complex attribute types, the following fields are automatically set on the jira_field_def table to indicate how to get to the user friendly value of a field and the system value of a field.  

In Jira, some fields (Project, for example) cannot be updated using their user values and require a key or an id to be updated.  

Other fields (fields with a schema_type = option) need a specific object format in order to update the rest interface.  

In these cases, the integration makes use of the following fields on the jira_field_def table: 

* `user_attribute` - The value that is used when mapping to another system - typically the user friendly value 
* `system_attribute` - The value that is used when updating (or querying) the jira system.  

Default Assignments of user_attribute and system_attributes are set for the fields below: 

|id          | user_attribute                | system_attribute | attribute_type_def |
|------------|-------------------------------|------------------|--------------------|
|Project     | Name                  | _ref              | Project|
|Parent    | Name | _ref | HierarchicalRequirement or PortfolioItem<sup>1</sup>|
|State        |Name | _ref |State|
|PreliminaryEstimate | Name |_ref ||
|Owner | Name | _ref |User|
|PortfolioItem|ObjectUUID|_ref|PortfolioItem|

<sup>1</sup> Attribute Type def depends on the object type for the field<br/>
> Note that even though Iteration and Release are reference fields, they are not set by default because they are handled separately through the integration since they are mapped 1:1 with projects.

### Finding ObjectUUID for an Object

Eventually, the hope is that the integration will automate the retrieval of the ObjectUUID when provided a name.  However, until that happens, the ObjectUUID for workspaces or projects will need to be retrieved manually. 

To manually retrieve an ObjectUUID for an object, the WSAPI docs can be used to find the ObjectUUID with the following steps: 
1.  Goto the WSAPI documentation here (you must be logged into Agile Central):  [https://rally1.rallydev.com/slm/doc/webservice/](https://rally1.rallydev.com/slm/doc/webservice/) 
2.  On the left hand side, find the object type that you are looking to find the ObjectUUID for (e.g. Workspace, Project) and click on the link.  
3.  In the right frame, the object type window will show up.  In the query box enter a query for the object that you are looking for (e.g. `(Name = "MyProjectName")` ) and select "Beautified JSON output" : 
![](https://github.com/RallyTechServices/lac-integrations/blob/master/images/wsapi.png)
4.  In the results window, the _refObjectUUID represents the ObjectUUID.    
![](https://github.com/RallyTechServices/lac-integrations/blob/master/images/results.png)
> Note that if you need to get the ObjectUUID for a workspace that is not the workspace that the WSAPI documentation is targeted to (see the upper left corner of the left column), then you will need to get the list of workspaces from the Subscription object.  


  



