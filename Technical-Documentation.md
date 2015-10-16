[*home*](https://github.com/epnoi/epnoi/wiki)->[*technical-doc*](https://github.com/epnoi/epnoi/wiki/Technical-Documentation)  
        
*** 

**epnoi** is a system composed by a loosely-coupled set of [modules](https://github.com/epnoi/epnoi/wiki/Modules) connected by 
an [event bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) using standardized data protocols and formats.   

![architecture](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-system900x700.png)

It follows a ***Staged Event-Driven Architecture*** ([SEDA](http://www.eecs.harvard.edu/~mdw/proj/seda/)) that decomposes the flow 
into a set of stages connected by queues. When a new research content is published or modified from a remote source, or when someone 
upload a document using the API, a new event is considered in the system to update or to create the relationships between this new 
information and the existing one.  
 
This content-based recommender system is updated with both gathered and submitted information handling the following 
resources: [source](https://github.com/epnoi/epnoi/wiki/ResourceSource), [domain](https://github.com/epnoi/epnoi/wiki/ResourceDomain), 
[document](https://github.com/epnoi/epnoi/wiki/ResourceDocument), [item](https://github.com/epnoi/epnoi/wiki/ResourceItem), 
[part](https://github.com/epnoi/epnoi/wiki/ResourcePart), [topic](https://github.com/epnoi/epnoi/wiki/ResourceTopic), 
[relation](https://github.com/epnoi/epnoi/wiki/ResourceRelation) and [word](https://github.com/epnoi/epnoi/wiki/ResourceWord).
![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resources900x700.png) 
