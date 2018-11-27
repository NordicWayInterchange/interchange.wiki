
##### Table of Contents  
[Container Diagram](#container-diagram)  
[Ports](#ports)  
[Getting Shell](#getting-shell)  
[Postgis](#postgis)  
[Qpid](#qpid)  
[InterchangeApp](#interchangeapp)   
[Using Windows](#using-windows)      

## Container diagram
![](https://wiki.bouvet.no/rest/gliffy/1.0/embeddedDiagrams/117542e1-1918-42e8-b33a-1fc9f601c65a.png "Docker containers")

The version 1 of the interchange node will not have a separate user repository (the LDAP on the diagram above).

## Ports

At the moment the InterchangeApp is communicating with Qpid on port 5672. We will switch to port 5671 when the
SSL certificated have been established. 
 

## Getting shell 
To access the container shell use the following command
```
docker exec -it container_name /bin/bash
```
- ```exec``` Runs a command in a running container
- ```-it``` Two flags: ```-i```, meaning interactive, keeps STDIN open even if the container is running in the background. ```-t``` allocates a pseudo-TTY. 


## PostGIS

### Building the PostGIS docker image

From the directory containing the ```Dockerfile``` and the ```init.sql``` file, run the following command to build the PostGIS docker image
```
docker build -t postgis .
```

- ```-t``` gives the image the name  'postgis'. An optional tag can be added at this stage. A tag is added by giving the image a name in the 'name:tag' format.


This will build an image called ```postgis```. To see all the created images, use the command ```docker images```. By running this command we see our newly created image.

```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
postgis             latest              c4a97b185132        3 minutes ago       666MB
```

### Running the PostGIS docker image 
The following command runs the postgis-image, and creates a container called ```postgis_container``` :
```
docker run --name postgis_container -e POSTGRES_USER=geolookup -e POSTGRES_PASSWORD=geolookup -e POSTGRES_DB=geolookup -p 5432:5432 -d postgis
```

- ```-e``` Sets an environment variable in the container.
-  ```POSTGRES_USER=geolookup``` Creates a database user 'geolookup'
- ```POSTGRES_PASSWORD=geolookup``` Sets the password of the user to 'geolookup'
- ```POSTGRES_DB=geolookup``` Creates a database called 'geolookup'
- ```-d``` Sets the container to run in the background, in detached mode.


The output of ```docker container ls```  is now:
```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
d2cabd523805        postgis             "docker-entrypoint.s…"   15 seconds ago      Up 14 seconds       5432/tcp            postgis_container
```





### Testing a lookup

To test a lookup, first login to psql with the username (```-U```) we created: 

```
root@1bbe9342922d:/# psql -U geolookup
```

This gives the psql prompt for the database 'geolookup'. 
```
geolookup=# 
```

We can now query the database with a given lat/lon
```
SELECT iso2 FROM worldshape_10kmbuffer WHERE ST_Within(ST_GeomFromText('POINT(10.0 63.0)'), worldshape_10kmbuffer.geom);
```

This query should give output 
```
iso2 
------
 NO
(1 row)
```

## Qpid 
Create an image of the docker file
```
docker build -t qpid_image .
```
## TODO update the run parameters - examples with and without SSL port

Run the container and expose the ports 
```
docker run --name qpid_container -p 8080:8080/tcp -p 5672:5672/tcp qpid_image
````
**Port 5672 is not for encrypted communication. For secure communication use port 5671**

Access the management web console at http://localhost:8080/ with the username/password admin/admin

### On Windows?

You might experience some problems when using Windows. This is due to the ```docker-entrypoint.sh``` script having trailing 
Windows newlines. The user will se an error along the lines of 
```
standard_init_linux.go:190: exec user process caused "no such file or directory"
```
To fix the problem, run the ```clean_qpid_script.bat``` script, which converts the script to Unix line endings.


### Queues
* **onramp** - All messages to the broker are sent here.
* **test-out** - Used for testing purposes. All messages from the nwEx go here.
* **dlqueue** - Used for messages that are not valid. Useful for debugging.
* **NO-out** - A queue simulating a NW partner subscribing to messages for country 'NO'
* **NO-Obstruction** - A queue simulating a NW partner subsribing to messages for country 'NO' with situation record 'Obstruction'
* **SE-out** - A queue simulating a NW partner subsribing to messages for country 'SE'

### Echanges
* **nwEX** - A header exchange. Filters are configured on the exchange to route the messages based on headers.

### Filters
See page describing the exchange in detail and how to create filters for a queue: 
[Qpid header exchange ](https://github.com/NordicWayInterchange/interchange/wiki/Qpid-header-exchange)

## InterchangeApp
The interchange app is written in Java 8 and is therefore build using a java 8 docker image as the base. An executable .jar is copied from the host into the container and executed. 


# Using Windows?

If sharing doesn't work (for example postrges saying it can't write log files),
try unsharing and then sharing your local disk (usually c:) in the docker settings under "Shared Drives"