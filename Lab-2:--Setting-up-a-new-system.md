# Prerequisites
Lab 1: Getting Started has been completed.

# Setup the source system (Rally)
1.  Determine the Source System - for this exercise we'll go from Rally to Jira so the source system will be Rally
2.  Collect the following information:
    - Rally Webservice API Url (https://rally1.rallydev.com/slm/webservice/v2.0/)
    - Rally Username/Password (provided in class)
    - Workspace GUID (a6c63162-cbc5-4c01-9734-bd7388be9746)
3.  Navigate to the Agile Central API and go to the Data Explorer
4.  Select the `ac_system` entity
5.  Insert a new record and add the parameters from #2 into the fields - Assign a name to the source system
6.  Save the system
7.  Note the auto assigned ident.  This will be needed later as the **system_ident** for the source system

# Setup the target system (Jira)
1.  Collect the following information:
    - Jira Url (https://gritlogicllc.atlassian.net)
    - Jira Username and password (provided in class)
    - Jira webhookid - this is used to identify the system for the webhook
    - Jira Epic Link field - in the default cases this is "Epic Link"
    - Jira Epic Link Name - in the default cases this is "Epic Story Link"
2.  Navigate to the Jira API and go to the Data Explorer
3.  Select the `jira_system` entity
4.  Insert a new record and add the parameters from #2 into the fields - Assign a name to the target system
5.  Save the system
6.  Note the auto assigned ident.  This will be needed later as the **system_ident** for the target system
