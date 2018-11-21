### Using the GUI
* Open GUI on http://localhost:8080
* From `Settings` click `Add QMF Console Connection`
* url: admin/admin@qpid-cpp
* name: qpid-cpp

### What we tried:
* nwEx as a headers exchange
* From inside the qpid-cpp container, using `qpid-send` and `qpid-receive` to send and receive directly from the queues/exchange. 

Create one queue and one exchange. Bind the queue to the exchange with a filter.
```
qpid-config -a admin/admin@localhost add queue test-out --durable
qpid-config -a admin/admin@localhost add exchange headers nwEx --durable
qpid-config -a admin/admin@localhost bind nwEx test-out '' any where1=NO
```

Test sending to the exchange once using a valid header, and once using an invalid header. 
The following should only be able to read one message from test-out: 

```
echo "Hello world" | qpid-send -b admin/admin@localhost:5672 -a nwEx -m 1 --content-stdin --property where1=NO
echo "Hello world" | qpid-send -b admin/admin@localhost:5672 -a nwEx -m 1 --content-stdin --property where1=SE
qpid-receive -b admin/admin@localhost:5672 -a test-out
```


### Works:
* Writing to a queue
* Reading from a queue
* Creating bindings on a queue (or so it seems).
* Header based routing is working.
* Writing to an exchange from a command line tool

### Doesn't work:
* Writing to an exchange from a Java client application (for example DebugClient writing to nwEx or InterchangeApp
writing to nwEx). Writing to an exchange gives us the following error:
```
javax.jms.InvalidDestinationException: Node not found: nwEx [condition = amqp:not-found]
	at org.apache.qpid.jms.provider.amqp.AmqpSupport.convertToException(AmqpSupport.java:153)
	at org.apache.qpid.jms.provider.amqp.AmqpSupport.convertToException(AmqpSupport.java:118)
	at org.apache.qpid.jms.provider.amqp.builders.AmqpResourceBuilder.handleClosed(AmqpResourceBuilder.java:185)
	at org.apache.qpid.jms.provider.amqp.builders.AmqpResourceBuilder.processRemoteClose(AmqpResourceBuilder.java:129)
	at org.apache.qpid.jms.provider.amqp.AmqpProvider.processUpdates(AmqpProvider.java:964)
	at org.apache.qpid.jms.provider.amqp.AmqpProvider.access$1800(AmqpProvider.java:105)
	at org.apache.qpid.jms.provider.amqp.AmqpProvider$15.run(AmqpProvider.java:823)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$201(ScheduledThreadPoolExecutor.java:180)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:293)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at java.lang.Thread.run(Thread.java:748)
```


### Takeaways:
* Writing to a queue and writing to an exchange is not the same