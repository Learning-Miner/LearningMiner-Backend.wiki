# Retrieve Activity
This endpoint allows an authenticated user to retrieve an activity. Accepts `GET` requests.
The following parameters are needed:
* Activity Id: The id of the activity requested.

| URL  | /api/activity/actId  |
|---|---|
|Method|`GET`|
|URL Params   |actId|
|Data Params   |None|
|Success Response <br> Code: 200 |  <pre lang ="json">{"Title":[string], "dateClose":[string], "baseId": [string], "key_concepts": [array]}</pre>|
|Error Response <br> Code: 400 |  <pre lang ="json">{"Error": "Invalid Field"}</pre>|
|Error Response <br> Code: 404 |  <pre lang ="json">{"Error": "Activity not found"}</pre>|
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |