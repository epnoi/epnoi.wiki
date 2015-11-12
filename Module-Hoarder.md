This module is responsible for add or remove [documents](https://github.com/epnoi/epnoi/wiki/Resource-Document), or even update its meta-information, from a [source](https://github.com/epnoi/epnoi/wiki/Resource-Document) previously added to the system by the [api](https://github.com/epnoi/epnoi/wiki/Module-Api) module. Thus, it is listening for events published in the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) with a routing-key that matches with: **source.#**.

Multiple threads are continuously looking for changes in a list of valid [sources](https://github.com/epnoi/epnoi/wiki/Resource-Source). These sources can be remote web services publishing research content under the [OAI](http://www.openarchives.org/OAI/openarchivesprotocol.html) specification or following the Web Feed format (e.g *rss*, *atom*). Also, they can be journal websites such as [Elsevier](http://www.elsevier.com) , [Springer](http://www.springer.com/gp/) or even [Wikipedia](http://www.wikipedia.org). Moreover, anyone can manually publish his/her content by using our [API](https://github.com/epnoi/epnoi/wiki/Api).  

![hoarder](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder.png)

This module may work in *synchronous* or *asynchronous mode*:

- In **asynchronous mode**, it polls the [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) periodically for new content. When a new resource is detected, it will be downloaded and a new [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) will be published to the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) to be processed by the [harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester) module. This [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) will contain the *uri* of the document once its reference information has been stored in the internal [storage](https://github.com/epnoi/epnoi/wiki/Storage).
This work mode is typical for sources associated to ***publishing services***, e.g. Elsevier, Springer, RSS Server, LAN folders...

- In **synchronous mode**, it only requests the data when the new [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) is added. After that, no more requests are executed on that [source](https://github.com/epnoi/epnoi/wiki/Resource-Source). This work mode is typical for sources associated to ***remote files***, e.g. zip file in Dropbox or LAN folder.


At this stage,  the resource is not processed yet. Only an [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) is composed with the *uri* of the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) and the *time stamp* when it was downloaded. This message will be published on the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) using the following *routing-key*: `document.<action>`, where [action](https://github.com/epnoi/epnoi/wiki/Resource-Actions) may be `new`, when it was created, or `deleted`, when it was removed from the source.

#### Master-Slave Mode
When this module is deployed in a cluster, it must operate in a ***server-slave*** way because remote services should only be accessed once in time to avoid get duplicated resources. We need to create a system that is able to coordinate all the instances deployed in the environment, so we use  [Apache Zookeeper](http://zookeeper.apache.org) to get this functionality.  
*"..A simple way of doing leader election with ZooKeeper is to use the SEQUENCE|EPHEMERAL flags when creating znodes that represent "proposals" of clients. The idea is to have a znode, say "/election", such that each znode creates a child znode "/election/guid-n_" with both flags SEQUENCE|EPHEMERAL. With the sequence flag, ZooKeeper automatically appends a sequence number that is greater than any one previously appended to a child of "/election". The process that created the znode with the smallest appended sequence number is the leader. .."* [[zookeeper recipes](http://zookeeper.apache.org/doc/trunk/recipes.html#sc_leaderElection)]  

![hoarder-cluster](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder-cluster.png)

## Use-Case

An **user** wants to add to the system all the documents published by the UPM Digital Repository during the year 2014. So, he/she creates a new [source](https://github.com/epnoi/epnoi/wiki/Api-Sources-Post) using the **api** associated to the url:  `http://oa.upm.es/perl/oai2?in=2014`.

The **api** module will create a [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) with that url and the time filter. After that, it will store it in the internal storage and will publish a new event in the channel: `source.new` with the uri: `sources/oa.upm.es`.

This event will be received by the **hoarder** module that will check if that source has not been downloaded before, and will compose a valid OAI-PMH request for getting the list of resources for the specific time interval. For each new OAI record received, e.g. `oai:oa.upm.es:17`, it will create a new [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) with that meta-information that will be stored in the internal storage and a new event will be published in the channel: `document.new` with its uri: `documents/oa-upm-17`.

Then, that OAI record may contains related files. For each related files, the **hoarder** module will try to download it, e.g. `http://oa.upm.es/17/1/eciencia_upm.pdf`, and will create a new [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) associated to that [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), indicating as url the local file path where it was downloaded. Then, it will store it in the internal storage and will publish an event in the channel: `item.new` with the uri: `items/17-eciencia`.

![hoarder-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder-use-case.png)
