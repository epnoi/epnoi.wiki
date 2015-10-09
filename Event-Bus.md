# Event Bus

Messages sent to a event bus can't have an arbitrary `routing_key` - it must be a list of words, delimited by dots. The messages will be sent with a routing key that consists of three words (two dots). The first word in the routing key will describe the resource, second an action and third a detail: `<resource>.<action>.<detail>`.

The binding key must also be in the same form. The logic behind the event bus is similar to a publisher/subscriber one - a message sent with a particular routing key will be delivered to all the queues that are bound with a matching binding key. However there are two important special cases for binding keys:  
- \* (star) can substitute for exactly one word.  
- \# (hash) can substitute for zero or more words.