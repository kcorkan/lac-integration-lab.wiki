When mapping status category instead of status name, some additional settings need to be added in order for Blocked status mapping to work if the blocked status is not represented in the status Category mappings.  

In order to implement blocked status name mapping when mapping Status Category, the following steps should be taken:
1.  Update the blocked_status field of the jira_system table to the exact string that represents the blocked name (e.g. BLOCKED)
2.  Add mappings for the blocked status for status category mapping in the **`cfg_obj_fld_map`** table:

|source_value|target_value|
|------------|------------|
|BLOCKED .   | In-Progress|

3.  Add mappings for the blocked field in **`cfg_obj_fld`** table:

|source_field|target_field|default_value|
|------------|------------|-------------|
|status|Blocked|false|

4.  Add mapping for the blocked field in the **`cfg_obj_fld_map`** table:

|source_value|target_value|
|------------|------------|
|BLOCKED .   | true|
               

