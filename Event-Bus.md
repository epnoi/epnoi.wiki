[*home*](https://github.com/epnoi/epnoi/wiki)
->[*technical-doc*](https://github.com/epnoi/epnoi/wiki/Technical-Documentation)
->[*event-bus*](https://github.com/epnoi/epnoi/wiki/Event-Bus)
        
*** 

Following a publisher/subscriber paradigm, all the modules can publish and read **events** to notify and to be notified
of the system state. 

![event-bus](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-event-bus900x700.png)

Thus,for example, when a new ***source*** is added, a new event is published by the **api** module. This event will be 
read by the **hoarder** module to begin to download documents from that new location. Also, the **watcher** module will 
read that event to create a new *domain* associated to that source. Thus, the system flow is not unique and is not 
directly implemented, instead parallel and emergent flows can appear according to particular actions from modules.       

![event-bus-sample](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-event-bus-sample900x700.png)

We use ***Advanced Message Queuing Protocol*** ([AMQP](http://www.amqp.org)) as our messaging 
standard to avoid any cross-platform problem and any dependency to the selected message broker. This protocol handles the 
following elements: *exchange*, *queue* and *routing_key*. 

The *producer* module sends a message to the ***event-bus-exchange*** element, instead of a ***queue***, along with a ***routing_key***. 
That *exchange* is bound to *queues* through ***topic*** and ***group*** ***bindings*** for each module. A ***topic binding*** is 
a directive indicating what messages should be routed from an *exchange* to a *queue*. The ***group binding*** allow system delivers 
a message only to one consumer sharing the same *group* value, getting a dynamic distribution of load between them. 

Message consumers attach to a *queue* by these values and receive messages from the *queue* that is bound to an *exchange*.


![event-bus-exchange](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-event-bus-exchange900x700.png)

Messages sent to a event bus can't have an arbitrary *routing_key* - it must be a list of words, delimited by dots. 
The *routing_key* consists of three words (two dots). The first one describes the resource (e.g. *document*, *domain*, *entity* ..). 
The second one is the action over the resource, i.e. *new*, *delete* and *update*. And the third one is the status of 
the action, e.g. *open*, *close* ..

![event-bus-message](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-eventbus-message900x700.png)

The ***topic*** *binding_key* must also be in the same form. Thus, a message sent with a particular routing key will be delivered 
to all the queues that are bound with a matching binding key. There are two important special cases for *binding_keys*:  
- \* (star): can substitute for exactly one word.  
- \# (hash): can substitute for zero or more words.



Considering only systems that offer persistence and replication as well as routing, delaying, and re-delivering implementing 
AMQP protocol, the message broker selected is ***[RabbitMQ](http://www.rabbitmq.com)***.