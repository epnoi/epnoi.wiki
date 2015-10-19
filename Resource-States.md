[*home*](https://github.com/epnoi/epnoi/wiki)->
[*technical-doc*](https://github.com/epnoi/epnoi/wiki/Technical-Documentation)->
[*resources*](https://github.com/epnoi/epnoi/wiki/Resources)->
[*states*](https://github.com/epnoi/epnoi/wiki/Resource-States)    
        
*** 

A resource in **epnoi** may be: a [source](https://github.com/epnoi/epnoi/wiki/Resource-Source)**, 
or a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain), 
or a [document](https://github.com/epnoi/epnoi/wiki/Resource-Document),
or an [item](https://github.com/epnoi/epnoi/wiki/Resource-Item),
or a [part](https://github.com/epnoi/epnoi/wiki/Resource-Part),
or a [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic),
or a [relation](https://github.com/epnoi/epnoi/wiki/Resource-Relation),
or a [word](https://github.com/epnoi/epnoi/wiki/Resource-Word). 

The operations that can be executed on a resource are: *new*, *delete*, *open*, *close*, *observe* and *analyze*. 
More details [here](https://github.com/epnoi/epnoi/wiki/Resource-Actions)

Thus, a resource, at a time, may be in one of the following states:
  
- **clear**: initial state. A new resource starts in this state.
- **opened**: some changes are being executed on the resource. 
- **closed**: all planned changes have been done.
- **observed**: an analysis is being executed on the resource. 
- **analyzed**: the analysis has been done. 


The state-machine describing that behaviour is:

![domain-states](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resource-states900x700.png)

Only the actions changing the state of the resource are drawn.