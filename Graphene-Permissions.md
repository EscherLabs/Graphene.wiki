### Below are the various roles that a given user can have, and the permissions (actions) which they can perform as a result.

| Permission                       | Super Admin | Site Admin | Site Dev | App Dev | Group Content Admin | Group App Admin |
|----------------------------------|-------------|------------|----------|---------|---------------------|-----------------|
| Manage Sites                     | x           |            |          |         |                     |                 |
| Manage Site Admins               | x           |            |          |         |                     |                 |
| Manage All Site Groups           |             | x          |          |         |                     |                 |
| Manage All Site User Permissions |             | x          |          |         |                     |                 |
| Change Group Name / Slug         |             | x          |          |         |                     |                 |
| Update Site Settings             |             | x          |          |         |                     |                 |
| List All Apps                    |             | x          | x        |         |                     |                 |
| Create / Delete Apps             |             | x          | x        |         |                     |                 |
| Manage App Developers            |             | x          | x        | x****   |                     |                 |
| View All Apps                    |             | x          | x        |         |                     |                 |
| View Specific App                |             | x          | x        | x       |                     |                 |
| Update Specific App              |             |            |          | x       |                     |                 |
| Publish Specific App             |             |            |          | x       |                     |                 |
| Manage Group Admins              |             | x          |          |         | x*                  | x*              |
| Manage Group Members             |             | x          |          |         | x                   | x               |
| Manage Group Composites          |             | x          |          |         | x**                 | x**             |
| Manage Group Pages               |             | x          |          |         | x                   |                 |
| Manage Group Links               |             | x          |          |         | x                   |                 |
| Manage Group Images              |             | x          |          |         | x                   |                 |
| Update Group App Instances       |             | x          |          |         |                     | x               |
| Manage Group Tags                |             | x          |          |         |                     | x               |
| Manage Group Endpoints           |             | x          |          |         |                     | x               |
| Instantiate Group App Instance   |             | x          |          | x***    |                     | x***            |

<sub>* Can only replicate their own permissions for new admins.  (Content Admin cannot assign App Admin permissions to another user</sub><br>
<sub>** Can only create a composite group where the user is an admin of both the child and parent groups</sub><br>
<sub>*** Can only instantiate an app where user is an app developer and app admin of the specified group</sub><br>
<sub>**** Can only manage developers for apps that user is a developer of currently</sub><br>
