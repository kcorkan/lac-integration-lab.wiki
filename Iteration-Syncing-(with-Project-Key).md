This is written to accommodate the issue where users were seeing multiple iterations on one board. While an iteration is assigned to a board, if stories in the backlog for that board are placed into another iteration that does not belong to that board, the iteration will also be visible on the board, even though it is not owned by that board. This caused the appearance of duplicate iterations on a Jira board, when they were iterations with the same name that belonged to different boards.

There are multiple parts to accommodating this issue:

#### War file changes required are (one time for all workflows): 
1.  Create a transform for syncing Iteration from Agile Central to Jira.  This transformation will append the project name to the iteration name (e.g. Iteration 1 Arcade Art) so that iterations are distinguisable from each other if they are displayed on the same board.  

2.  Create a generic transform for a regex replacement for translating Jira Sprint names back to Agile Central Iteration names.  Because Jira Sprints are not associated with Projects, but instead are associated with boards (that may be associated with multiple projects), it is difficult to determine the project name part of the iteration string, so those will need to be explicitly mapped.  

In this particular scenario, Jira limits sprint names to 30 characters, so we cannot use the entire project name plus the iteration name.  As a result, we have added the Jira Project Key as a custom field to the Agile Central Project (that the iteration originates from) and this will be used for both the Project > Board mapping and also for the concatenation of fields to build the ART specific iteration name for Jira.

#### Configuration steps for this new approach are (for each workflow using the new approach):
1.  In the cfg_obj settings for Iteration (from Agile Central > Jira) add the following row:

| source_field | target_field | transform_fn | default_value |
|--------------|--------------|--------------|---------------|
| Name   | name | transformMultiFieldConcat | {Project} - {Name}  |
|Project | Board|||

** it is very important to have the dash or some sort of delimiter here as this is what we will use to parse out the project key when syncing stories with iterations back over to jira.

2.  In the cfg_obj_fld table, add mappings for the Project above.  Since we need to use project key instead of project name, we will use the project key in the mapping. 

| source_value | target_value |
|--------------|--------------|
| WIM | WIM Board |
| SA | Some ART Board |
...

3.  In the cfg_obj settings for Story (from Jira > Agile Central) add the following row: 

| source_field | target_field | transform_fn | 
| -------------|--------------|--------------|
| Sprint      | Iteration   |  _null_ |

4.  In the cfg_obj_mapping table for the above row (#2), add the following rows:

| source_value | target_value |
|--------------|--------------|
| ``.*- (.*)``| $1 |

This mapping uses the regular expression grouping function to extract a part of the source value that meets the criteria and then replace the source value with that group.  $1 represents the 1-based group index of the group in the parenthesis.  

Also, note the use of the delimiter to separate everything from before the dash (delimiter used above) and the iteration name after the dash.

See Transformations page for more details about the above transformations. 

5.  In the ac_field_def table, confirm that the field def for the affected system and object type contains the custom field for the Jira Project Key that is to be used in the iteration name and the mapping.  

6.  In Agile Central, confirm that all projects that you expect to map iterations from have a valid Jira Project Key associated with them.  

|