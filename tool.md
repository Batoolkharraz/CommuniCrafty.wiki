# **Add tool**
https://communicrafty.onrender.com/tool/65e38710964e4f7e05c150fb <br>
https://communicrafty.onrender.com/tool/:categoryId
The endpoint makes an HTTP POST request to create a new tool in specific category via the given URL.
###  request body
 should be of form-data type 
- 'name' (text) name of the tool.
- 'image' (file) image for the tool.
- 'description' (text) description about the tool.
### Response
- status code: 201 
- content type: application/json.
- response body contain all the information of the added tool.

# **Update Tool Details**
https://communicrafty.onrender.com/tool/update/65f312308d6e665caced0e35 <br>
https://communicrafty.onrender.com/tool/update/:toolId
This endpoint allows the user to update the details of a specific tool.
### Request Body
- name (text): The updated name of the tool.
- image (file) The updated image for the tool.
- description (text) The updated description about the tool.
### Response
- status code: 200 
- content type: application/json.
- response body contain all the information of the updated tool.


# **Get all tools**
https://communicrafty.onrender.com/tool
This endpoint makes an HTTP GET request to retrieve a list of tools. 
### Request Body
no need for the body
### Response
- status code: 200 
- content type: application/json.
- response body  will include an array of tools, where each tool object contains an ID, name, description, image details, category ID, creation and update timestamps, and a version field.

# **Get a tool**
https://communicrafty.onrender.com/tool/65e6248845d20b15ed4d0983 <br>
https://communicrafty.onrender.com/tool/:toolId
The endpoint retrieves information about a specific tool. 
### Request Body
no need for the body
### Response
- status code: 200 
- content type: application/json.
- response body  will include an object contains an ID, name, description, image details, category ID, and a version field.

# **Delete a tool**
https://communicrafty.onrender.com/tool/65f312308d6e665caced0e35 <br>
https://communicrafty.onrender.com/tool/:toolId
The DELETE request is used to delete a specific tool 
### Request Body
no need for the body
### Response
- status code: 200 
- content type: application/json.