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
```
This method passes a reference of the TextMessage object to the isValid() method, and if the message 
is valid a new IxnMessage object is created with the data from the TextMessage object. 
The IxnMessage object is then passed to the method that does the message dispatching.

## Message validation
Message validation is handled when the message is read from the 'onramp' queue by the method
```
public boolean isValid(TextMessage message)
```

This method checks if the incoming text message is valid(has the required message headers and properties).

The message is validated on the following criteria: 
* Has a 'lat'
* Has a 'lon'
* Has a 'who'
* Has a 'userID'
* 'what' is not empty
* Message body is not empty

## Time To Live
Time to live is set by the IxnMessage constructor. If the ttl on the TextMessage object is less than or 
equal to 0, the IxnMessage object gets a default ttl of 1 day. If the the ttl is higher than 8 days, 
the ttl is set to 8 days. Otherwise the given ttl is kept on the message.
 
## Sending messages 
Messages are sent to the appropriate destination("test-out" or "dequeue") with the following method in IxnMessageProducer:

```
public void sendMessage(String destination, final IxnMessage message)
```

## Message duplication

Message duplication is done in the sendMessage() method. 

For each country and for each situation record type on the incoming IxnMessage, a new TextMessage 
object is created with the data from the IxnMessage. It is then sent with a call to the 
JmsTemplate method send().

If the list of countries or situation records belonging to the IxnMessage is zero, the (invalid) message is
not sent out.

## Known headers
See [known headers](https://github.com/NordicWayInterchange/interchange/wiki/Known-headers)