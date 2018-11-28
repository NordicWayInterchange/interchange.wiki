## Creating and adding an ACL file.
1. Create a file on the broker with .acl file extension. This is the file that defines access. 

2. To add the file as an ACL, go to `qpid.test.io` under `Virtual host nodes. At the bottom of this dashboard, under `Virtual Host Access Control Provider`, there is an option of `add access control provider`. TODO: How to do this from file?? Give the Access Control Provider a name and select RuleBased. Default Result is the default access level of the broker. You can change this to what you want, but it is recommended to set the default access level to `DENY-LOG ALL ALL`. This prevents anyone from doing anything. To not lock myself out I added `ACL ALLOW-LOG admin ALL ALL`. All events are stored in the log under `Broker Logger -> Memory`

3. Find the passwd and groups file under `/usr/local/qpid/etc`. Use this to give rights to individual or groups of users. 

4. To give rights to groups of users, we need to add a Group Provider. This is located under `Broker -> Group Providers`. Add a new GroupFile with the path to the existing group file in `/usr/local/qpid/etc/groups`. 

5. Access control files and Group Providers are defined in `config.json` in `/work`:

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



* Discuss: which user has which rights? 