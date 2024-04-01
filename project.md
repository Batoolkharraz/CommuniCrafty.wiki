# **Add Project**
https://communicrafty.onrender.com/project/65e3861be19efec069412341 This endpoint allows the users only to add their projects and the ID of the project type in the URL.

## **Request Body**
name (text): A text parameter for the name of the project.
description (text): A text parameter for the description of the project.
image (file): A file parameter for the image of the project.
price (text): A text parameter for the price of the project.

## **Response**
- Status: 201
- Content-Type: application/json.
- list of this user project
- name (string): The name of each project.
- description (string): The description of the project.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- categoryId(string): The category that each project belongs to.
- price(string): The price of each project.
- _id (string): The unique ID of the project.

# **Delete Project**
https://communicrafty.onrender.com/project/delete This endpoint allows users only to delete their project.

## **Request Body**
name (text): A text parameter for the name of the project that the user wants to delete. 
## **Response**
- Status: 200
- Content-Type: application/json.
- list of the remaining projects 
- name (string): The name of each project.
- description (string): The description of the project.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- categoryId(string): The category that each project belongs to.
- price(string): The price of each project.
- _id (string): The unique ID of the project.

# **Update project:**
https://communicrafty.onrender.com/project/update/65e770068dce6ae7f46df01f This endpoint enables the user to update their project by providing the project ID.
## **Request Body**
All the data is optional; the user will pass only the data he wants to update
name (text): The name of the category.
description (text): The description of the category.
image (file): The image file for the category.
price (text) : The price of the project .

## **Response**
- Status: 200
- Content-Type: application/json
- The project post update

# **Get Projects**
https://communicrafty.onrender.com/project/get This endpoint enables the user to see his projects.
## **Request Body**
No request body is needed, as the code retrieves the user ID from the token and displays their projects.
## **Response**
- Status: 200
- Content-Type: application/json
- list of the user projects.
-userId (string): The user's ID who created this project.
- name (string): The name of each project.
- description (string): The description of the project.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- categoryId(string): The category that each project belongs to.
- price(string): The price of each project.
- _id (string): The unique ID of the project.

## **Get Projects in specific category**
https://communicrafty.onrender.com/project/projectincategory This endpoint is available for users and administrators to display all projects in a specific category.
## **Request Body**
name (string): The category name the user/admin wants to view projects in.
## **Response**
- Status: 200
- Content-Type: application/json
- list of the projects.
-userId (string): The user's ID who created this project.
- name (string): The name of each project.
- description (string): The description of the project.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- categoryId(string): The category that each project belongs to.
- price(string): The price of each project.
- _id (string): The unique ID of the project.