In our explore view we provide the possibility to search for one resource, literal or blank node.
It is a shortcut for the query 
```
SELECT * {?s1 ?p1 <explore:uri> . <explore:uri> ?p2 ?o1 . ?s2 <explore:uri> ?o2 .}
```

Further on you can directly edit the results (assuming you're logged in)


The view is reachable at http://localhost:9098/ngraphstore/explore

You can also use the REST api at 
http://localhost:9098/ngraphstore/api/explore?uri=<your:uri> for getting the results or http://localhost:9098/ngraphstore/api/auth/exchangeData?jsonUpdate=jsonstring to update it.

The explore response will be a json looking as follows:
```json
{
  "graph": [
       {
        "subject": "<explore-uri>",
        "predicate": "<predicate>",
        "object": "object",
        "graph": "graph"
       }
  ]
}
```

The update json string will have to look as follows:
```json
{
  "update": [
    {
      "current": {
        "subject": "<subject>",
        "predicate": "<predicate>",
        "object": "object",
        "graph": "graph"
      },
      "new": {
        "subject": "<new:subject>",
        "predicate": "<new:predicate>",
        "object": "new object",
        "graph": "new graph"
      }
    },
    {
      "current": {
        "subject": "<subject>",
        "predicate": "<predicate>",
        "object": "object",
        "graph": "graph"
      },
      "new": {
        "subject": "<new:subject>",
        "predicate": "<new:predicate>",
        "object": "new object",
        "graph": "new graph"
      }
    }
  ]
}
```