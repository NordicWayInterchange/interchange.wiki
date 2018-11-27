# Server
### Generate keypair
```
openssl req -new -newkey rsa:2048 -nodes -keyout localhost.key -out localhost.csr
```
### Sign the certificate
```
openssl x509 -req -days 365 -in localhost.csr -signkey localhost.key -out localhost.crt
```
### Load keypair into keystore
```
openssl pkcs12 -export -name localhost -out localhost.p12 -inkey localhost.key -in localhost.crt -CAfile localhost.crt
```
The parameter _name_ will be the alias for the certificate in the keystore, and referred to in QPID keystore setup.

### Signing a client's certificate signing request, generating a client certificate
```
openssl x509 -req -in guest.csr -CA localhost.crt -CAkey localhost.key -CAcreateserial -out guest.crt -days 365 -sha256
```
The server must send the client both the client certificate and the server certificate. 


# Trust store
Common for both the server and client.
```
keytool -import -trustcacerts -alias localhost -file localhost.crt -keystore truststore.jks -storepass <the password>
```
# Client

### Generate keypair and certificate signing request (csr).
```
openssl req -new -newkey rsa:2048 -nodes -keyout guest.key -out guest.csr
```
The client must send their .csr file to the interchange administrators for signing. The client will receive
a client certificate (.crt) file from the server, along with the server certificate. 

TODO: Scripting the key generation with -subj
... cn = guest


# Both server and client? 
### Load keypair into keystore
```
openssl pkcs12 -export -out guest.p12 -inkey guest.key -in guest.crt -CAfile localhost.crt
```

![Overview of keys/certificates and keystores](https://github.com/NordicWayInterchange/interchange/blob/master/interchangenode/cert%20generation.png)