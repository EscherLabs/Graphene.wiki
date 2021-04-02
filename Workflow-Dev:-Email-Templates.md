### Submission ID:
Unique ID of the workflow submission 
```
{{id}}
```
### Report URL:
Unique URL associated with this submission (to view in a web browser) 
```
{{report_url}} (This typically looks something like https://my.binghamtion.edu/workflows/report/12345)
```
### Form Data:
Data object of any field from the form.  (Note that this requires intimate knowledge of the form data and the form data structure.  For example, if there is a field in the form, at the root level called favorite_pizza_flavor, you would be able to access it as follows:
```
{{form.favorite_pizza_flavor}}
```
### Owner / Original Submitter User Information:
This is information about the original user who submitted this workflow submission.  (The Owner)
```
{{owner.first_name}}
{{owner.last_name}}
{{owner.email}}
{{owner.unique_id}} (User's BNumber)
{{#owner.is.actor}}Owner is the Actor{{/owner.is_actor}} (Truthy check to see if the owner is the person who took the most recent action on the workflow submission)
```
### Actor User Information:
This is information about the person who most recently took an action on this workflow submission.  (The Actor)
```
{{actor.first_name}}
{{actor.last_name}}
{{actor.email}}
{{actor.unique_id}} (Actor's BNumber)
```
### Action:
This is the most recent action which was taken on this workflow submission by the actor.
```
{{action.label}} (The human readable label associated with this action -- this is probably what you want in most situation)
{{action.name}} (The internal name associated with this action)
{{action.type}}
```
### Workflow Submission Status:
This is the current status of the workflow:
```
{{status}} (open/closed/new)
```
You may alternatively access the previous status of the workflow submission:
```
{{previous_status}} (open/closed/new)
```
If you want to conditionally display some text based on whether the workflow is currently open or closed (based on the current status), you may use either of the following:
```
{{#is.open}}The workflow is open{{/is.open}}
{{#is.closed}}The workflow is closed{{/is.closed}}
```
### Workflow Submission State:
State that the workflow is currently in (based on the state blocks in the workflow definition):
```
{{state}} 
```
State that the workflow just left (based on the state blocks in the workflow definition):
```
{{previous_state}} 
```
If you wish to conditionally display some information depending on whether the user is currently in the initial (starting) state, you may use the following:
```
{{#is.initial}}The workflow is in the initial state{{/is.initial}}
```
### General Information about the Workflow (not this particular submission):
```
{{workflow.name}}
{{workflow.description}}
{{workflow.instance.group_id}}
{{workflow.instance.slug}}
{{workflow.instance.name}}
{{workflow.version.id}}
{{workflow.version.summary}}
{{workflow.version.description}}
```
### Comment:
This is the most recent comment which was left by the user/actor when performing the most recent "action"
```
{{comment}}
```
You can also use standard mustache syntax to see if the actor left a comment at all
```
{{#comment}}The actor left a non-empty comment{{/comment}}
```
### Workflow Submission Actions
This will print out a comma separated list of all available actions in the current state
```
{{#actions}}{{.}}, {{/actions}}
```
If you want to conditionally display some information depending on whether there is at least one available action, you may use the following:
```
{{#is.actionable}}There's at least one action to take{{/is.actionable}}
```
### Current Assignment Information
You can access information about the current assignment for the workflow submission.  This one is a little bit tricky, however, as you need to be aware of whether the submission is currently assigned to an individual user or a group.  
```
{{assignment.id}} (currently assigned user_id or group_id)
{{assignment.type}} (user, group, internal)
```
If the assignment `type` is `user`, you may additionally access the following:
```
(Only available if the assignment type is user)
{{assignment.user.first_name}}
{{assignment.user.last_name}}
{{assignment.user.email}}
{{assignment.user.unique_id}}
```
If the assignment `type` is `group`, you may additionally access the following:
```
{{assignment.group.name}}
{{assignment.group.id}}
{{assignment.group.slug}}
```
If the assignment is of `type` `group`, you may also access information about each of the group members as well.  The following example iterates through all group members, and prints out their first name, last name, email address, and bnumber.
```
{{#assignment.group.members}}
  {{first_name}}
  {{last_name}}
  {{email}}
  {{unique_id}}
{{#assignment.group.members}}
```