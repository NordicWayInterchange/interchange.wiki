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

### Results

Finally we compared the latency of using the geohash to using a PostGIS lookup, and we were pleasantly surprised to see that the geohash seems faster. However, we have no logical explanation for why doing geo lookups agains one PostGIS database was faster than when the countries were hard-coded. There are many variables and explanations (cluster resources, read/write contention on Qpid, messages queuing up in Qpid) for such latency, and would require further testing to get to the bottom of.


![](https://github.com/NordicWayInterchange/interchange/blob/geohash/graphs/geohash_postgis.png)

### Data

<b> Note that the performance test using geohash was performed with only 1 ixn running. This should be tested with 3 ixn pods like in the other scenarios.</b>

|Variables    |Test scenario|Status|Average of 5 runs|
|-------------|-------------|------|-----------------|
| No postgis  |3 ixn, default GC, default memory | Done | min: 540.6 ms <br> max: 14037.2 ms <br> avg: 9771.8612 ms <br> median: 11327.2 ms <br> message loss: 0 |
| One postgis  |3 ixn, default GC, default memory | Done | min: 166.4 ms <br> max: 12333.4 ms <br> avg: 8554.8824 ms <br> median: 9894.4 ms <br> message loss: 0 |
| Three postgis  |3 ixn, default GC, default memory | Done | min: 747.8 ms <br> max: 16339.0 ms <br> avg: 10893.5151 ms <br> median: 11779.5 ms <br> message loss: 0 |
| Geohash  |1 ixn, default GC, default memory | Done | min: 122.6 ms <br> max: 12868.6 ms <br> avg: 7476.2573 ms <br> median: 7100.1 ms <br> message loss: 0 |