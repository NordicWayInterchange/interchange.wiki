## Purpose
The purpose of the control channel is to enable nodes to exchange information and establish routing of messages. 

The control channel is used for mainly three purposes: 
1) Capability exchange
2) Subscription Request
3) Polling for subscription status 

When a new neighbour is discovered in the network, the neighbour-discoverer component of the node initiates communication with the neighbour-server component of the newly discovered neighbour, and performs these steps. Each step must be completed before the next one can begin. 

<img src="https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/neighbour_communication.png" width="650" height="1000" />


### 1) Capability exchange
Happens when a node discovers a new neighbour through a DNS lookup. An interchange discovers its neighbours by posting its local capabilities to the neighbours to let them know which types of data it is capable of delivering. The receiving neighbour responds with their local capabilities. This is called the capability exchange.

![Capability Exchange](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/capability_exchange.png)

### 2) Subscription Request
After a successful capability exchange, a node can calculate its subscription to another node by finding the intersection of the local service provider subscriptions and the neighbouring node's capabilities. This intersection is the subscription request that the node posts to its neighbour. The neighbour responds with the same subscription request, but each subscription has a path and a status in addition to the selector. 

![Subscription Request](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/subscription_request.png)

### 3) Subscription Polling
After a successfully established subscription request, the node can follow up on the status of each subscription it has to a neighbour by polling the subscription status using the path returned by the neighbour. A subscription can be polled a maximum of 7 times before the node gives up and considers the subscription rejected.

![Subscription Polling](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/polling_subscriptions_with_backoff.png)
