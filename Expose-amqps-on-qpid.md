After generating the server key store and trust store, it is time to set up the secure amqp port.
[(generate certificates)](https://github.com/NordicWayInterchange/interchange/wiki/Secure-communication)

Here are the steps necessary for exposing the amqps protocol.

Use the qpid management console (http://localhost:8080/)

# Trust store
| Field | Value |
| ---- | ---- |
| Name | truststore |
| Type | FileTrustStore |
| Message Source | false |
| Trust Anchor Validity Enforced | false |
| Peers only | false | 
| Java trust store type | jks | 
| Trust manager factory algorithm | |


# Key store
| Field | Value |
| ---- | ---- |
| Name | localhost |
| Type | FileKeyStore |
| Certificate alias | todo "1" <the alias selected> | 
| Java key store type | pkcs12 |
| Key manager factory algorithm | |