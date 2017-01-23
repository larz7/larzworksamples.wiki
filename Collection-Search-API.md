Collection Search API
=================

Collection Search supports full text search by collection name.

Usage
-----

### Rest API calls


````
POST      /search/collection	Free-text search on collection name
````

##### Free text collection search:

````
POST      /search/collection

Sample Post Body:
{
    "q": "Spotlight",
    "rf": ["clid","cln"],
    "f": 0,
    "size": 10
}

* q  - collection name to search
* rf - Fields to return in response
* f - from (for pagination)
* size - limit (for pagination)
* st - sort by (fuzzy match results are sorted by relevancy/boosting; do not sort to preserve the order of relevancy)
    Specify sorting as "st": [{"f":"cln", "a": true}] where
    st - list of sort criteria
    f - field to sort on
    a - sort direction, true => ascending, false => descending

Return Fields supported:

clid - Collection Id
cln - Collection Name

````

<b>Example:</b>

###### Request

````
[POST] http://{hostname}:{port}/search/collection
Body:
{
    "q": "Spotlight",
    "rf": ["clid","cln"],
    "f": 0,
    "size": 5
}
````

##### Sample Response
```
Status: 200 - OK

Response:

{
    "took": 13,
    "query": "spotlight",
    "messages": [],
    "errors": [],
    "sessionId": "0-1435009481330",
    "hits": {
        "total": 2,
        "max_score": 50.48751,
        "hits": [
            {
                "id": "PUB-19b80090-0650-bb52-dd92-014cecaa906d",
                "score": 50.48751,
                "fields": {
                    "clid": "PUB-19b80090-0650-bb52-dd92-014cecaa906d",
                    "cln": "Spotlight"
                }
            },
            {
                "id": "PUB-a4a0fd60-0652-b56f-00b1-014ce77b3b22",
                "score": 50.48751,
                "fields": {
                    "clid": "PUB-a4a0fd60-0652-b56f-00b1-014ce77b3b22",
                    "cln": "Spotlight"
                }
            }
        ]
    }
}
```
