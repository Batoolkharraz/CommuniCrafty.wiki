# **Add Category**
[https://communicrafty.onrender.com/category]()
This endpoint allows the admin only to add a new category.
### Request Body
- name (text): The name of the category.
- description (text): The description of the category.
- image (file): The image file for the category.

### Response
- Status: 201
- Content-Type: application/json
- category (object)
- name (string): The name of the category.
- description (string): The description of the category.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- _id (string): The unique ID of the category.

# **Update Category**
https://communicrafty.onrender.com/category/update/65e38720964e4f7e05c150ff
https://communicrafty.onrender.com/category/update/:categoryId
This HTTP PATCH request is used to update a specific category by its ID.
### Request Body
all the data is opptional the admin will pass only the data he wants to update
- name (text): The name of the category.
- description (text): The description of the category.
- image (file): The image file for the category.

### Response
- Status: 201
- Content-Type: application/json
- category (object)

# **get Category**
https://communicrafty.onrender.com/category/65e38720964e4f7e05c150ff
https://communicrafty.onrender.com/category/:categoryId
This HTTP GET request is used to get a specific category by its ID.
### Request Body
we just need the Id in the api

### Response
- Status: 201
- Content-Type: application/json
- category (object)
- name (string): The name of the category.
- description (string): The description of the category.
- image (object)
- secure_url (string): The secure URL of the image.
- public_id (string): The public ID of the image.
- _id (string): The unique ID of the category.


# **get all Category**
https://communicrafty.onrender.com/category/65e38720964e4f7e05c150ff
https://communicrafty.onrender.com/category/:categoryId
This HTTP GET request is used to get a all the category.

### Response
- Status: 201
- Content-Type: application/json
- list of the categories each one contains:
1. name (string): The name of the category.
2. description (string): The description of the category.
3. image (object)
4. secure_url (string): The secure URL of the image.
5. public_id (string): The public ID of the image.
6. _id (string): The unique ID of the category.