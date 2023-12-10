To install and run Elastic and Kibana using Docker, follow the official guidelines:


```
docker network create elastic
```
```
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.11.2
```

```
docker run --name es01 --net elastic -p 9200:9200 -it -m 4GB docker.elastic.co/elasticsearch/elasticsearch:8.11.2
```
```
docker pull docker.elastic.co/kibana/kibana:8.11.2
```

```
docker run --name kib01 --net elastic -p 5601:5601 docker.elastic.co/kibana/kibana:8.11.2
```



