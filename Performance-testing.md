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

When messages are sent continuously, the growth of latency as the number of messages increase indicates that there is a bottle neck somewhere where messages are piling up. 

One possible bottle neck is the interchange app. It is possible that the interchange app cannot read messages fast enough from `onramp`. To test this, we tried a different number of interchange apps, from 1 to 20, to see if this would lower the latency. In theory having several interchange apps to read from the `onramp` queue would mean that we could process a number of messages simultaneously.  As expected, scaling up from one to two interchange apps visibly improved the latency, and scaling to three and six interchange apps still had better latency than 1 interchange app. However, this improvement in latency was not linear, and the latency was in fact much worse if the number of interchange apps was very high. The lowest latency was achieved by using only two interchange apps. If this is because using two interchange apps is the most efficient, or if this was the number of interchange apps that worked best in the defined scenario, is difficult to tell and would require further experiments.

Scaling the number of interchange apps also lead to more variation in latency between adjacent messages. This is likely because the messages are read from onramp in the order they arrived, but because there are multiple interchange apps processing them, with various delay, they are not always given to the output exchange in the order they arrived. It can also indicate that the pods are competing for access to write to the exchange, causing some messages to have an increased delay. As shown in the graph, with a higher number of interchange apps in use there is greater variation in the order the messages arrive in, causing more noise in the graph. 

<table class="image">
<caption align="bottom">Comparing latency when scaling interchange app to 1, 2, 3, 6 and 20 pods</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/1_2_3_6_20_ixn.png">
</td></tr>
</table>

Another possible bottle neck is the PostGIS database since each message lat/lon has to be queried against the database. When sending 2000 messages continuously, around 25% of the queries took longer than 10 ms to complete. A concern was that the interchange apps were competing for access to the database, and in an attempt to combat this we tried to scale the number of PostGIS pods. Based on our experiments, 1 PostGIS database performed very similar to having no PostGIS database, as shown by the small distance between them in the graph. However, scaling up to three PostGIS pods increased the latency. Again, there seems to be no direct relationship between scaling the PostGIS service and lowered latency. 

An increase in the amount of postgis pods also lead to higher variation in the latency between adjacent messages, compared to having no PostGIS or one PostGIS.  This further indicates that there is something blocking the services as they are scaled up.

<table class="image">
<caption align="bottom">Comparing latency when using 0, 1 and 3 postgis pods</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/0_1_3_postgis.png">
</td></tr>
</table>

Increasing the memory of Qpid also seems to have had a positive effect on the latency. 
The default memory of Qpid is 1.5 GB, and so we also experimented with 6GB and 12GB. 


<table class="image">
<caption align="bottom">Comparing latency when using qpid with default (1.5 GB), 6 GB or 12 GB memory</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/0_6_12_gb_memory.png">
</td></tr>
</table>

Since the shape of many of our plots was very ‘staircase’-like, we had a suspicion that the Qpid garbage collector might be playing a role in our latency measures. We therefore also experimented with a different garbage collector than the Qpid standard. This also seems to have had a positive effect on latency. 

<table class="image">
<caption align="bottom">Comparing latency when using Qpid default garbage collector or G1</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/default_g1_gc.png">
</td></tr>
</table>


In an attempt to find the optimal combination of variables, we tried to combine the best results of all the scenarios into a new scenario and test latency against this. This did not do better than any of the scenarios we had previously tried, and in fact did worse than many. This shows that the combination of variables is important, and that further experiments can be done on this. Notice that the combination of all the best scenarios is represented by the blue line. 

<table class="image">
<caption align="bottom">Comparing the best performing scenarios</caption>
<tr><td>
<img src="https://github.com/NordicWayInterchange/interchange/blob/ytelsestesting/graphs/best_of_the_best.png">
</td></tr>
</table>


### Send 1 message, receive 1 message, 2000 times

Running this scenario with one client does not reveal any performance issues, hence the tuning does not give a notable effect. The median latency lies between 55 and 62 ms when running with different tuning options. 

The test can be expanded to run multiple clients simultaneously from different client machines.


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





### Send 1 message, receive 1 message, 2000 times
Next Datex message is sent after the previous message is received using the `ixn-dev` environment.

|Variables    |Test scenario|Status|Average of 5 runs|
|-------------|-------------|------|-----------------|
| 1 ixn |1 ixn, default GC, default memory | Done | min: 50 ms<br> max: 806 ms<br> avg: 61.0794 ms<br> median: 59.0 ms<br> message loss: 0 |
| 3 ixn |3 ixn, default GC, default memory | Done | min: 50 ms<br> max: 814 ms<br> avg: 65.2151 ms<br> median: 60.0 ms<br> message loss: 0 |
| No postgis |1 ixn, default GC, default memory | Done | min: 49 ms<br> max: 2879 ms<br> avg: 68.2519 ms<br> median: 55.0 ms <br> message loss: 0 |
| UseG1GC | 1 ixn, G1 GC, default memory | Done | min: 52 ms <br>max: 666 ms <br>avg: 64.4221 ms <br>median: 62.0 ms <br> message loss: 0 |













