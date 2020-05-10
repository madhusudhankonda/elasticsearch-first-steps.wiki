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