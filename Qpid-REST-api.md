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


## ACL 

### 1. Create a new group member in an existing group
POST to `http://localhost:32872/api/latest/groupmember/default/messaging-users`
Body
```json
{	
	"name":"my_new_user"
}
```

### 2. Adding a user to the ACL
GET the ACL - add the new rules
What you post replaces the old ACL

`http://localhost:32874/api/latest/virtualhostaccesscontrolprovider/default/local.itsinterchange.eu/default`

Allows user `my_new_user` access to the queue `king_harald`:
```json
{
	"rules": [{
		"objectType": "QUEUE",
		"identity": "my_new_user",
		"operation": "ACCESS",
		"outcome": "ALLOW_LOG",
		"attributes": {
			"NAME": "king_harald"
		}
	}]
}
```

