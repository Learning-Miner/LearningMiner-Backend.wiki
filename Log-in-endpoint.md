# Log-in
This endpoint permits users log-in. Accepts only `POST` requests.

To log-in a user the request must provide the fields:
* Email: The email of the user registering. Will be used for authentication.
* Password: The password for the account that it´s being created.

If authentication is successful the requests returns a bearer token that has to be included in the authorization header of protected requests. 

The table below details how to use the endpoint:


| URL  | /api/login  |
|---|---|
|Method|`POST`|
|URL Params   |None|
|Data Params   |<pre lang="json">{<br>  "email": [string],<br>  "password": [alphanumeric]}</pre>|
|Success Response <br> Code: 200 |  <pre lang ="json">{"token":[bearer_token_string]}</pre>|
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Email or password missing"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |