## Components

![Federated Interchange Architecture](https://raw.githubusercontent.com/NordicWayInterchange/interchange/federation-master/diagrams/interchange_architecture.jpg)

### Interchange App

Enriches messages with a country code based on the latitude and longitude, and duplicates them if the coordinate maps to more than one country.

### Message Broker
Apache Qpid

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
