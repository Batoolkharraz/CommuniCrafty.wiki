# **sign up**
[https://communicrafty.onrender.com/auth/signup]()
This endpoint allows users to sign up for an account. Upon successful execution, a status of 201 is returned along with a JSON response containing a message and user information.
### Request Body
- userName (text, required): The username of the user.
- email (text, required): The email address of the user.
- password (text, required): The password for the user's account.
- cPassword (text, required): The confirmation of the password.

### Response
- Status: 201
- Content-Type: application/json
- message (string): A message indicating the result of the signup operation.
- user (object): Information about the newly signed up user.

# **sign in**
[https://communicrafty.onrender.com/auth/signin]()
This endpoint allows users to sign in by sending a POST request to the specified URL. The request should include the user's email and password in the request body.
### Request Body
- email (text, required): The user's email address.
- password (text, required): The user's password.

### Response
Upon successful execution, the server responds with a status code of 200 and a JSON object containing the following fields:
- message: A message indicating the result of the sign-in attempt.
- token: The authentication token for the user's session.
- refreshToken: The refresh token for the user's session.

# **send code**
[https://communicrafty.onrender.com/auth/sendCode]()
This HTTP PATCH request is used to send a verification code to the provided email address for authentication. The request should include the email in the request body.
### Request Body
- email (text, required): The email address to which the verification code will be sent.

### Response
- Status: 200
- Content-Type: application/json
- message (string): A message indicating the status of the code sending process.
- user (object): An object containing user details including user ID, username, email, role, password, confirmation status, creation and update timestamps, and a forget code.

# **Forget Password**
[https://communicrafty.onrender.com/auth/forgetPassword]()
This endpoint is used to reset the password for a user who has forgotten their password. Request Send an HTTP PATCH request with the following payload in the raw request body type:
### Request Body
- email (string): The email address of the user for whom the password needs to be reset.
- password (string): The new password for the user's account.
- cPassword (string): The confirmation of the new password.
- code (string): The verification code sent to the user for password reset.

### Response
Upon a successful request, the server will respond with a status code of 200 and a JSON object containing the updated user information:
- _id (string): The unique identifier of the user.
- userName (string): The username of the user.
- email (string): The email address of the user.
- role (string): The role or access level of the user.
- password (string): The user's password (hashed for security).
- confirmEmail (boolean): Indicates whether the user's email address has been confirmed.
- createdAt (string): The date and time of user creation.
- updatedAt (string): The date and time of the last update to the user's information.
- __v (integer): Version control field.
- forgetCode (null): This field is null as it is no longer applicable after password reset.
- changePasswordTime (string): The date and time when the password was last changed.







