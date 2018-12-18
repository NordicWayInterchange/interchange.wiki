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

The latency seems to be the same for persistent and non-persistent queues. 








### Testing against ixn-test release, fixed lat/lon
| Results  (in ms)                                                     | Messages received | Lat/lon    |
|----------------------------------------------------------------------|-------------------|------------|
| Min: 923<br> Max: 13720 <br> Median: 10123.5 <br> Mean: 9508.844 | 2000              | 63.0, 10.0 |
| Min: 121 <br> Max: 10954 <br> Median: 8185.5 <br> Mean: 7620.091 | 2000              | 63.0, 10.0 |
| Min: 107 <br> Max:12230 <br> Median:9030 <br> Mean:8134.187      | 2000              | 63.0, 10.0 |
| Min: 111 <br> Max: 11517 <br> Median: 8847.5  <br> Mean:7726.171 | 2000              | 63.0, 10.0 |
| Min: 112 <br> Max: 10578 <br> Median: 7991.5 <br> Mean: 6970.889 | 2000              | 63.0, 10.0 |



### Testing against ixn-test release, random lat/lon
| Results                                                             | Messages received | Lat/lon        |
|---------------------------------------------------------------------|-------------------|----------------|
| Min: 202 <br> Max: 12791 <br> Median: 8511 <br> Mean: 8023.458      | 2000              | Random lat/lon |
| Min: 127 <br> Max: 12037 <br> Median: 8501  <br> Mean: 7989.931     | 2000              | Random lat/lon |
| Min: 114 <br> Max: 13606 <br> Median: 10564 <br> Mean: 9418.777     | 2000              | Random lat/lon |
| Min: 108 <br> Max: 18397 <br> Median: 14359.5 <br> Mean: 12371.17   | 2000              | Random lat/lon |
| Min: 147 <br> Max: 14456 <br> Median: 10932 <br> Mean: 9433.734     | 2000              | Random lat/lon |


### Complete logs for test against ixn-test, 3 ixn, 3 postgis
| Total send-receive                              | Interchange app message processing                                                | Postgis lookup                                                                                                            |
|--------------------------------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Min: 4359 <br> Max: 21341 <br> Median: 12754 <br> Mean: 12881.4 | min: 4 ms <br> max: 817 ms <br> avg: 10.6069277108 ms <br> median: 8.0 ms   | Number of loglines: 10 <br> min: 10.214 ms <br> max: 75.376 ms <br> avg: 19.7862 ms <br> median: 12.238 ms           |
|                                                  | min: 5 ms <br>  max: 329 ms <br>  avg: 8.90440060698 ms <br> median: 7.0 ms | Number of loglines: 453 <br> min: 10.097 ms <br>  max: 322.761 ms <br>  avg: 17.3676953642 ms <br> median: 14.715 ms |
|                                                  | min: 6 ms <br> max: 673 ms <br> avg: 18.6336779911 ms <br> median: 16.0 ms  | Number of loglines: 40 <br> min: 10.038 ms <br> max: 60.794 ms <br>  avg: 14.441825 ms <br> median: 12.523 ms        |
