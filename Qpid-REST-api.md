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


## Automatically updating groups and ACL 

### 1. Create a new group member in the existing group `messaging-users`
POST to `http://localhost:32872/api/latest/groupmember/default/messaging-users`
Body
```json
{	
	"name":"my_new_user"
}
```

### 2. Adding a user to the ACL with specific rights

GET the existing ACL from qpid

GET from `http://localhost:32874/api/latest/virtualhostaccesscontrolprovider/default/local.itsinterchange.eu/default`

```json
{
    "id": "0854e8ae-2c43-4143-8313-00790a11bfcd",
    "name": "default",
    "type": "RuleBased",
    "desiredState": "ACTIVE",
    "state": "ACTIVE",
    "durable": true,
    "lifetimePolicy": "PERMANENT",
    "defaultResult": "DENIED",
    "lastOpenedTime": 1561015857556,
    "priority": 10,
    "rules": [
        {
            "objectType": "ALL",
            "identity": "administrators",
            "operation": "ALL",
            "outcome": "ALLOW_LOG",
            "attributes": {}
        },
        {
            "objectType": "ALL",
            "identity": "interchange",
            "operation": "ALL",
            "outcome": "ALLOW_LOG",
            "attributes": {}
        },
        {
            "objectType": "EXCHANGE",
            "identity": "messaging-users",
            "operation": "PUBLISH",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "ROUTING_KEY": "onramp",
                "NAME": ""
            }
        },
        {
            "objectType": "EXCHANGE",
            "identity": "messaging-users",
            "operation": "PUBLISH",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "fedEx"
            }
        },
        {
            "objectType": "VIRTUALHOST",
            "identity": "messaging-users",
            "operation": "ACCESS",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "local.itsinterchange.eu"
            }
        },
        {
            "objectType": "QUEUE",
            "identity": "king_harald",
            "operation": "CONSUME",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "king_harald"
            }
        },
        {
            "objectType": "ALL",
            "identity": "ALL",
            "operation": "ALL",
            "outcome": "DENY_LOG",
            "attributes": {}
        }
    ],
    "createdTime": 1561015856758
}
```

Edit the ACL to include your new rule, and post it to qpid. What you post replaces the old ACL.
Allows user `my_new_user` access to the queue `king_harald` by adding it to the list of rules:

POST to `http://localhost:32874/api/latest/virtualhostaccesscontrolprovider/default/local.itsinterchange.eu/default`
```json
"rules": [
        {
            "objectType": "ALL",
            "identity": "administrators",
            "operation": "ALL",
            "outcome": "ALLOW_LOG",
            "attributes": {}
        },
        {
            "objectType": "ALL",
            "identity": "interchange",
            "operation": "ALL",
            "outcome": "ALLOW_LOG",
            "attributes": {}
        },
        {
            "objectType": "EXCHANGE",
            "identity": "messaging-users",
            "operation": "PUBLISH",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "ROUTING_KEY": "onramp",
                "NAME": ""
            }
        },
        {
            "objectType": "EXCHANGE",
            "identity": "messaging-users",
            "operation": "PUBLISH",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "fedEx"
            }
        },
        {
            "objectType": "VIRTUALHOST",
            "identity": "messaging-users",
            "operation": "ACCESS",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "local.itsinterchange.eu"
            }
        },
        {
            "objectType": "QUEUE",
            "identity": "king_harald",
            "operation": "CONSUME",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "king_harald"
            }
        },
        {
            "objectType": "ALL",
            "identity": "ALL",
            "operation": "ALL",
            "outcome": "DENY_LOG",
            "attributes": {}
        },
        {
            "objectType": "QUEUE",
            "identity": "my_new_user",
            "operation": "CONSUME",
            "outcome": "ALLOW_LOG",
            "attributes": {
                "NAME": "king_gustaf"
            }
        }
    ]
}
```

