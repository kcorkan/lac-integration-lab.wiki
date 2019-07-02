In JIRA, status names can be customized to be different than their representation (e.g. To Do, In Progress, etc).  

This can become cumbersome for integration configuration.  Using statusCategory may be an approach to simplify mapping and allow users to customize their status names without affecting integration mapping.  

In Jira, the status field contains the following payload: 

```
"status": {
    "id": 1,
    "name": "my Custom Name",
    "statusCategory": {
        "self": ...,
        "id": 2,
        "key": "new",
        "name": "To Do"
    }
}
```

When mapping status using *statusCategory* instead of name, the following should be the field_def record for status in Jira: 

|schema_type | user_attribute                | system_attribute |
|------------|-------------------------------|------------------|
|status     | statusCategory.name                  | id              |
