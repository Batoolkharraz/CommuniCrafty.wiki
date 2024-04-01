# **Add User**
https://communicrafty.onrender.com/user/addUser
The Add User endpoint allows you to create a new user.
### Request Body
- userName (string, required): The username of the user.
- email (string, required): The email address of the user.
- password (string, required): The password for the user account.
- cPassword (string, required): The confirmation password for the user account.
- can add more information like phone, address, image 
### Response
- status code: 201
- content type: application/json.
- respose body: the added user information

# **Update User Details**
https://communicrafty.onrender.com/user/updateUser/65df6ccd4b171e54295ba4e8 <br>
https://communicrafty.onrender.com/user/updateUser/:userId
This endpoint is used to update user details by sending an HTTP PATCH request to the specified URL.
### Request Body
The request body should be in raw JSON format and include the following parameter:
- userName (string): The new username for the user.
- phone (string): the new phone number.
- address (string): the new address.

### Response
- status code: 200
- content type: application/json.
- respose body: the updated user information

# **Retrieve User Profile**
https://communicrafty.onrender.com/user/65f373b4cc75c2b50a2cdbea/profile <br>
https://communicrafty.onrender.com/user/:userId/profile

This endpoint retrieves the profile of a specific user.
Request
Method: GET
### Request Body
no need for the body.
### Response
- status code: 200
- content type: application/json.
- respose body: 

{<br>
    "type": "object",<br>
    "properties": {<br>
        "message": {<br>
            "type": "string"<br>
        },<br>
        "user": {<br>
            "type": "object",<br>
            "properties": {<br>
                "_id": {<br>
                    "type": "string"<br>
                },<br>
                "userName": {<br>
                    "type": "string"<br>
                },<br>
                "email": {<br>
                    "type": "string"<br>
                }<br>
            }<br>
        }<br>
    }<br>
}<br>

# **Delete User**
https://communicrafty.onrender.com/user/deleteUser/65f373b4cc75c2b50a2cdbea <br>
https://communicrafty.onrender.com/user/deleteUser/:userId
This endpoint sends an HTTP DELETE request to delete a user with the specified ID. 
Method: GET
### Request Body
no need for the body.
### Response
- status code: 200
- content type: application/json.





