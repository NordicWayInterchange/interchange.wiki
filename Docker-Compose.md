# Docker compose

#### Table of contents   
[Running the containers with compose](#running-the-containers-with-compose)      
[Container networks](#container-networks)   
[Using Windows?](#using-windows)       

## Running the containers with compose 
The ```docker-compose.yml``` describes the setup of the following Docker containers:
 * **InterchangeApp**. The main component of the Interchange Node. Reads and validates messages from the Qpid onramp queue, and duplicates them to the Qpid nwEx header exchange.
 * **Postgis**. Holds the PostGIS database. Performs lookups and logs to a
    volume it shares with filebeat.
 * **Qpid**. The AMQP message broker. Nordic Way partners write to the onramp queue, and read from their private queue, attached to the nwEx header exchange.
 * **Filebeat**. Harvests logs from a container (interchangeApp, postgis or qpid)and forwards them to logstash.
 * **Logstash** . Receives logs from filebeat. Parses them and sends them to elasticsearch
 * **Elasticsearch**. Stores the logfiles and make them available for search.
 * **Kibana**. Visualizes the files in elasticsearch.

To build all containers, run:

```
docker-compose build
```

Run the images with:
````
docker-compose up -d
```` 

## Container Networks
The docker compose file defines two different networks
* **Elknet**. A network for the containers that to the logging. 
* **Interchange**. A network for the containers that make up the functionality of the Interchange.

## Docker health check
TODO 

# Using Windows?

If sharing doesn't work (for example postrges saying it can't write log files),
try unsharing and then sharing your local disk (usually c:) in the docker settings under "Shared Drives"