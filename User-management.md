# Data store for users of the message broker
The data storage for users must be used as an Authentication provider in the message broker.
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