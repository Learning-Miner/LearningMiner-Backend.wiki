# Edit Concept Map
This endpoint allows an authenticated user to update a concept map. Accepts `PUT` requests. 
If an authenticated user with rol "Student" tries to edit a base concept map the endpoint rejects the operation.
The request must provide the following fields:
* Concept Map id: This parameter is passed by URL.
* Concepts: An array containing the concepts of the concept map. More details on structure are displayed below. The field is optional.
* Propositions: An array containing the propositions of the concept map. More details on structure are displayed below. The field is optional.

### CAUTION
An empty concepts or propositions array, currently deletes ALL previous information of the concept map.

| URL  | /api/cpt-map/<concept_map_id>  |
|---|---|
|Method|`PUT`|
|URL Params   |`concept_map_id`|
|Data Params   |<pre lang="json">{<br>"concepts": [array],<br>  "proposiitons": [array]}</pre>|
|Success Response <br> Code: 204 |  None|
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Invalid ConceptMap id"}</pre>  |
|Error Response <br> Code: 401  | <pre lang = "json">{"Error": "Student cannot access base concept map"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |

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