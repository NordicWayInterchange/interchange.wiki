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







## Results


### 2000 messages, sent continuously
Increasing the number of interchange apps seems to give a clear improvement from 1 to 3 interchange apps, but from 3 to 6 there is no improvement, and in fact using 6 interchange apps seems to do worse than 3 interchange apps. Increasing form 6 to 20 interchange apps considerably worsened the latency. 

Comparing 1ixn and 3ixn      |  Comparing 1ixn, 3ixn and 6ixn
:---------------------------:|:-------------------------------:
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/compare_1ixn_3ixn.png" width="500" height="350"/>  |  <img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/compare_1ixn_3ixn_6ixn.png" width="550" height="350"/>

Comparing 1ixn, 3ixn, 6ixn and 20ixn  |  Comparing 
:------------------------------------:|:-------------------------:
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/compare_1ixn_3ixn_6ixn_20ixn.png" width="500" height="350"/>  |  comparing

 


The latency seems to be the same(at least very similar) for persistent and non-persistent queues. 
