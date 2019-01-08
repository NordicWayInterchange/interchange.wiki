We decided to change out the PostGIS lookup with geohashes to route messages from a specific area to an interested subscriber. 

This change involved changing several parts of the system. In Interchange app the PostGIS lookup was removed and replaced with a method call that converts a lat lon pair to a geohash String. The geohash was then set in a new header field on the message, called 'geohash', that is 12 characters in length. 

Qpid also had to be updates to have geohashes as filters on the output queues. This meant that instead of inspecting the 'where1' filed, the 'geohash' field is inspected instead. Messages are routed based on the geohash, and subscribers with a wider geohash(fewer characters) recieve more messages than subscribers with a more spesific geohash (longer geohash with more characters). 

This means that a partner can subscribe to information from a specific area, big or small, but it also means that in order to cover a larger area (for example a country) the user might need several filters on their output queue. Her is an example of some filters configured for geohashes: 

```json
"durableBindings": [
        {
          "arguments": {
            "x-filter-jms-selector": "(geohash LIKE 'u5pn7%') OR (geohash LIKE 'u6800%')"
          },
          "bindingKey": "geohash",
          "destination": "NO-out"
        },
        {
          "arguments": {
            "x-filter-jms-selector": "geohash LIKE '%'"
          },
          "bindingKey": "geohash",
          "destination": "test-out"
        },
```


Finally we compared the latency of using the geohash to using a PostGIS lookup, and we were pleasantly surprised to see that the geohash seems faster. However, we have no logical explanation for why doing geo lookups agains one PostGIS database was faster than when the countries were hard-coded. There are many variables and explanations (cluster resources, read/write contention on Qpid, messages queuing up in Qpid) for such latency, and would require further testing to get to the bottom of.


![](https://github.com/NordicWayInterchange/interchange/blob/geohash/graphs/geohash_postgis.png)

Data
