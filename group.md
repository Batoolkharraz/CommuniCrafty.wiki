# **Create Group for project**
https://communicrafty.onrender.com/Group/Group This endpoint is available for users and administrators to create project groups.
### Request Body
- name(String): The project name
- Description(String): description of the project
- createdby (String): ID for user who create the group
- List of members that contain:
- _id(String):id for the member
- email (String): Email address of the user you wish to add.
- task(String): The task assigned to the member.
- confirm (boolean): True if the user accepts the invitation to join the group
- taskstatus (boolean): whether the member has completed the task or not
### Response
- Status: 201
- Content-Type: application/json
-Project information that created:
- name(String): The project name
- Description(String): description of the project
- createdby (String): ID for user who create the group
- List of members that contain:
- email (String): Email address of the user you wish to add.
- task(String): The task assigned to the member.
- confirm (boolean): True if the user accepts the invitation to join the group
- taskstatus (boolean): whether the member has completed the task or not

# **Show Information Group**
https://communicrafty.onrender.com/Group/Groupinfo/65ecaa51920d5e973d76d50d <br>
https://communicrafty.onrender.com/Group/Groupinfo/:groupId
The endpoint retrieves information about a specific group.
The response of the request can be documented as a JSON schema as follows:
### Request Body
- taskstatus (boolean): whether the member has completed the task or not
### Response
- Status: 200
- Content-Type: application/json
-Project information:
- name(String): The project name
- Description(String): description of the project
- createdby (String): ID for user who create the group
- List of members that contain:
- email (String): Email address of the user you wish to add.
- task(String): The task assigned to the member.
- confirm (boolean): True if the user accepts the invitation to join the group
- taskstatus (boolean): whether the member has completed the task or not

# **Update task for user**
https://communicrafty.onrender.com/Group/updateinfo/65ecbc49079476d16c546436 <br>
https://communicrafty.onrender.com/Group/updateinfo/:groupId
This endpoint allows updating task for user by sending an HTTP PATCH request to the specified URL.
### Request Body
- task (string): The task to be updated.
- email (string): The email to be updated.

### Response
- Status: 200
- Content-Type: application/json

# **Delete user from the group**
https://communicrafty.onrender.com/Group/deleteusergroup/65ecbc49079476d16c546436 <br>
https://communicrafty.onrender.com/Group/deleteusergroup/:groupId
This endpoint sends an HTTP DELETE request to delete a user group with the specified ID. The request payload includes the email of the user to be removed from the group.
### Request Body
- email (string, required): The email of the user to be removed from the group.

### Response
- Status: 200
- Content-Type: application/json

# **Add User to Group**
https://communicrafty.onrender.com/Group/adduser/65f98712eb6870c359e88417 <br>
https://communicrafty.onrender.com/Group/adduser/:groupId
This endpoint allows you to add a user to a specific group.
### Request Body
- email (string, required): The email of the user to be added to the group.
- task (string, required): The task associated with the user.

### Response
- Status: 200
- Content-Type: application/json

## **Update group**
https://communicrafty.onrender.com/Group/updateinfo/65f98712eb6870c359e88417 <br>
https://communicrafty.onrender.com/Group/updateinfo/:groupId
This endpoint is used to update information for a specific group. The HTTP PATCH request is sent to the specified URL with the group ID in the path parameter. The request body should contain the updated project name in a JSON format.
### Request Body
- projectname (string, optional): The updated name of the project.
- Description(String, optional): description of the project

### Response
- Status: 200
- Content-Type: application/json


## **delete group**
https://communicrafty.onrender.com/Group/deletegroup/65ecaa51920d5e973d76d50d <br>
https://communicrafty.onrender.com/Group/deletegroup/:groupId
### Response
- Status: 200
- Content-Type: application/json

# Update the status of task
https://communicrafty.onrender.com/Group/taskstatus/65f98712eb6870c359e88417 <br>
https://communicrafty.onrender.com/Group/taskstatus/projectid
### Request Body
taskstatus(boolean):Task completed for the signed-in user.
### Response
- Status: 200
- Content-Type: application/json
