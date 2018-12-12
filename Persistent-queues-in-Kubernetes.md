
The qpid pod persists messages that have not yet been delivered in the message db located in `/work/vhostname/messages`.

Because of the way the message database is configured by qpid, only one process can read/write to the database at a time. 

A problem occurs when a client sends some messages to the broker that are stored in the database. If the pod is killed, the messages are safely stored on the persistent volume in kubernetes. However, because only one process can access the database, a lock file is created. When kubernetes spins up a new qpid-pod, it tries to load the messages from the message database, but cannot access it because of the lock file created by the previous qpid-pod. To access the stored messages the `.lck` files must be deleted, and the pod restarted. Then it will load all the messages into the right queues perfectly.

Our solution was to delete the `.lck` files on the startup of a new qpid pod. The files are deleted by the qpid `entrypoint.sh` if they exist.  


If the `.lck` files are not deleted when a new qpid-pod is started, we get the following exception from the qpid-broker: 
```bash
org.apache.qpid.server.configuration.IllegalConfigurationException: Cannot open virtual host message store:(JE 7.4.5) /work/interchange-ida.nordic-way.io/messages The environment cannot be locked for single writer access. ENV_LOCKED: The je.lck file could not be locked. Environment is invalid and must be closed.
	at org.apache.qpid.server.virtualhost.AbstractVirtualHost.validateMessageStoreCreation(AbstractVirtualHost.java:562)
	at org.apache.qpid.server.virtualhost.AbstractVirtualHost.onValidate(AbstractVirtualHost.java:397)
	at org.apache.qpid.server.model.AbstractConfiguredObject.doValidation(AbstractConfiguredObject.java:1203)
	at org.apache.qpid.server.model.AbstractConfiguredObject$1.execute(AbstractConfiguredObject.java:587)
	at org.apache.qpid.server.model.AbstractConfiguredObject$1.execute(AbstractConfiguredObject.java:576)
	at org.apache.qpid.server.model.AbstractConfiguredObject$2.execute(AbstractConfiguredObject.java:637)
	at org.apache.qpid.server.model.AbstractConfiguredObject$2.execute(AbstractConfiguredObject.java:630)
	at org.apache.qpid.server.configuration.updater.TaskExecutorImpl$TaskLoggingWrapper.execute(TaskExecutorImpl.java:248)
	at org.apache.qpid.server.configuration.updater.TaskExecutorImpl$CallableWrapper$1.run(TaskExecutorImpl.java:320)
	at java.security.AccessController.doPrivileged(Native Method)
	at javax.security.auth.Subject.doAs(Subject.java:360)
	at org.apache.qpid.server.configuration.updater.TaskExecutorImpl$CallableWrapper.call(TaskExecutorImpl.java:313)
	at com.google.common.util.concurrent.TrustedListenableFutureTask$TrustedFutureInterruptibleTask.runInterruptibly(TrustedListenableFutureTask.java:111)
	at com.google.common.util.concurrent.InterruptibleTask.run(InterruptibleTask.java:58)
	at com.google.common.util.concurrent.TrustedListenableFutureTask.run(TrustedListenableFutureTask.java:75)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at org.apache.qpid.server.bytebuffer.QpidByteBufferFactory.lambda$null$0(QpidByteBufferFactory.java:464)
	at java.lang.Thread.run(Thread.java:745)
Caused by: com.sleepycat.je.EnvironmentLockedException: (JE 7.4.5) /work/interchange-ida.nordic-way.io/messages The environment cannot be locked for single writer access. ENV_LOCKED: The je.lck file could not be locked. Environment is invalid and must be closed.
	at com.sleepycat.je.log.FileManager.<init>(FileManager.java:378)
	at com.sleepycat.je.dbi.EnvironmentImpl.<init>(EnvironmentImpl.java:601)
	at com.sleepycat.je.dbi.EnvironmentImpl.<init>(EnvironmentImpl.java:487)
	at com.sleepycat.je.dbi.DbEnvPool.getEnvironment(DbEnvPool.java:192)
	at com.sleepycat.je.Environment.makeEnvironmentImpl(Environment.java:267)
	at com.sleepycat.je.Environment.<init>(Environment.java:252)
	at com.sleepycat.je.Environment.<init>(Environment.java:222)
	at org.apache.qpid.server.store.berkeleydb.StandardEnvironmentFacade.<init>(StandardEnvironmentFacade.java:146)
	at org.apache.qpid.server.store.berkeleydb.StandardEnvironmentFacadeFactory.createEnvironmentFacade(StandardEnvironmentFacadeFactory.java:89)
	at org.apache.qpid.server.store.berkeleydb.BDBMessageStore.openMessageStore(BDBMessageStore.java:79)
	at org.apache.qpid.server.virtualhost.AbstractVirtualHost.validateMessageStoreCreation(AbstractVirtualHost.java:558)
	... 18 common frames omitted
```


Deleting the `.lck` files seems to solve our issue. 