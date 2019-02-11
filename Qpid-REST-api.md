All of the following calls were made using basic authentication. This should be changed. 


### 1. Creating a new queue
PUT or POST to `/api/latest/queue/<virtualhostnode name or id>/<virtualhost name or id>`

For example:
```
 curl -v -u interchange:12345678  --header "Content-Type: application/json" --request PUT --data '{"name":"test_queue", "durable":true}' http://localhost:8080/api/latest/queue/default/qpid.test.io/
```
Created a new queue on the broker called `test_queue`. 

### 2. Deleting all messages form a queue
```
curl -v -u interchange:12345678 --request POST --data '{}' http://localhost:8080/api/latest/queue/default/qpid.test.io/onramp/clearQueue
```

### 3. Binding a queue to an exchange
```
curl -v -u interchange:12345678 --request POST --data '{"destination":"test_queue", "bindingKey":"where1", "arguments":{"x-filter-jms-selector":"where1='NO'"}}' http://localhost:8080/api/latest/exchange/default/qpid.test.io/nwEx/bind
```

### 4. Updating a binding of a queue to an exchange
```
curl -v -u interchange:12345678 --request POST --data '{"destination":"test_queue", "bindingKey":"where1", "arguments":{"x-filter-jms-selector":"where1='SE'"}, "replaceExistingArguments":true}' http://localhost:8080/api/latest/exchange/default/qpid.test.io/nwEx/bind
```