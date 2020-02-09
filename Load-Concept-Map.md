# Load Concept Map
This endpoint allows an authenticated user to load one concept map. Accepts `GET` requests.
If an authenticated user with rol "Student" tries to load a base concept map the endpoint rejects the operation.
The request must provide the following fields:
* Concept Map id: This parameter is passed by URL.

| URL  | /api/cpt-map/<concept_map_id>  |
|---|---|
|Method|`GET`|
|URL Params   |`concept_map_id`|
|Data Params   |<pre lang="json">{<br>  "title": [string],<br>  "concepts": [array],<br>  "proposiitons": [array]}</pre>|
|Success Response <br> Code: 204 |  None|
|Error Response <br> Code: 404  | <pre lang = "json">{"Error": "Invalid ConceptMap id"}</pre>  |
|Error Response <br> Code: 401  | <pre lang = "json">{"Error": "Student cannot access base concept map"}</pre>  |


### Concept array entry
Each entry on the concepts array has the following fields:
* Text: The text of the concept
* x: The x coordinate of the concept in the concept map. This is for reloading purposes.
* y: The y coordinate of the concept in the concept map. This is for reloading purposes.
* id: Identifier of the concept, in order to store its relations with propositions and other concepts.
```http
{
   "text": [string],
   "x": [number],
   "y": [number],
   "id": [string]
}
```
### Proposition array entry
Each entry on the propositions array has the following fields:
* Text: The text of the proposition.
* frm: The identifier of the concept from where the proposition starts.
* to: The identifier of the concept from where the proposition goes.
```http
{
   "text": [string],
   "frm": [string],
   "to": [string]
}
```