# Logging service

We use the Elastic Stack to store and query logs from the
different services. 

The elastic containers
have their own network defined in the docker-compose.yml. This is
a separate network within the IXN that binds these containers
together, and prevents the application containers from accessing
them.

## Logfiles

At the moment we are pushing logs only from postgis and qpid into the 
elastic stack. When the Interchange App is up and running, 
we will also add logs from the Interchange App to the elastic stack. 

Both postgis and qpid have existing functions for logging. 
Postgis creates both .log and .csv files. Qpid logs only in .log 
for the moment.



The logs for postgis are located in the postgis container at 
```
/var/log/postgresql
```



The logs for qpid are located in the qpid container at
```
/var/qpid/log
```



The logs for InterchangeApp are located in the container at
```
/var/interchange/log
```




To view the logs, either inspect them individually from these 
folders, or use Kibana for a more user friendly interface.