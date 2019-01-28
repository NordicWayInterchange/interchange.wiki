| Property name | Description | Required | Type |
| ------ | ----------- |:--------:|:--------:|
|who |This is the identifier for the datex message distributer. Obtained from the nationalIdentifier section of the datex document.| x | String |
|what |List of situation record types. This property should contain a list of all of the situation record types in the datex message separated by a comma. (“,”) The available record types are “Obstruction”, ”Works” and ”Conditions”.| x | String|
|lat |The latitude of the message. [1]| x | float|
|lon | The longitude of the  message. [1] | x | float |
|how |The type of data contained in the body of this message. In NordicWay, this property should be set to “datex2”.| |String|
|when |Timestamp of the message.| | What format is the timestamp ? xml iso|
|where1 |The code for the country that the incident occurred in. The codes used are in the same format as the country section in the datex message, i.e. ISO alpha-2|
|ttl| If “ttl” is absent, it is set to 86400000 milliseconds (1 day) and if greater than 691200000 milliseconds (8 days), it is set to 691200000 milliseconds.| | long|
|JMSXUserID|   | x| String|

|Header field | Description | Required | Type |
|-------------|-------------|:----------:|:------:|
|JMSExpiration| The sum of the time-to-live value specified by the client and the GMT at the time of the send or publish. If JMSExpiration is not set, is 0, the Interchange App automatically sets expiration values to 1 day. | x | long |

1. The fields *lat* and *lon* are used by the Interchange for doing filtering based on the geographical location of the incident. These values should be as precise as possible, but it is not required to exactly match the actual location, since incidents can be relevant for a larger area. The value can be obtained from locationForDisplay or coordinates under the groupOfLocations section in the datex document.