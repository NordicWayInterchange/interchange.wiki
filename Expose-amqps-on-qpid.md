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

# Authentication provider 
Add a new authentication provider. 

| Field | Value |
| ---- | ---- |
| Name | clientCerts |
| Type | External | 
| Use full DN | false |

# Port
| Field | Value |
| ---- | ---- |
| Name | AMQPS |
| Port Type | AMQP |
| Port Number | 5671 |
| Protocols | AMQP_0_9, AMQP_0_10, AMQP_0_9_1, AMQP_0_8, AMQP_1_0 |
| Authentication Provider | clientCerts |
| Binding address |* |
| Transports |TCP, SSL|
| Maximum number of connections | |
| Key Store | localhost |
| Need SSL Client Certificate | true |
| Want SSL Client Certificate | false |
| Client Certificate Recorder | |
| Trust Stores | truststore |