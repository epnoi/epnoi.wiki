[*home*](https://github.com/epnoi/epnoi/wiki)->[*technical-doc*](https://github.com/epnoi/epnoi/wiki/Technical-Documentation)  
        
*** 

A resource in **epnoi** may be: a [source](https://github.com/epnoi/epnoi/wiki/Resource-Source)**, 
or a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain), 
or a [document](https://github.com/epnoi/epnoi/wiki/Resource-Document),
or an [item](https://github.com/epnoi/epnoi/wiki/Resource-Item),
or a [part](https://github.com/epnoi/epnoi/wiki/Resource-Part),
or a [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic),
or a [relation](https://github.com/epnoi/epnoi/wiki/Resource-Relation),
or a [word](https://github.com/epnoi/epnoi/wiki/Resource-Word). 

As previously mentioned, three types of operations can be executed on a resource: *new*, *delete* and *update*.

Then, a resource, at a time, may be in one of the following states:
  
- **clear**: initial state. A resource starts in this state.
- **opened**: when a resource is modified from its previous state. 
- **closed**: 


The state-machine describing that behaviour is:

![domain-states](https://dl.dropboxusercontent.com/u/299257/epnoi/images/domain-states900x700.png)





