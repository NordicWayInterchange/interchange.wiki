# Server
## Generate keypair
```
openssl req -new -newkey rsa:2048 -nodes -keyout localhost.key -out localhost.csr
```
## Sign the certificate
```
openssl x509 -req -in localhost.csr -CA localhost.crt -signkey localhost.key -out localhost.crt -days 365 -sha256
```
## Load keypair into keystore
```
openssl pkcs12 -export -out localhost.p12 -inkey localhost.key -in localhost.crt -CAfile localhost.crt
```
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
... cn = guest

## Sign the certificate
```
openssl x509 -req -in guest.csr -CA localhost.crt -CAkey localhost.key -CAcreateserial -out guest.crt -days 365 -sha256
```
## Load keypair into keystore
```
openssl pkcs12 -export -out guest.p12 -inkey guest.key -in guest.crt -CAfile localhost.crt
```