## Prerequisites
 You are running the Live API Creator server locally

## Install the API
1.  Stop the Live API Creator server
2.  Clone the repository into a local repository outside of the Live API Creator Server folder structure
```
  git clone https://github.com/kcorkan/lac-integration-lab.git
```
3.  Change directory to the cloned git repository
4.  Copy the Integration Derby database into the Live API Creator Server folder either using windows explorer or command line:
    ```
    cp -f ./UserFiles/IntegrationDB <Live API Creator Folder>/CALiveAPICreator/IntegrationDB
    ```
5.  Copy the ./integration folder into the Live API Creator Server teamspaces folder:
   ```
   cp -f ./integration <Live API Creator Folder>/CALiveAPICreator/jetty.repository/teamspaces/integration
   ```
6. Copy the integration-utils.jar from the UserFiles folder into the Live API Creator Server libraries:
   ```
     cp -f ./UserFiles/integration-utils-1.0-SNAPSHOT-jar-with-dependencies.jar <Live API Creator Folder>/CALiveAPICreator/webapps/CALiveAPICreator/WEB-INF/lib
   ```
7. Start the Live API Creator Server
8. Logout of the Live API Creator Server (if logged in)
9. Login to the Live API Creator Server with the credentials:

![Alt Text](images/login.png)

10. When logged into Live API Creator, notice that you are in the integration teamspace and the following 3 APIs:
* Agile Central API
* Jira API
* Orchestrator API

![Alt Text](images/apis.png)

NOTE: Teamspaces is being used here to keep the integration APIs separate from other lab APIs during classroom instruction.  This may not be necessary for other scenarios.  
