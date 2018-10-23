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

# User management

# Endpoints

# Message handling

## Known headers

| Property name | Description | Required | Type |
| ------ | ----------- |:--------:|:--------:|
|who |This is the identifier for the datex message distributer. Obtained from the nationalIdentifier section of the datex document.| x | String |
|what |List of situation record types. This property should contain a list of all of the situation record types in the datex message separated by a comma. (“,”) The available record types are “Obstruction”, ”Works” and ”Conditions”.| x | String|
|lat |The latitude of the message. This field is used by the Interchange for doing filtering based on the geographical location of the incident. This value should be as precise as possible, but it is not required to exactly match the actual location, since incidents can be relevant for a larger area. The value can be obtained from locationForDisplay or coordinates under the groupOfLocations section in the datex document.| x | float|
| lon | The longitude of the  message. This field is used by the Interchange for doing filtering based on the geographical location of the incident. This value should be as precise as possible, but it is not required to exactly match the actual
location, since incidents can be relevant for a larger area. The value can be obtained from locationForDisplay or coordinates under the groupOfLocations section in the datex document. | x | float |
|how |The type of data contained in the body of this message. I NordicWay, this property should be set to “datex2”.| |String|
|when |Timestamp of the message.| | What format is the timestamp ? xml iso|
|where1 |The code for the country that the incident occurred in. The codes used are in the same format as the country section in the datex message, i.e. ISO alpha-2|


