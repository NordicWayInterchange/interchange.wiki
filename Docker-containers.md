
## Ports

At the moment the InterchangeApp is communicating with Qpid on port 5672. We will switch to port 5671 when the
SSL certificated have been established. 
 

Elasticsearch port 9200 is bound to localhost 9200 for debugging purposes. This binding should be removed.
This is also the case for PostGIS. The binding of PostGIS port 5432 will be removed, and this port will be
be exposed instead.


![](https://wiki.bouvet.no/rest/gliffy/1.0/embeddedDiagrams/117542e1-1918-42e8-b33a-1fc9f601c65a.png)