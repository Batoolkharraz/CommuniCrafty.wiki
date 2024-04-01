
# **Add Craft**
https://communicrafty.onrender.com/craft/65e38a02851707dc24fea00d <br>
https://communicrafty.onrender.com/craft/:categoryId
This HTTP POST request is used to add new craft to the user's profile specific category by its ID.
### Request Body
- skill (string, required): A string indicating the skill related to the craft.
### Response
- Status: 201
- Content-Type: application/json
- List of crafts (object)

# **Update Craft**
https://communicrafty.onrender.com/craft/65e38a02851707dc24fea00d <br>
https://communicrafty.onrender.com/craft/:categoryId
This HTTP POST request is used to update a craft you add it before.
### Request Body
- skill (string, required): A string indicating the skill related to the craft.

# **Get user Crafts**
https://communicrafty.onrender.com/craft
This endpoint makes an HTTP GET request to retrieve craft information from the server. The response will have a status code of 201 and a content type of application/json. The response will include a message and details of the craft's of the user(will know the user from the token), including its ID, user ID, category, skill, creation and update timestamps, and a version field.

# **Get user by skill**
https://communicrafty.onrender.com/craft/findBySkill
This endpoint makes an HTTP GET request to retrieve a list of users based on their skill in a craft.
### Request Body
- skill:(string): user skill in this craft.

Response
Status: 201
Content-Type: application/json
The response will include a message and an array of user IDs (usersId). Each user profile in the response will contain the user's ID, username, email, and phone number.
Example response body:<br>
{<br>
    "message": "",<br>
    "usersId": [""],<br>
    "usersProfiles": [<br>
        {<br>
            "_id": "",<br>
            "userName": "",<br>
            "email": "",<br>
            "phone": ""<br>
        }<br>
    ]<br>
}<br>
# **Get users By Craft**
https://communicrafty.onrender.com/craft/findByCraft/65e38a02851707dc24fea00d <br>
https://communicrafty.onrender.com/craft/findByCraft/:categoryId
This endpoint makes an HTTP GET request to retrieve craft information based on the craft ID provided in the URL. The response will have a status code of 201 and a content type of application/json. The response body will include a message field and an array of users' IDs. Additionally, it will contain an array of user profiles, each with fields for user ID, username, email, and phone number.




# **Delete Craft**
https://communicrafty.onrender.com/craft/delete/65e3861be19efec069412341 <br>
https://communicrafty.onrender.com/craft/delete/:categoryId
This endpoint is used to delete a specific craft with the given ID. 

