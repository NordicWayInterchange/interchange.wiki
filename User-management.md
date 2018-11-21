# Client certificate-based authentication
One option is to use SSL Client certificate authentication. This uses the "[External Authentication Provider](https://qpid.apache.org/releases/qpid-broker-j-7.0.6/book/Java-Broker-Security.html#Java-Broker-Security-External-Provider)".
 
We have two options of identifying the authenticated user, either by the full DN of the client certificates' X500Principal, or only the CN (common name). We suggest using the CN, as this plays better with internal authorization controls, like ACL's.

The general idea is to have users that can send and receive messages separate from users that can maintain and configure the solution, in separate user groups. 

The actual capabilities of different groups and their members are described as ACL rules.

_Note_ **This means  that we have to generate each client certificate with a CN that matches the expected "who" header that the client is intended to send**. So, for example, a certificate for the NPRA would need to have a CN of "Norwegian 
Public Roads Administration".

## User groups

We are using two different levels of users, reflected in two groups:
1. Message-users. These are the user accounts used for sending and receiving messages on the system. Typically, each Roads Authority and Vendor using the system has its own account with a matching certificate. 
2. Administrators. User accounts for administering users, queues and other facets of the system. This is at the moment implemented as a local passwds-file. We need to change this either to a local file with salted, streched passwords, LDAP or some other solution, depending on the best match with existing systems for the customer.

In addidtion, each user in the message-users group will be given explicit rights to read from a dedicated out-queue.
 
## Initial testing

We need to test a few things, but in particular:
1. A user presenting a certificate not signed by the appropriate CA must not be able to send and receive messages, no matter the CN or other settings in the certificate. 
2. A valid user presenting a valid, signed certificate, but whose username is not in the correct user group, must not be able to send and receive messages.
3. A valid user presenting a valid, signed certificate, and whose user name is in the message-users user group, must 
   1. only be able to send messages to the onramp queue.
   2. only be able to read from their own, dedicated receive queue.
4. The user for the interchange application must be able to:
   1. consume messages from onramp.
   2. produce messages on nwEx
5. No other users than the interchange application user may be allowed to read from onramp and/or produce messages on nwEx. 

# Data store for users of the message broker
If we need a separate storage for users, it should be used as an Authentication provider in the message broker.
Must be a separate container. 
Admin client for the user storage is not included.

Must be lightweight, and a lookup of a user must perform well. Can be queried from the Interchange App.

|Field| description|
|----| ----|
|userId| assigned user name for the nordic way partner|
|who|This is the identifier for the  datex message distributer. Obtained from the nationalIdentifier section of the datex document.|
|mobile phone number| used to distribute password|

Optional fields

|Field| description|
|----| ----|
|out queue name| the queue name where messages to the nordic way partner is sent|
|out queue filter| filter between the exchange and the out queue|

The user certificates and public/private key pair is generated on the interchange.
User and password is generated. 
The username and public/private keypair is distributed as a password secured zip file.
The password is distributed over SMS.

On a longer term, users should be managed through a custom web application. 