### Pre-requisites (first time only)
* Ensure java version is > 1.8 
* Copy appropriate jdbc driver into the ${CATALINA_HOME}\lib directory
* Copy any additional java libraries into the ${CATALINA_HOME}\lib directory 
* MySQL database is setup and configured 

#### 1. Run the database script (if updates to be made)
* ssh to jump server:  `ssh V123456@jump.server.ip.address`
* ssh to LAC server:  `ssh username@lac.server.ip.address`
* start mysql:  `mysql -u root -p` (enter password on prompt)
* change to the rally_warehouse database:  `use rally_warehouse;`
* run the sql commands in the update script

#### 2.  Copy the war file to the LAC Server 
* copy war file to jump server:  scp ~/warfiles/mywarfile.war V123456@jump.server.ip.address:mywarfile.war
* ssh to jump server:  `ssh V123456@jump.server.ip.address`
* copy war file to LAC server:  scp ~/mywarfile.war username@lac.server.ip.address:mywarfile.war
* ssh to LAC server:  `ssh username@lac.server.ip.address`

#### 3. Copy the war file into the ROOT
* rename current ROOT.war
* remove ROOT dir 
* sudo copy war file into ${CATALINA_HOME}\webapps directory
* rename copied war file to ROOT.war 

#### 4.  Restart the tomcat server 
* `sudo sh ${CATALINA_HOME}\bin\shutdown.sh`
* `sudo sh ${CATALINA_HOME}\bin\startup.sh `


