### Retrieve group or individual reports
To retrieve a group or individual reports a `POST` request most be send to this endpoint.
The endpoint needs as URL parameter the base map id.
The body of the request must provide the following fields.

* Query: Specifies whether the requests is for group or individual report. 
* Student id: The id of the student which report is requested. (Only in the case of requesting for an individual report)

| URL  | /api/reports/retrieve/<baseId>  |
|---|---|
|Method|`POST`|
|URL Params   |baseId|
|Data Params   |<pre lang="json">{<br>  "query": [string],<br>  "student_id": [string]}</pre>|
|Success Response <br> Code: 200 |  <pre lang ="json">{"report_object":[report_object]}</pre>|
|Error Response <br> Code: 404  | <pre lang = "json">{"Error": "Not found"}</pre>  |
|Error Response  <br> Code: 500 |<pre lang = "json">{"Error": "Something went wrong"}</pre>  |

In the case of requesting a group report, the body must ONLY provide the "query" parameter with value "group"
In the case of requesting an individual report, the body must provide "query" parameter with value "student" and the "student_id" with the value of the student id which report is being requested.

### Group Report object
```http
{
    "_id": {
      "$oid": string
    },
    "baseId": {
      "$oid": string
    },
    "similarity_values": [array],
    "num_concepts_values": [array],
    "time_used_values": [array],
    "topics": [
      {
        "topic": integer,
        "words": [array],
        "importances": [array],
        "counts": [array]
      },
    ],
    "topic_doc_count": {
      "topic": [array],
      "student_count": [array]
    }
  }
```

### Individual report object
```http
{
   "_id":{
      "$oid": string
   },
   "uid":{
      "$oid": string
   },
   "baseId":{
      "$oid": string
   },
   "similarity": double,
   "num_concepts": integer,
   "topic_distribution":{
      "importances":[array],
      "topic":[array]
   },
   "time_used": double
}
```