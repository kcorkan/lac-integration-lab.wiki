### Jira REST API
https://docs.atlassian.com/software/jira/docs/api/REST/7.12.0
`/rest/api/2`

To get a list of fields:
`/rest/api/2/field`


### Jira Agile 
https://docs.atlassian.com/jira-software/REST/7.0.4/

A sprint must be assigned to a board (rather than a project) 
A list of boards is here: 
`/agile/1.0/board`

To get all the sprints on a board: 
`/agile/1.0/board/{boardId}/sprint`


### Jira Portfolio

https://docs.atlassian.com/portfolio-for-jira-server/REST/2.13.0/teams/

For customers who have jira portfolio, access to a list of available teams is here:  
` /jira/rest/teams-api/1.0/team`

