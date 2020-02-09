# Create Concept Map
To create a concept map a `POST` request most be send to this endpoint.
The body of the request must provide the following fields:

* Title: The title of the concept map to be created. This will be shown to the user when querying concept maps. The field is mandatory.
* Is Base: A boolean that indicated if the concept map is a base map. Only users with "Teacher" rol are allowed to create base concept maps. The field is mandatory.
* Concepts: An array containing the concepts of the concept map. More details on structure are displayed below. The field is optional.
* Propositions: An array containing the propositions of the concept map. More details on structure are displayed below. The field is optional.

| URL  | /api/cpt-map  |
|---|---|
|Method|`POST`|
|URL Params   |None|
|Data Params   |<pre lang="json">{<br>  "isBase": [boolean],<br>  "title": [string],<br>  "concepts": [array],<br>  "proposiitons": [array]}</pre>|
|Success Response <br> Code: 201 |  <pre lang ="json">{"id":[id_of_created_cm]}</pre>|
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Request is missing required fields"}</pre>  |
|Error Response <br> Code: 400  | <pre lang = "json">{"Error": "Invalid field"}</pre>  |
|Error Response <br> Code: 401  | <pre lang = "json">{"Error": "Student cannot create base concept map"}</pre>  |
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