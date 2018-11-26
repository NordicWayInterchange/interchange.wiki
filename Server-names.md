# vhost
The qpid Broker-J server is multi-tenant, which means it can be installed on a machine, and run differend messaging schemes for different user groups in separate "tenants".

A scheme for running such a tenant is a "virtual host node".

The server name in the jms resource url must be equal to the virtual host name in the virtual host node specification.

See the file qpid/dev/vhost.json for an example config.
```
{
  "type": "BDB",
  "name": "qpid.test.io",
  "modelVersion": "7.0",
  "exchanges": [],
  "queues": []
}
```
# TLS
The server name must also be equal to the common name (CN) in the subject of the certificate representing the server.
```
Owner: EMAILADDRESS=someowner@bouvet.no, CN=qpid.test.io, OU=Interchange, O=Bouvet, L=Oslo, ST=Oslo, C=NO
```