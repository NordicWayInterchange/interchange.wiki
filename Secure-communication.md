# Server
## Generate keypair
```
openssl req -new -newkey rsa:2048 -nodes -keyout localhost.key -out localhost.csr
```
## Sign the certificate
```
openssl x509 -req -days 365 -in localhost.csr -signkey localhost.key -out localhost.crt
```
## Load keypair into keystore
```
openssl pkcs12 -export -name localhost -out localhost.p12 -inkey localhost.key -in localhost.crt -CAfile localhost.crt
```
The parameter _name_ will be the alias for the certificate in the keystore, and referred to in QPID keystore setup.

# Trust store
Common for both the server and client.
```
keytool -import -trustcacerts -alias localhost -file localhost.crt -keystore truststore.jks -storepass <the password>
```
# Client

## Generate keypair
```
openssl req -new -newkey rsa:2048 -nodes -keyout guest.key -out guest.csr
```
TODO: Scripting the key generation with -subj
... cn = guest

## Sign the certificate
```
openssl x509 -req -in guest.csr -CA localhost.crt -CAkey localhost.key -CAcreateserial -out guest.crt -days 365 -sha256
```
## Load keypair into keystore
```
openssl pkcs12 -export -out guest.p12 -inkey guest.key -in guest.crt -CAfile localhost.crt
```

![Overview of keys/certificates and keystores](https://github.com/NordicWayInterchange/interchange/blob/master/interchangenode/cert%20generation.png)