To install and run Elastic and Kibana using Docker, follow the official guidelines:

### Create the network

```
docker network create elastic
```
# Fetch the Docker image
```
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.11.2
```
### Start Elasticsearch server
```
docker run --name es01 --net elastic -p 9200:9200 -it -m 4GB docker.elastic.co/elasticsearch/elasticsearch:8.11.2
```
### Fetch the Kibana image

```
docker pull docker.elastic.co/kibana/kibana:8.11.2
```
### Start the Kibana UI

```
docker run --name kib01 --net elastic -p 5601:5601 docker.elastic.co/kibana/kibana:8.11.2
```



