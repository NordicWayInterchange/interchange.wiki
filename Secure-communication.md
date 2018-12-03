# Server
### Generate keypair
Generates a key pair and a certificate signing request that the server will self-sign.
```
openssl req -new -newkey rsa:2048 -nodes -keyout localhost.key -out localhost.csr
```

### Sign the certificate
Normally the files would be sent to a third party certificate authority to sign the certificate request in order to verify the servers identity. In a minimal self signed server PKI situation, the server must sign the client certificates - see below.
The server has to sign its own certificate using its own key. 
```
openssl x509 -req -days 365 -in localhost.csr -signkey localhost.key -out localhost.crt
```

### Load keypair into keystore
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

### Generate keypair and certificate signing request (csr).
```
openssl req -new -newkey rsa:2048 -nodes -keyout guest.key -out guest.csr
```
The client must send their .csr file to the interchange administrators for signing. The client will receive
a client certificate  and a server certificate from the server (.crt files). 

TODO: Scripting the key generation with -subj
... cn = guest

### Send to CA
Normally the files would be sent to a third party certificate authority to sign the certificate request. 
In a minimal self signed server PKI situation, the server must sign the client certificates - see below.

# Certificate authority (CA)
The role of the CA is to sign a client's certificate signing request, generating a client certificate.
To add a new interchange user, the interchange user must generate a certificate signing request using their own keys. This certificate signing request (.csr file) is sent to the CA, where it is signed with the CA's private key. The CA must send both the client certificate and the server certificate to the client. Sign the interchange user csr in the following way:
```
openssl x509 -req -in guest.csr -CA localhost.crt -CAkey localhost.key -CAcreateserial -out guest.crt -days 365 -sha256
```

### Load keypair into keystore
```
openssl pkcs12 -export -out guest.p12 -inkey guest.key -in guest.crt -CAfile localhost.crt
```

![Overview of keys/certificates and keystores](https://github.com/NordicWayInterchange/interchange/blob/master/interchangenode/cert%20generation.png)


# Check CN of certificate 
```bash
$ openssl x509 -noout -subject -in server.crt                                                                                           
subject= /CN=interchange-test.nordic-way.io/O=Nordic Way/C=NO
```

# Verify TLS with openssl
In order to verify the secure communication and the exchange of the certificates without an amqp client - here is an example of how to use openssl to debug the TLS setup.
```
openssl s_client -connect localhost:5671 -cert guest.crt -key guest.key -CAfile localhost.crt
```

The parameters explained:
* localhost:5671 - server name and the port number
* -cert guest.crt - the certificate identifying the client
* -key guest.key - the private key of the client 
* -CAfile localhost.crt - when we have a self-signed server certificate, we must trust this servers certificate. This certificate goes in a trust store on java.