# Retrieve Concept Maps
This endpoint allows an authenticated user to retrieve a list of the titles and identifiers of the concept maps created by it. Accepts `GET` requests.

This endpoint does not require any fields on the request.

| URL  | /api/cpt-map  |
|---|---|
|Method|`GET`|
|URL Params   |None|
|Data Params   |None|
|Success Response <br> Code: 200 |  <pre lang ="json">{"Title":[title_of_cm], "id":[id_of_cm]}</pre>|
|Success Response <br> Code: 200 |  <pre lang ="json">{"Message": "User does not have created maps"}</pre>|
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |

In the case a user has more than one concept map associated, the response will be an `[array]` where each entry follows the structure described in the table.

