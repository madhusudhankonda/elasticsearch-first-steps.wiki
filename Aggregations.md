## Overview

Elasticsearch has come a long way positioning itself as a market leader in analytics. So far we've looked at searching for the documents from a given corpus of documents. Analytics is taking a step back and looking at the data from a very high level to draw conclusions about it. 

Aggregations in Elasticsearch primarily fall into four categories:
* Metrics
* Buckets
* Pipelines
* Matrix

We use `_search` endpoint for aggregations too, however we use a new object in the DSL called `aggs` short for `aggregations` (you can use either of them):

```
// aggs is the key word (or aggregations if you prefer)
GET covid/_search
{
  "aggs": {
    "NAME": {
      "AGG_TYPE": {}
    }
  }
}
```
The NAME field is a user-defined name so you can give your aggregation a suitable name as deemed fit. The `AGG_TYPE` is what we need to provide the type of aggregation we are interested in. There are a handful types of AGG_TYPEs available in Elasticsearch, some provided below:

* avg - to calculate the average of a numeric field
* sum - to find the total sum of the value across the index
* min, max - minimum or maximum of the available values
* stats - a multi-valued aggregation which collates avg, sum, min, max and count in one go
* Cardinality - fetching count of unique values

We will look at Metric and Bucket Aggregations here.

We base our aggregations on our sample [Covid](https://github.com/madhusudhankonda/elasticsearch-first-steps/blob/master/datasets/covid-top10.json) data
## Metric Aggregations

These aggregations generate metrics such as sum, average, minimum, maximum, mean, mode on the given set of documents. 
### Average 
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "avg_deaths": {
      "avg": {
        "field": "deaths"
      }
    }
  }
}
```
### Sum
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "all_deaths": {
      "sum": {
        "field": "deaths"
      }
    }
  }
}
```
### Min and Max
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "max_critical": {
      "max": {
        "field": "critical"
      }
    }
  }
}

GET covid/_search
{
  "size": 0, 
  "aggs": {
    "min_cases": {
      "min": {
        "field": "cases"
      }
    }
  }
}
```
### All Stats

```
GET covid/_search
{
  "aggs": {
    "all_stats": {
      "stats": {
        "field": "deaths"
      }
    }
  }
}
```

### Cardinality

Cardinality returns the unique values for the set of documents, for eg in the following query, we expect to fetch list of countries (as our current dataset doesn't have much data, you may not see the obvious benefit - but try adding the data for various dates and check).
````
## cardinality
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "countries": {
      "cardinality": {
        "field": "country.keyword"
      }
    }
  }
}
// Returns 
 "aggregations" : {
    "countries" : {
      "value" : 10
    }
  }

// Do the same for date - we should receive only one date as we index the data on a single date!
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "date": {
      "cardinality": {
        "field": "date"
      }
    }
  }
}

// Unique date, as expected!
 "aggregations" : {
    "date" : {
      "value" : 1
    }
  }

````
### Top hits
```
## tophits
GET covid/_search
{
  "aggs": {
    "mytophits": {
      "terms": {
        "field": "deaths",
        "size": 10
      },
      "aggs": {
        "tops": {
          "top_hits": {
            "sort": [{
              "deaths":"asc"
                }
              ],
              "_source": {
                "includes": "country"
            }
          }
        }
      }
    }
  }
}
```

## Bucket Aggregations

Bucketing is a process of collecting data into interval buckets. For example, survey of adult groups according to their age bracket (20-30, 31-40,41-50 and so on) or movies according to the review ratings or  number of new houses constructed per month etc.

There are at least two dozens of these aggregations out of the box, few below:

* Histogram
* IP Range
* Range 
* Terms
* Filter
and so on

 