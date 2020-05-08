### Filter activities 
To retrieve activities created by the user with rol "Teacher" sending the request depending on their current state closed or open a `POST` request most be send to this endpoint.
The body of the request must provide the following fields.
* Query: Specifies whether the requests is for closed or open activities. 

| URL  | /api/activity/filter  |
|---|---|
|Method|`POST`|
|URL Params   |None|
|Data Params   |<pre lang="json">{<br>  "query": [string]}</pre>|
|Success Response <br> Code: 200 |  <pre lang ="json">{[activities_objects]}</pre>|
|Error Response <br> Code: 200  | <pre lang = "json">{"Message": "User does not have open activities"}</pre>  |
|Error Response <br> Code: 200  | <pre lang = "json">{"Message": "User does not have closed activities"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |

### Activity object
```http
  {
    "Title": [string],
    "Id": [string],
    "baseId": [string]
  }
```