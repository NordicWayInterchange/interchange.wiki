## Creating and adding an ACL file, step by step.
1. Create a file on the broker with .acl file extension. This is the file that defines access. 

2. To add the file as an ACL, go to `qpid.test.io` under `Virtual host nodes`. At the bottom of this dashboard, under `Virtual Host Access Control Provider`, there is an option of `add access control provider`. Give the Access Control Provider a name and select RuleBased. Default Result is the default access level of the broker. You can change this to what you want, but it is recommended to set the default access level to `DENY-LOG ALL ALL`. This prevents anyone from doing anything. To not lock myself out I added `ACL ALLOW-LOG admin ALL ALL`. All events are stored in the log under `Broker Logger -> Memory`. 

3. Access Control is defined in the default config file in `/work/default/config/default.json`:

```
"virtualhostaccesscontrolproviders" : [ {
    "id" : "2559932f-d262-43b4-a911-e3a5090d78dd",
    "name" : "access-control",
    "type" : "RuleBased",
    "defaultResult" : "DENIED",
    "rules" : [ {
      "objectType" : "ALL",
      "identity" : "admin",
      "operation" : "ALL",
      "outcome" : "ALLOW_LOG",
      "attributes" : { }
    }, {
      "objectType" : "EXCHANGE",
      "identity" : "messaging-users",
      "operation" : "PUBLISH",
      "outcome" : "ALLOW_LOG",
      "attributes" : {
        "ROUTING_KEY" : "onramp",
        "NAME" : ""
      }
    }, {
      "objectType" : "VIRTUALHOST",
      "identity" : "messaging-users",
      "operation" : "ACCESS",
      "outcome" : "ALLOW_LOG",
      "attributes" : {
        "NAME" : "localhost"
      }
    }, {
      "objectType" : "QUEUE",
      "identity" : "guest",
      "operation" : "CONSUME",
      "outcome" : "ALLOW_LOG",
      "attributes" : {
        "NAME" : "test-out"
      }
    }, {
      "objectType" : "ALL",
      "identity" : "ALL",
      "operation" : "ALL",
      "outcome" : "DENY_LOG",
      "attributes" : { }
    } ],
    "lastUpdatedBy" : "admin",
    "lastUpdatedTime" : 1543404785078,
    "createdBy" : "admin",
    "createdTime" : 1543335913075
  } ]
```

4. To give rights to groups of users, we need to add a Group Provider. This is located under `Broker -> Group Providers`. Add a new GroupFile with the path to the existing group file in `/usr/local/qpid/etc/groups`. 

5. Group Providers are defined in `config.json` in `/work`:

```
"groupproviders" : [ {
    "id" : "0955a455-fab1-4114-a094-9ed4379d625a",
    "name" : "group-file",
    "type" : "GroupFile",
    "path" : "/usr/local/qpid/etc/groups",
    "lastUpdatedBy" : "admin",
    "lastUpdatedTime" : 1543307416603,
    "createdBy" : "admin",
    "createdTime" : 1543307416603
  } ]
```


## ACL problems with AMQP 1.0
AMQP version 0.10 and older does not support writing directly to a queue, only to an exchange. The ACL rules have not been updated to reflect the changes in AMQP 1.0. This means that
if we want to limit a user to write to a specific queue, we need to give the user access to the default exchange(name="") which will forward messages to the specific queue using the routing key. 

```
ACL ALLOW-LOG guest PUBLISH EXCHANGE name="" routingKey="onramp"
```

## ACL user groups
Located at `/usr/local/qpid/etc/groups`
```
messaging-users.users=guest, no_user, se_user
administrators.users=admin
ixnapp.users=ixnapp
```

## ACL rules and testing for groups of users
| User Group | Permissions                                               | ACL Rules                                                                                                                                                                 | Tested                                                                                                                                                                                        |
|-----------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   messaging-users   | Connect to VIRTUALHOST <br> Write to onramp |ACL ALLOW-LOG guest ACCESS VIRTUALHOST name="localhost" <br> ACL ALLOW-LOG guest PUBLISH EXCHANGE name="" routingKey="onramp" |**manual test** <br>messaging-users can publish to queue 'onramp' <br> messaging-users cannot publish to queue 'NO-out' <br> messaging-users cannot publish to exchange 'nwEx'|
|ixnapp|Connect to VIRTUALHOST <br> Read from queue 'onramp' <br> Publish to exchange 'nwEx'|ACL ALLOW-LOG ixnapp ACCESS VIRTUALHOST name="localhost" <br> ACL ALLOW-LOG ixnapp PUBLISH EXCHANGE name="nwEx" <br> ACL ALLOW-LOG ixnapp CONSUME QUEUE name="onramp"| **not tested** |

## ACL rules and testing for individual users

| User | Permissions                                               | ACL Rules                                                                                                                                                                 | Tested                                                                                                                                                                                        |
|-----------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Admin           | All                                                       | ACL ALLOW admin ALL ALL                                                                                                                                                   |                                                                                                                                                                                               |
| Guest           |  Read from test-out|  ACL ALLOW-LOG guest CONSUME QUEUE name="test-out"  |**manual test** <br> Guest can read from queue 'test-out'  <br> Guest cannot read from queue 'NO-out' |
| no_user| Read from queue 'NO-out' | ACL ALLOW-LOG no_user CONSUME QUEUE name="NO-out"   | **not tested** |
| se_user| Read from queue 'SE-out' | ACL ALLOW-LOG se_user CONSUME QUEUE name="SE-out"   | **not tested** |

## Adding a new user

When a new user approaches with a certificate signing request, and is approved as a user, they must be added to the ACL file. In the ACL file they are referred to by their common name (CN). They can also be added to a group in the groups file. 

**Example**: Nordic Way partner Alice (CN=alice) approaches with a CSR. When she is approved as a user, her private queues are created, and the ACL file is updated to give her rights to read from her queues. 

From groups file: 
```
messaging-users.users=guest,no_user,se_user,alice
```

From ACL file:
```
ACL ALLOW alice CONSUME QUEUE name="alice-private-queue"
```

### Sources: 
* [Qpid Broker-J ACL](http://qpid.2158936.n2.nabble.com/Java-Broker-Temporary-queues-ACLs-for-multiple-users-td7674630.html)
* [Qpid Broker-J ACL: PUBLISH only allowed to exchange](http://qpid.apache.org/releases/qpid-java-6.0.6/java-broker/book/Java-Broker-Security-ACLs.html)