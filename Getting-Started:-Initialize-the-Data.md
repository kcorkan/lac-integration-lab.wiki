# Initialize the API Data
Before systems can be setup, we must define the APIs that will be used in the integration.  
This definition is in the api_def table of the database.  

To view goto Orchestrator API and click on the Data Explorer
In the data explorer, choose the `mys:api_def` entity 

Because the lab is focused on the integration between Rally and Jira, there are 2 API definitions: 
1.  Rally
2.  Jira 

Each API definition has the following fields: 
* **ident** - an auto-assigned identifier for the api_def record.  This will be used throughout the APIs to reference the API 
* **name** - a short description of the API - this is only for descriptive purposes
* **url_name** - the url fragment of the API as defined in Live API Creator.  
* **api_auth_key** - an authentication token key that can be used by other APIs to access the api.  This can be found in the Auth Tokens section of the relevant API.  The Auth Token Value of the admin key is generally what is used here, but any defined auth token with the appropriate permissions for the API and database can be used here.  

Note that if you are adding another API type to the integration (e.g. GitHub), then a new record should be created in this table with the appropriate information.  