# Docker compose

#### Table of contents   
[Running the containers with compose](#running-the-containers-with-compose)      
[Container networks](#container-networks)   
[Using Windows?](#using-windows)       

## Running the containers with compose 
The ```docker-compose.yml``` describes the setup of the following Docker containers:
 * **InterchangeApp**. The main component of the Interchange Node. Reads and validates messages from the Qpid onramp queue, and duplicates them to the Qpid nwEx header exchange.
 * **Postgis**. Holds the PostGIS database. Performs lookups and logs to standard out.
 * **Qpid**. The AMQP message broker. Nordic Way partners write to the onramp queue, and read from their private queue, attached to the nwEx header exchange.

To build all containers, run:

```
docker-compose build
```

Run the images with:
````
docker-compose up -d
```` 

## Docker health check
TODO 
