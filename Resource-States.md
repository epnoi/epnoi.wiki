
A resource, according to the [actions](https://github.com/epnoi/epnoi/wiki/Resource-Actions) that can be executed on it,
 may be, at a time, in one of the following states:

- **new**: initial state. A new resource starts in this state.
- **opened**: some changes are being executed on the resource.
- **closed**: all planned changes have been done.
- **marked**: an analysis is being executed on the resource.
- **analyzed**: the analysis has been done.
- **deleted**: the resource has been removed.


![domain-states](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resource-states.png)

*Only the actions changing the state of the resource are drawn*
