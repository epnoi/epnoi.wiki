The main interface with the user is provided by this module. It lets them execute any operation on the system.

Some operations, usually those related to ***read*** details about resources, are only processed by this module getting the information directly from the internal storage.

![api-read](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-api-read.png)

Other operations, mainly those related to ***work*** in a resource, also imply to publish a new [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) with the *uri* of the resource and the action to be executed on it in the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) to notify to other modules the operation.

![api-modify](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-api-modify.png)

More details about the functionality of this module, from the user point of view, [here](https://github.com/epnoi/epnoi/wiki/Api)
