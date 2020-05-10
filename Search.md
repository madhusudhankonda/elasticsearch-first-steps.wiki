# Search 

We use [Books](https://github.com/madhusudhankonda/elasticsearch-first-steps/blob/master/datasets/top-ten-tech-books-kibana.json) dataset for these queries and exercises

## Request URI Search

Let's use the simple URI search for fetching a book whose title is Java and first edition:

```
// Search books whose title has Java word
GET books/_search?q=title:Java

// Only get me 2 results
GET books/_search?q=title:Java&size=2

//From 3rd page and two records per page
GET books/_search?q=title:Java&size=2&from=3

// Fetch for documents whos title is Java AND first edition.
GET books/_search?q=title:Java AND edition:1

//Default Operator is AND - so you can omit to specify between the fields - it's implicit. However, if you wish to do an OR, simply change the default_operator=OR

GET books/_search?q=title:Java edition:1&default_operator=OR

// Ask for an explanation of the query
GET books/_search?q=title:Java edition:1&default_operator=AND&explain=true

// Sort descending
GET books/_search?q=title:Java&sort=release_date:desc

// Sort ascending by default or specify release_date:asc
GET books/_search?q=title:Java&sort=release_date

NOTE: score=Null!!
```
We have been using URI to pass all our parameters so far. There's another and in fact the preferred mechanism to invoke search - using Query DSL. The following are examples of such queries.

## Terms queries
```
POST books/_search?
{
  "_source": ["amazon_rating","author"],
  "query": {
    "term": {
      "author": "joshua"
    }
  }
}
// Doesn't return results. Why? (clue - term query doesn't get analysed!)
GET books/_search
{
  "query": {
    "match": {
      "author": "Joshua"
    }
  }
}

#IDs
GET books/_search
{
  "query": {
    "ids": {
      "values": [1,2]
    }
  }
}

#terms
GET books/_validate/query
{
  "query": {
    "terms": {
      "author": ["joshua","joseph"]
    }
  }
}

#Range query
GET books/_search
{
  "_source": "amazon_rating", 
  "query": {
    "range": {
      "amazon_rating": {
        "gte": 4.5,
        "lte": 5
      }
    }
  }
}

#Prefix  - should return the Concurrency book!
GET books/_search
{
  "_source": "title", 
  "query": {
    "prefix": {
      "title": {
        "value": "con"
      }
    }
  }
}

# Wildcard with highlighting
GET books/_search
{
  "_source": false, 
  "query": {
    "wildcard": {
      "title": {
        "value": "*st"
      }
    }
  },"highlight": {
    "fields": {
      "title": {}
    }
  }
}
#Fuzzy
GET books/_search
{
  "_source": false, 
  "query": {
    "fuzzy": {
      "title": {
        "value": "kaava",
        "fuzziness": 2
      }
    }
  },"highlight": {
    "fields": {
      "title": {}
    }
  }
}
```

## Full-text Queries

Full text queries work on fields which are unstructured. There a handful of queries predefined as the examples show below:
```
#Match
GET books/_search
{
  "explain": true, 
  "query": {
    "match": {
      "author": "Joshua"
    }
  }, "highlight": {
    "fields": {
      "author": {}
    }
  }
}

```
