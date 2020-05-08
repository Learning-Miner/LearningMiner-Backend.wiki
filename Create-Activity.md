# Create Activity
To create an activity, an authenticated user with rol "Teacher" a `POST` request most be sent to this endpoint.
The body of the request must provide the following fields:
* Title: The title of the text corresponding to the activity.
* Text: The text corresponding to the activity. This must be provided as a one line string.
* Date Close: The date on which the activity will no longer receive answers from students. 

The response contains the id of the created activity.

| URL  | /api/activity/create  |
|---|---|
|Method|`POST`|
|URL Params   |None|
|Data Params   |<pre lang="json">{<br>  "text": [string],<br>  "title": [string],<br>  "dateClose": [string]}</pre>|
|Success Response <br> Code: 201 |  <pre lang ="json">{"act_id":[id_of_activity]}</pre>|
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Request is missing required fields"}</pre>  |
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Invalid field"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |

The `dateClose` string must be in the format `"YYYY-MM-DD HH:MM"`.