### Get students list
To retrieve the list of students who created a concept map to a given base map a `GET` request most be send to this endpoint.
This endpoint takes the id of the base map as an URL parameter.

| URL  | /api/reports/retrieve/baseId  |
|---|---|
|Method|`GET`|
|URL Params   |baseId|
|Data Params   |None|
|Success Response <br> Code: 200 |  <pre lang ="json">{"std_name":string,<br> "std_id":string} </pre>|
|Error Response <br> Code: 404  | <pre lang = "json">{"Error": "Not found"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |
