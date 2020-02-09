# Delete Concept Map
This endpoint allows an authenticated user to delete one concept map. Accepts `DELETE` requests.
If an authenticated user with rol "Student" tries to delete a base concept map the endpoint rejects the operation.
The request must provide the following fields:
* Concept Map id: This parameter is passed by URL.

| URL  | /api/cpt-map/<concept_map_id>  |
|---|---|
|Method|`DELETE`|
|URL Params   |`concept_map_id`|
|Data Params   |None|
|Success Response <br> Code: 204 |  None|
|Error Response <br> Code: 404  | <pre lang = "json">{"Error": "Invalid ConceptMap id"}</pre>  |
|Error Response <br> Code: 401  | <pre lang = "json">{"Error": "Student cannot access base concept map"}</pre>  |