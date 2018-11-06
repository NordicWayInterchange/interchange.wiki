# Logging service

We use the Elastic Stack to store and query logs from the
different services. 

The elastic containers
have their own network defined in the docker-compose.yml. This is
a separate network within the IXN that binds these containers
together, and prevents the application containers from accessing
them.

The logfiles are written to a volume that the application container shares with 
an instance of a Filebeat container. The volume is read only from the Filebeat side.
Filebeat ships the logfiles to Logstash.


## Logging formats

Both postgis and qpid have existing functions for logging. 
Postgis creates both .log and .csv files. Qpid logs only in .log 
for the moment.


## Location of logfiles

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

## Viewing logfiles

Use Kibana for a more user friendly interface.