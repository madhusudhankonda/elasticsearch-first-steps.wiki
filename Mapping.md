## Overview

Mapping is a process of creating the schema definitions for the type of documents that one would create. As we know each and every field of the document gets indexed by the server. Elasticsearch is clever enough to create appropriate data types for each one of these fields. It deduces the data types the second you index your first document! This is the reason why we call Elasticseach a Schemaless datastore. 

## Dynamic Mapping
Let's create a document for the first time:

```
PUT movies/_doc/1
{
  "title":"Godfather",
  "release_date":"1972/08/24"
}

//Response
{
  "_index" : "movies",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "result" : "created",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 0,
  "_primary_term" : 2
}

```
As the response indicated, indexing this document creates a new index `movies` automatically for us. Elasticsearch does this behind the scenes without moaning (imagine a traditional database doing this?)

Let's find out the mapping it deduced from this document. We use `_mapping` endpoint to fetch the mapping of a particular index:
```
// Get the movies index mapping 
GET movies/_mapping

//Response
{
  "movies" : {
    "mappings" : {
      "properties" : {
        "release_date" : {
          "type" : "date",
          "format" : "yyyy/MM/dd HH:mm:ss||yyyy/MM/dd||epoch_millis"
        },
        "title" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        }
      }
    }
  }
}
```
The response indicates that the Elasticsearch created appropriate data types for `release_date` and `title`

However, let's blow off this index and re-create once again by indexing the same document - except this time we change the format of the release_date (from 1972/08/24 to 24/08/1972). Retrieve the mapping again but this time you see the release_date is a text type! Huh! 

This is because Elasticsearch can only understand a field as a `date` type if it's a particular format like yyyy/MM/dd or yyyy-MM-dd. 

If the field is inferred wrong type, date maths including the sorting will not work!

```
GET movies/_search
{
  "query": {
    "match": {
      "title":"Godfather"
    }
  },"sort": [
    {
      "release_date": {
        "order": "asc"
      }
    }
  ]
}
// Will not work if the release_date isn't a date type
```

