## Frontend

[![Screenshot-2017-12-9_N-graph_Store_-_SPARQL_3.png](https://s17.postimg.org/dtfe2fq5b/Screenshot-2017-12-9_N-graph_Store_-_SPARQL_3.png)](https://postimg.org/image/utyab436j/)
First we check a Resource. In this case the dbpedia resource Hawaii.

But the graph is wrong. Oh no!
[![Screenshot-2017-12-9_N-graph_Store_-_SPARQL_4.png](https://s17.postimg.org/cr57jvzm7/Screenshot-2017-12-9_N-graph_Store_-_SPARQL_4.png)](https://postimg.org/image/pijdqe9e3/)
 Lets change that quickly! 
[![Screenshot-2017-12-9_N-graph_Store_-_SPARQL_5.png](https://s17.postimg.org/ndz0pb01r/Screenshot-2017-12-9_N-graph_Store_-_SPARQL_5.png)](https://postimg.org/image/xba1id7nf/)
Done
[![Screenshot-2017-12-9_N-graph_Store_-_SPARQL_6.png](https://s17.postimg.org/qxkyf3v1r/Screenshot-2017-12-9_N-graph_Store_-_SPARQL_6.png)](https://postimg.org/image/6dg4gmfaj/)
Check again (this time logged out) and the quad-triple was updated

## Background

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