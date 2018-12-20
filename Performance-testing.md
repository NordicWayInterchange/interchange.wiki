Two scripts have been written to parse the logfiles. 

`interchange_performance.py` outputs statistics for the interchange logs

`postgis_performance.py` outputs statistics for the postgis logs. Note that the postgis logs only log queries that took longer than 10 ms to finish. 


## What we will test

Scenarios:
- Sending 2000 messages sequential
- Send 1 message, receive 1 message, 2000 times. 

Variables:
- Increase qpid memory to 6 G
- Increase qpid memory to 12 G
- Persistent queues
- Scaling the system; 1 ixn
- Scaling the system; 3 ixn 
- Scaling the system; 6 ixn
- Scaling the system; 20 ixn. 
- Without gis 
- With gis 
- With different Java garbage collectors

<table>

<tr><th>Sending 2000 messages sequential </th><th>Send 1 message, receive 1 message, 2000 times.</th></tr>
<tr><td> 

| What are we testing              | Status |
|----------------------------------|--------|
| Increase qpid memory to 6 G      |        |
| Increase qpid memory to 12 G     |        |
| Persistent queues                | Done; using 3 ixn       |
| Scaling the system; 1 ixn        | Done   |
| Scaling the system; 3 ixn        | Done   |
| Scaling the system; 6 ixn        | Done   |
| Scaling the system; 20 ixn       | Done   |
| Without gis                      |        |
| With gis                         |        |

</td>

<td>

| What are we testing              | Status |
|----------------------------------|--------|
| Increase qpid memory to 6 G      |        |
| Increase qpid memory to 12 G     |        |
| Persistent queues                |        |
| Scaling the system; 1 ixn        | Testing   |
| Scaling the system; 3 ixn        |        |
| Scaling the system; 6 ixn        |        |
| Scaling the system; 20 ixn       |        |
| Without gis                      |        |
| With gis                         |        |

</td></tr>
</table>


|Variables    |Test scenario|Status|Average of 5 runs|
|-------------|-------------|------|-----------------|
| No postgis  |3 ixn, default GC, default memory | Done | min: 540.6 ms <br> max: 14037.2 ms <br> avg: 9771.8612 ms <br> median: 11327.2 ms <br> message loss: 0 |
| 1 postgis   | 3 ixn, default GC, default mem, 1 postgis | Done | min: 166.4 ms <br> max: 12333.4 ms <br> avg: 8554.8824 ms <br> median: 9894.4 ms <br> message loss: 0 |
| 3 postgis   | 3 ixn, default GC, default mem, 3 postgis | Done | min: 747.8 ms <br> max: 16339.0 ms <br> avg: 10893.5151 ms <br> median: 11779.5 ms <br> message loss: 0 |
| Qpid default memory | 3 ixn, default GC, default mem, 1 postgis | Done | min: 1291.0 ms <br> max: 17185.0 ms <br> avg: 10884.2971 ms <br> median: 11421.3 ms <br> message loss: 0 |





## Results


### 2000 messages, sent continuously
Increasing the number of interchange apps seems to give a clear improvement from 1 to 3 interchange apps, but from 3 to 6 there is no improvement, and in fact using 6 interchange apps seems to do worse than 3 interchange apps. Increasing form 6 to 20 interchange apps considerably worsened the latency. 


 


The latency seems to be the same(at least very similar) for persistent and non-persistent queues. 
