# Create individual and group reports
To create the reports corresponding to an activity a `GET` request most be sent to this endpoint.
This request has no body parameters. Requires the base concept map id as an URL parameter.
The response contains the id of the created group report.

| URL  | /api/reports/create/<baseId>  |
|---|---|
|Method|`GET`|
|URL Params   |base_map_id|
|Data Params   |none|
|Success Response <br> Code: 201 |  <pre lang ="json">{"Group report id":[id_of_created_group_report]}</pre>|
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |