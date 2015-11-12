The main interface with the user is provided by this module. It lets them execute any operation on the system.

Some of them, usually those related to ***read*** details about resources, are only processed by this module getting the information directly from the internal storage.

![api-read](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-api-read.png)

Other operations, mainly those related to ***modify*** the status of a resource, also imply to publish a new [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) in the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) with the *uri* of the resource and the *routing-key* associated to the operation.

For this reason, this type of requests can not be answered using the HTTP 200 code. Instead, the system will answer with the HTTP 202 code indicating that the instruction was accepted and the resource was marked for that operation.

![api-modify](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-api-modify.png)

More details about the functionality of this module, from the user point of view, [here](https://github.com/epnoi/epnoi/wiki/Api)
