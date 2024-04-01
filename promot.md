# **Add Promot**
https://communicrafty.onrender.com/promot/65f8a1b1c89a9cb6ddf16fcc <br>
https://communicrafty.onrender.com/promot/:toolId
This endpoint makes an HTTP POST request to create a new promotion. The request should be sent with toolId that you want to upload it.
### Request Body
The request should include a JSON payload with the following parameters:
- qty (number): The quantity of the promotion.
- description (string): A description of the promotion.

### Response
Upon a successful creation, the endpoint returns a status code of 201 and a JSON response with the following structure
{<br>
    "message": "",<br>
    "promot": {<br>
        "userId": "",<br>
        "artTool": [<br>
            {<br>
                "toolId": "",<br>
                "qty": 0,<br>
                "description": "",<br>
                "_id": ""<br>
            }<br>
        ],<br>
        "_id": "",<br>
    }<br>
}<br>

# **Update Promotion**
https://communicrafty.onrender.com/promot/update/65ee3e1f7a58d81273176efb/65e6248845d20b15ed4d0983 <br>
https://communicrafty.onrender.com/promot/update/:promotId/:toolId
This endpoint allows you to update a promotion by sending an HTTP PATCH request to the specified URL.
### Request Body
(optional)
- qty (number): The quantity to be updated for the promotion.
- description (string): A description of updated promotion.

### Response
Status: 200
Content-Type: application/json

{<br>
    "message": "",<br>
    "promot": {<br>
        "_id": "",<br>
        "userId": "",<br>
        "artTool": [<br>
            {<br>
                "toolId": "",<br>
                "qty": 0,<br>
                "description": "",<br>
                "_id": ""<br>
            }<br>
        ],<br>
        "createdAt": "",<br>
        "updatedAt": "",<br>
        "__v": 0<br>
    }<br>
}<br>

# **Get Promot**
https://communicrafty.onrender.com/promot/65e63965e686afba1bf31f3f <br>
https://communicrafty.onrender.com/promot/:promotId
The endpoint retrieves information about a specific promotion. The response is a JSON object with the following schema:
### Request Body
no need for the body.
### Response
Status: 200
Content-Type: application/json
Response Body 
{<br>
  "message": "",<br>
  "promot": {<br>
    "_id": "",<br>
    "userId": "",<br>
    "artTool": [<br>
      {<br>
        "toolId": "",<br>
        "qty": 0,<br>
        "description": "",<br>
        "_id": ""<br>
      }<br>
    ],<br>
    "createdAt": "",<br>
    "updatedAt": "",<br>
    "__v": 0<br>
  }<br>
}<br>

# **GetArtTools**
https://communicrafty.onrender.com/promot/getArtTools/65e6248845d20b15ed4d0983 <br>
https://communicrafty.onrender.com/promot/getArtTools/:toolId
This endpoint return information about each user have promot about this tool(id pass in the api).
Request
### Request Body
no need for the body.
### Response
Status: 200
Content-Type: application/json
Response Body
{<br>
    "message": "",<br>
    "artTools": [<br>
        {<br>
            "user": {<br>
                "userName": "",<br>
                "email": "",<br>
                "phone": ""<br>
            },<br>
            "artTool": {<br>
                "toolId": "",<br>
                "qty": 0,<br>
                "description": "",<br>
                "_id": ""<br>
            }<br>
        }<br>
    ]<br>
}<br>


# **Get User Art Tools**
https://communicrafty.onrender.com/promot/getUserArtTools/65e4cd4900dde7fe7b9dcc37 <br>
https://communicrafty.onrender.com/promot/getUserArtTools/:userId
This endpoint retrieves the art tools associated with a specific user.
Request Method: GET
### Request Body
no need for the body.
### Response
Status: 200
Content-Type: application/json
Response Body 
{<br>
    "message": "",<br>
    "artTools": [<br>
        {<br>
            "_id": "",<br>
            "artTool": [<br>
                {<br>
                    "toolId": "",<br>
                    "qty": 0,<br>
                    "description": "",<br>
                    "_id": ""<br>
                }<br>
            ]<br>
        }<br>
    ]<br>
}<br>




# **DeletePromotion**
https://communicrafty.onrender.com/promot/65e63965e686afba1bf31f3f/65e6249c45d20b15ed4d0988 <br>
https://communicrafty.onrender.com/promot/:promotId/:toolId
This endpoint is used to delete a specific tool promotion.
Request
Method: DELETE
### Request Body
no need for the body.
### Response
Status: 200










