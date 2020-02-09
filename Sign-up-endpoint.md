# Sign-Up
This endpoint permits user sign-up. Accepts only `POST` requests.

To create a user the request must provide the fields:
* Email: The email of the user registering. Will be used for authentication.
* Password: The password for the account that it´s being created.
* Rol: The rol of the user registering. Could be Student or Teacher.

The table below details how to use the endpoint:


| URL  | /api/signup  |
|---|---|
|HTTP Method|`POST`|
|URL Params   |None|
|Data Params   |<pre lang="json">{<br>  "email": [string],<br>  "password": [alphanumeric],<br>  "rol": [ string ]<br>}</pre>|
|Success Response <br> Code: 201 |  <pre lang ="json">{"id":[id_of_created_user]}</pre>|
|Error Response <br> Code: 400  | <pre lang = "json">{"message": "User with given email address already exists"}</pre>   |
|Error Response <br> Code: 400  | <pre lang = "json">{"message": "Request is missing required fields"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"message": "Something went wrong"}</pre>  |
