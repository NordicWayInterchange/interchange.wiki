# Nordic Way Interchange Norwegian edition

This wiki describes the architecture and functional operation of the Norwegian edition of the Interchange Node.

# Requirements

## Original requirements
The architecture of the Interchange is based on the following important
requirements
- Interoperable exchange and crowd sourcing of digital traffic information
related to traffic safety like hazards, road works
- Decoupling of actors
- Lightweight, primarily provide message routing between actors
- Geo based filters
- Standardized interfaces
- Transport security
- Possibility to deploy on a PaaS/IaaS/Native implementation.

## Additional requirements

See [non-functional requirements](https://github.com/NordicWayInterchange/interchange/wiki/Non-functional-requirements)

# User management

# Endpoints

# Message handling

## IxnMessage domain object
Incoming TextMessages are converted to a IxnMessage domain object to make handling the message easier.
Messages are read from the 'onramp' queue with the method
```
public void receiveMessage(TextMessage textMessage)
``


## Message validation
Message validation is handlet when the message is read from the 'onramp' queue by the method


```
public boolean isValid(TextMessage message)
```


is the InterchangeApp, which returns
true if the message is valid.  

The message is validated on the following criteria: 
* Has a 'lat'
* Has a 'lon'
* 'what' is not empty
* Message body is not empty
 
## Sending messages 
Valid messages are sent to the test-out message exchange with the following method in IxnMessageProducer:

```
public void sendMessage(final TextMessage textMessage, List<String> countries, List<String> situationRecordTypes)
```

Illegal messages are sent to the dead letter queue, 'dlqueue', with the following method in in IxnMessageProducer: 

```
public void dropMessage(final TextMessage textMessage)
```


## Message duplication

Message duplication is done in the sendMessage() method. 

This method assumes that the outgoing message is clean (irrelevant header fields have been removed)
and that ttl has been set. 

The result of the geolookup on the message is a list of countries.
The 'what' field in the message header is split on comma to produce a list of situation record types. 
These lists are given as arguments to the sendMessage() method. 

For each country and for each situation record type, the 'what' and 'where1' header fields of the 
original message are overwritten with the country and the situation type before the message is sent 
to the exchange. One message with two countries and two situation record types will result in four
messages being sent to the exchange. 

## Known headers
See [known headers](https://github.com/NordicWayInterchange/interchange/wiki/Known-headers)