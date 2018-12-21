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

## Results


### 2000 messages, sent continuously
Increasing the number of interchange apps seems to give a clear improvement from 1 to 3 interchange apps, but from 3 to 6 there is no improvement, and in fact using 6 interchange apps seems to do worse than 3 interchange apps. Increasing form 6 to 20 interchange apps considerably worsened the latency. 



<table class="image">
<caption align="bottom">Comparing latency when using 0, 1 and 3 postgis pods</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/0_1_3_postgis.png">
</td></tr>
</table>

<table class="image">
<caption align="bottom">Comparing latency when using qpid with default (1.5 GB), 6 GB or 12 GB memory</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/0_6_12_gb_memory.png">
</td></tr>
</table>

<table class="image">
<caption align="bottom">Comparing latency when scaling interchange app to 1, 2, 3, 6 and 20 pods</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/1_2_3_6_20_ixn.png">
</td></tr>
</table>

<table class="image">
<caption align="bottom">Comparing latency wen using Qpid default garbage collector or G1</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/default_g1_gc.png">
</td></tr>
</table>


## Data 
### Continuous sending 
Datex message sent continuously to the `ixn-test` environment. 

|Variables    |Test scenario|Status|Average of 5 runs|
|-------------|-------------|------|-----------------|
| No postgis  |3 ixn, default GC, default memory | Done | min: 540.6 ms <br> max: 14037.2 ms <br> avg: 9771.8612 ms <br> median: 11327.2 ms <br> message loss: 0 |
| 1 postgis   | 3 ixn, default GC, default mem, 1 postgis | Done | min: 166.4 ms <br> max: 12333.4 ms <br> avg: 8554.8824 ms <br> median: 9894.4 ms <br> message loss: 0 |
| 3 postgis   | 3 ixn, default GC, default mem, 3 postgis | Done | min: 747.8 ms <br> max: 16339.0 ms <br> avg: 10893.5151 ms <br> median: 11779.5 ms <br> message loss: 0 |
| Qpid default memory | 3 ixn, default GC, default mem, 1 postgis | Done | min: 1291.0 ms <br> max: 17185.0 ms <br> avg: 10884.2971 ms <br> median: 11421.3 ms <br> message loss: 0 |
| Qpid 6GB memory | 3 ixn, default GC, 6G memory, 1 postgis | Done | min: 1307.0 ms <br> max: 19461.8 ms <br> avg: 11983.6293 ms <br> median: 11953.6 ms <br> message loss: 0 |
| Qpid 12 GB memory | 3 ixn, default GC, 12G memory, 1 postgis | Done | min: 1315.6 ms <br> max: 13239.0 ms <br> avg: 8831.4873 ms <br> median: 9552.6 ms <br> message loss: 0 |
| Qpid Default gc | 3 ixn, default GC, default mem, 1 potsgis | Done | min: 1291.0 ms <br> max: 17185.0 ms <br> avg: 10884.2971 ms <br> median: 11421.3 ms <br> message loss: 0 |
| Qpid G1 gc | 3 ixn, G1 GC, default mem, 1 posgis | Done | min: 943.0 ms <br> max: 12344.4 ms <br> avg: 8090.2474 ms <br> median: 8672.2 ms <br> message loss: 0 |
| 1 interchange pod | 1 ixn, default GC, default mem, 1 postgis | Done | min: 772.2 ms <br> max: 28176.8 ms <br> avg: 14937.8487 ms <br> median: 14510.8 ms <br> message loss: 0 |
| 2 interchange pods | 2 ixn, default GC, default mem, 1 postgis | Done | min: 147.0 ms <br> max: 14670.4 ms <br> avg: 8631.0004 ms <br> median: 8612.2 ms <br> message loss: 0 |
| 3 interchange pods | 3 ixn, default GC, default mem, 1 postgis | Done | min: 166.2 ms <br> max: 16325.0 ms <br> avg: 10311.0847 ms <br> median: 10704.3 ms <br> message loss: 0 |
| 6 interchange pods | 6 ixn, default GC, default mem, 1 postgis | Done | min: 412.8 ms <br> max: 18222.4 ms <br> avg: 11769.4017 ms <br> median: 12805.6 ms <br> message loss: 0 |
| 20 interchange pods | 20 ixn, default GC, default mem, 1 postgis | Done | min: 4500.4 ms <br> max: 27244.0 ms <br> avg: 18662.2623 ms <br> median: 19691.8 ms <br> message loss: 0 |














