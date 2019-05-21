## Purpose
The purpose of the control channel is to enable nodes to exchange information and establish routing of messages. 

The control channel is used for mainly three purposes: 
### 1) Capability exchange
When a node joins the network it discovers its neighbours by posting its local capabilities to the neighbours. The receiving neighbour responds with their local capabilities. This is called the capability exchange.

![Capability Exchange](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/capability_exchange.png)

### 2) Subscription Request
After a successful capability exchange, a node can calculate its subscription to another node by finding the intersection of the local service provider subscriptions and the neighbouring node's capabilities. This intersection is the subscription request that the node posts to its neighbour. The neighbour responds with the same subscription request, but each subscription has a path and a status in addition to the selector. 

![Subscription Request](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/subscription_request.png)

### 3) Subscription Polling
After a successfully established subscription request, the node can follow up on the status of each subscription it has to a neighbour by polling the subscription status using the path returned by the neighbour. A subscription can be polled a maximum of 7 times before the node gives up and considers the subscription rejected.

![Subscription Polling](https://github.com/NordicWayInterchange/interchange/blob/federation-protocol/diagrams/polling_subscriptions_with_backoff.png)
