## Components

![The federated interchange node](https://user-images.githubusercontent.com/42041699/65042410-16d6bf80-d959-11e9-9f1d-603680b928ad.png)


### Interchange App

Enriches messages with a country code based on the latitude and longitude, and duplicates them if the coordinate maps to more than one country.

### Neighbour Discoverer
An http client that is responsible for discovering new interchanges and performing capability exchange and subscription requests. 

* Performs capability exchange with neighbouring interchanges with unknown capabilities, and receives the capabilities of the neighbour in the post response. 
* Posts subscription requests to remote neighbours and follows up on these by polling for the status of the subscriptions.
* Monitors the intersection of local service provider capabilities and subscriptions with remote interchange capabilities and subscriptions, and posts updated capabilities and subscription requests to neighbours when this intersection changes. 
* Actively maintains an up-to-date representation of the network. 
* Communicates with the Neighbour Server on remote nodes. 

### Neighbour Server
An http server that serves information to neighbouring interchanges and updates information about the network of interchanges. 

* Receives capabilities of neighbouring interchanges and responds with local capabilities. 
* Receives subscription requests from neighbouring interchanges and validates them.
* Serves the status of subscription requests made by other interchanges to local capabilities.

### Database
The central integration point of all the interchange modules. Stores information about neighbouring interchanges and local service providers. 

### Routing Configurer
Configures the message broker to create queues for remote subscriptions and updates the database when a queue with a subscription has been established and is ready to serve data.

### Message Forwarder
Reads messages of a subscriber queue created for a remote interchange, and forwards them to an exchange dedicated to federated messages on the remote interchange.

### Onboarding Server
TODO

### Message broker: Apache qpid

In order to support federation, the Qpid message broker has been extended with a new header exchange, `fedEx`. 

Incoming messages arrive on the `onramp` queue. The Interchange Application reads messages from `onramp` and validates them. If they are valid, the Interchange Application writes them to the `nwEx` header exchange. 

The `nwEx` has multiple queues connected to it. They are queues for local Service Providers and for neighbouring interchanges. The queues for neighbouring interchanges are created automatically by the Routing Configurer application when it finds subscribing neighbours in the database. The Routing Configurer then creates a queue for the subscribing interchange and binds it to `nwEx` using the selectors from the subscription.  

Validated messages that arrive on `nwEx` are then routed based on the message header to all queues where the binding pattern(selector) matches the header. 

![The Federated Qpid Architecture](https://github.com/NordicWayInterchange/interchange/blob/federation-master/diagrams/federated_node.png)