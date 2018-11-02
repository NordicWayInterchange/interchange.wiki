# Background
Datex nodes for a RTA (Road Traffic Authority) will produce 1-2 messages per minute per country.
Typical message size of one Datex2 message is 20 kB.

When road side equipment is connected to the interchange node, the message volume will rise significantly.

# GDPR 
The interchange does not process personal information. 
The partners of the interchange node is responsible for _not_ sending personal information to the node.

# Non-functional requirements

The Interchange Node should focus on delivery guaranty, but also strive to keep latency low.
The latency will be measured on the server as the time between a message is written to the onramp-queue, and when the message is delivered to the out-queue for a partner.

Persistent messages will increase delivery guaranty between broker restarts, but will lead to higher latency.

Processing of messages in the Interchange App will not use transactions when reading from the onramp-queue.
Non-transactional is chosen to support multiple instances of the Interchange App, and to keep the latency low.
If the processing of the message fails, the message headers and body will be logged. 

The project shall report how much persisting messages and using transactions will influence latency.

The message broker will consume memory while distributing messages to the partners. To cope with the message consumption, the size of the out-queues to the partners must be limited.
The existing node uses time-to-live limits to limit the queue sizes. This makes the message delivery predictable for the partners, but the current ttl scheme is subject for discussion when new business cases with higher message load is introduced.

Provisioning of queues and users: The first version of the node is limited to using the QPID admin tool.

# Aim

The goal for the Interchange Node is to process 
* 2000 messages per second
* latency lower than 50 milliseconds
* 1 million messages within 15. minutes where time-to-live (ttl) is set to 1 minute.

The project will use one instance of the message broker.
