After generating the server key store and trust store, it is time to set up the secure amqp port.
Here are the steps necessary for exposing the amqps protocol.

http://localhost:8080/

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
