# Elasticsearch First Steps
Welcome to the Elasticsearch First Steps Online Live Training

This is the project and resources accompanying the Elasticsearch First Steps Live Online training on O'Reilly on 11th May 2020. 

https://learning.oreilly.com/live-training/courses/elasticsearch-first-steps/0636920387459/

## Installation 

Follow the steps below to install and get your Elasticsearch and Kibana up and running.

### Download Software

Visit elastic.co/downloads for set of downloads

Software | Version | Link
------------ | -------------| -----------
Elasticsearch | 7.6.2| https://www.elastic.co/downloads/elasticsearch
Kibana | 7.6.2|https://www.elastic.co/downloads/kibana

Click on the Downloads for the appropriate binary for your Operating System. *We use Binary/Archive for this class* 

### Install Elasticsearch on Windows OS
This step is for Windows OS, please look at the Elastic link for the instructions for other OSs.

* Unpack the binary to your favorite folder
* cd <ELASTICSEARCH_INSTALL_DIR>/bin
* Execute the batch file:
`elasticsearch.bat`
You will see a message like 'Server started' in the command prompt console.

### Sanity Test
Once the server was up and running, let's check out the status by visiting `http://localhost:9200` on your internet browser. This should provide a JSON response on the browser like the following:
```JSON
{
  "name" : "HOMESERVER",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "hqNGMOhIRfKhW0tTMAHbyw",
  "version" : {
    "number" : "7.6.2",
    "build_flavor" : "default",
    "build_type" : "zip",
    "build_hash" : "ef48eb35cf30adf4db14086e8aabd07ef6fb113f",
    "build_date" : "2020-03-26T06:34:37.794943Z",
    "build_snapshot" : false,
    "lucene_version" : "8.4.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```
Now, let's test the Kibana tool too, as mentioned in the next section.

### Install Kibana on Windows OS

* Unpack the Kibana binary to your favorite folder
* cd <KIBANA_INSTALL_DIR>/bin
* Execute the batch file:
`kibana.bat`

You will see a message like below in the command prompt console.
```
  log   [12:41:36.302] [info][listening] Server running at http://localhost:5601
  log   [12:41:36.453] [info][server][Kibana][http] http server running at http://localhost:5601
```
[[/images/kibana_command_prompt.PNG]]

### Sanity Test
Once the Kibana web app was up and running, visit `http://localhost:5601`. This should take you to a Web UI, home of Kibana. If you see a beautiful UI on your browser, your Kibana tool is all set and ready to go!

## Checking the state of the cluster

Let's issue a simple command to check the state of the cluster. Go to Kibaba, on your DevTools tab (left hand menu), enter the following API call:
```json
GET _cluster/health
```
This should respond with
```json
{
  "cluster_name" : "elasticsearch",
  "status" : "yellow",
  "timed_out" : false,
  "number_of_nodes" : 1,
  "number_of_data_nodes" : 1,
  "active_primary_shards" : 16,
  "active_shards" : 16,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 10,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 61.53846153846154
}
```

The status `yellow` indicates you have no replicas for your shards available. That is, should your Elasticsearch vanishes off, you'll be loosing all the data. Let's see if we can start a new node but on the same machine and using the same binary (you wouldn't do the same on PROD environment though!)

### Starting a Second Node Using the Same Binary

If you wish to start a new node on the same host using the same binary, we need to provide couple of additional arguments to the script -  the data and logs path directories.

Provide those paths as command line arguments to the script as shown below and execute the command:

`elasticsearch -Epath.data=c:\dev\temp\data -Epath.logs=c:\dev\temp\logs`

This will start the additional node in the server. Let's issue the same cluster health command once again:

```json
{
  "cluster_name" : "elasticsearch",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 2,
  "number_of_data_nodes" : 2,
  "active_primary_shards" : 17,
  "active_shards" : 34,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}
```
As the second node was started and joined the existing cluster named `elasticsearch`, the status of the cluster is now `green`

## Elasticsearch and Kibana Configuration

Going through the configuration of the servers will be helpful.

Open <ELASTICSEARCH_INSTALL_DIR>/config

## Shards Info
Let's get information about our shards. We use a `cat` API for this - short for Compact and Aligned Text. 
> The `cat` API is for our convenience, not for a programmatic consumption.
 
`GET _cat/shards?v` which will result in:

[[/images/cat_shards_info.PNG]]
## Playing with the Server

We have our Server and Kibana ready, so let's put these tools to work.

### Indexing a Sample Document

It's time to start playing with the server. Let's start indexing a sample document.

Head over to DevTools tab in Kibana and issue the following command:

```
PUT covid/_doc/1
{
  "country":"united states of america",
  "date":"2020-05-07",
  "cases":1266434,
  "deaths":74947
}
```
If this request is successful, you'll see a response on the right side pane of Kibana as shown here:

```
{
  "_index" : "covid",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "result" : "created",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 6,
  "_primary_term" : 1
}
```
Yay! We have indexed our first document into Elasticsearch. 

The index `covid` which collects all the data about our covid cases and deaths is auto-magically created for us! 

### Retrieving the Document by ID 

Let's retrieve the same document by asking the server gently:

```
// Request
GET covid/_doc/1

//Response
{
  "_index" : "covid",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "country" : "united states of america",
    "date" : "2020-05-07",
    "cases" : 1266434,
    "deaths" : 74947
  }
}
```

### Search for the document

Of course you can ask it using the empty search command too:
```
GET covid/_search
{
}

// Response
{
  "_index" : "covid",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "country" : "united states of america",
    "date" : "2020-05-07",
    "cases" : 1266434,
    "deaths" : 74947
  }
}
```
The empty search command is asking the server to fetch ALL the documents

> We are using Search API with the endpoint `_search`

### Prepare Data for Simple Search 

Of course you can do a simple search, for that let's index few more documents (we can use `_bulk` API for indexing larger datasets - we will see `_bulk` API later):

```
PUT covid/_doc/2
{
  "country":"united kingdom",
  "date":"2020-05-07",
  "cases":201101,
  "deaths":30076
}

PUT covid/_doc/4
{
  "country":"spain",
  "date":"2020-05-07",
  "cases":256855,
  "deaths":26070
}

PUT covid/_doc/3
{
  "country":"italy",
  "date":"2020-05-07",
  "cases":214457,
  "deaths":29684
}
```
> The above commands all have PUT method prefixed and an ID supplied with it! 

You can index a document using POST method too, in which case you don't need to provide the ID: `POST covid/_doc` will index a document as expected. The only difference is that the POST method will generate an ID for us (an UUID) while we need to supply with an ID when using PUT method.

Now let's run some simple queries:

### Search Queries
```
First fetch the number of documents we have in `covid` index (should be 4 documents)
GET covid/_count

// Fetch Italy's covid stats
GET covid/_search
{
  "query": {
    "term": {
      "country": "italy"
    }
  }
}

// Fetch countries whose death tool is between 25k to 50k
GET covid/_search
{
  "query": {
    "range": {
      "deaths": {
        "gte": 25000,
        "lte": 50000
      }
    }
  }
}

// Total number of deaths so far (from our four countries, of course)
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "total_deaths": {
      "sum": {
        "field": "deaths"
      }
    }
  }
}

```
Beautiful. We got the minimal setup up and running. Well done!

### Deleting a Document

We can delete the documents using DELETE http method: `DELETE covid/_doc/4`

Of course `DELETE covid` will blow off your entire index :)

### Adding Additional Fields

We wish to add additional fields to our covid data, like critical and recovered. Similar to a NoSQL data store, Elasticsearch let's you add the additional fields without moaning. All we got to do is add those fields and shove it in :

```
PUT covid/_doc/5
{
  "country":"france",
  "date":"2020-05-07",
  "cases":174191,
  "deaths":25809,
  "recovered":53972,
  "critical":3147
}

GET covid/_doc/5

// Response
{
  "_index" : "covid",
  "_type" : "_doc",
  "_id" : "5",
  "_version" : 2,
  "_seq_no" : 9,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "country" : "france",
    "date" : "2020-05-07",
    "cases" : 174191,
    "deaths" : 25809,
    "recovered" : 53972,
    "critical" : 3147
  }
}
```

## Mapping

Before we wind up this lesson, let's check one last thing. Weren't you curious how Elasticsearch deduces the types of these fields? That's where the field mapping comes into picture. 

Let's check the mapping of new index for iPhones: 

```
PUT iphones/_doc/1
{
  "model":"iPhone",
  "release_date":"29-06-2007"
}
```
The release date is, as you'd expect, a date type. In reality, it is treated as a text field as Elasticsearch can only derive if the data is in `YYYY-MM-dd` or `YYYY/mm/dd`. Let's check the mapping what Elasticsearch derived from the above input. We can execute `_mapping` api:

```
// Fetching the schema 
GET iphones/_mapping
{
  "iphones" : {
    "mappings" : {
      "properties" : {
        "model" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "release_date" : {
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
The `release_date` is surely not a `date` type! This is the reason why I advise you to create mappings before hand. We will look at creation of custom mappings in due course. 


## Exercise 1
Index a document with four fields - `title`, `rating`, `synopsis` and `release_date` for a movie Godfather (search IMDB for info). Fetch the document (remember, the UUID in the response?) using GET method

## Exercise 2
Index a document with four fields - `title`, `rating`, `synopsis` and `release_date` for a movie Godfather (search IMDB for info) with a document ID as 99. Retrieve the same document using GET



