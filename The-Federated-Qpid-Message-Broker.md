In order to support federation, the Qpid message broker has been extended with a new header exchange, `fedEx`. 

Incoming messages arrive on the `onramp` queue. The Interchange Application reads messages from `onramp` and validates them. If they are valid, the Interchange Application writes them to the `nwEx` header exchange. 

The `nwEx` has multiple queues connected to it. They are queues for local Service Providers and for neighbouring interchanges. The queues for neighbouring interchanges are created automatically by the Routing Configurer application when it finds subscribing neighbours in the database. The Routing Configurer then creates a queue for the subscribing interchange and binds it to `nwEx` using the selectors from the subscription.  

Validated messages that arrive on `nwEx` are then routed based on the message header to all queues where the binding pattern(selector) matches the header. 

![The Federated Qpid Architecture](https://github.com/NordicWayInterchange/interchange/blob/federation-master/diagrams/Exchange%20of%20federated%20messages.png)