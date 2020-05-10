##Aggreations Overview

Elasticsearch has come a long way positioning itself as a market leader in analytics. So far we've looked at searching for the documents from a given corpus of documents. Analytics is taking a step back and looking at the data from a very high level to draw conclusions about it. 

Aggregations in Elasticsearch primarily fall into four categories:
* Metrics
* Buckets
* Pipelines
* Matrix

We will look at Metric and Bucket Aggregations here.

We base our aggregations on [Covid] (https://github.com/madhusudhankonda/elasticsearch-first-steps/blob/master/datasets/covid-top10.json) data
## Metric Aggregations

These aggregations generate metrics such as sum, average, minimum, maximum, mean, mode on the given set of documents. Say we wish to find out 