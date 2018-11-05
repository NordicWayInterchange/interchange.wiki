Incoming messages to the InterchangeApp are processed and sent to the header exchange 'nwEx'. 

The exchange forwards messages based on the message header. When a new queue is created for a Nordic Way partner, it is defined with an appropriate filter based on which messages they are interested in. Filters are created using JMS Message Selector. The filter syntax mimics the SQL WHERE statement.

For example, if a Nordic Way partner would like all messages for country 'NO' and situation record type 'Obstruction', we configure the filter for the queue in the following manner: 

```json
"x-filter-jms-selector" : "where1='NO' AND what='Obstruction'"
```

Filters can be defined either in the qpid config file (/var/qpid/default/config/default.json) or using the web interface on localhost:8080.

In the config file the filter is defined first, followed by the destination queue.

Below is an example of the nwEx in JSON with three destination queues, one for all messages with country 'NO', one for all messages with country 'NO' and situation record type 'Obstruction', and one for all messages with country 'SE'.  If one message is sent to the exchange with country 'NO' and situation record type 'Obstruction', both queues with filter 'NO' and 'NO' + 'Obstruction' will receive the message.

```json
{
    "id" : "69c6e44d-284a-4ea1-9eb4-616edb5b5d7c",
    "name" : "nwEx",
    "type" : "headers",
    "durable" : true,
    "durableBindings" : [ {
      "arguments" : {
        "x-filter-jms-selector" : "where1='NO'"
      },
      "bindingKey" : "where1",
      "destination" : "NO-out"
    }, {
      "arguments" : {
        "x-filter-jms-selector" : "where1 LIKE '%'"
      },
      "bindingKey" : "where1",
      "destination" : "test-out"
    }, {
      "arguments" : {
        "x-filter-jms-selector" : "where1='NO' AND what='Obstruction'"
      },
      "bindingKey" : "where1, what",
      "destination" : "NO-Obstruction"
    }, {
      "arguments" : {
        "x-filter-jms-selector" : "where1='SE'"
      },
      "bindingKey" : "where1",
      "destination" : "SE-out"
      } ] }
```


|Element | Description |Example Selector|
|--------|-------------|----------------|
|Header Fields|	Any headers except JMSDestination, JMSExpiration and JMSReplyTo|JMSPriority = 9|
|Properties|	Message properties that follow Java identifier naming|	releaseYear = 1982|
|String Literals|String literals in single quotes, duplicate to escape|	title = 'Sam''s'|
|Number Literals	|Numbers in Java syntax (int and double)|	releaseYear = 1982|
|Boolean Literals|	TRUE and FALSE|	isAvailable = TRUE|
|( )|	Brackets|	(releaseYear < 1980) OR (releaseYear > 1989)|
|AND, OR, NOT|	Logical operators|	(releaseYear < 1980) AND NOT (title = 'Thriller')|
|=, <>, <, <=, >, >=|	Comparison operators|	(releaseYear < 1980) AND (title <> 'Thriller')|
|LIKE|	String comparison with wildcards '_' and '%' |	title LIKE 'Thrill%'|
|IN|	Find value in set of strings |	title IN ('Off the wall', 'Thriller', 'Bad')|
|BETWEEN|	Check whether number is in range (both numbers inclusive) |	releaseYear BETWEEN 1980 AND 1989|
|IS NULL, IS NOT NULL|	Check whether value is null or not null.|	releaseYear IS NOT NULL|
|*, +, -, /|	Arithmetic operators|	releaseYear * 2 > 2000 - 20|


***

### Sources 
[JMS Message Selector syntax](https://timjansen.github.io/jarfiller/guide/jms/selectors.xhtml)