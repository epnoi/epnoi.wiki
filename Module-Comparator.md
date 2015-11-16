This module obtain the most similar resources of a [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), [part](https://github.com/epnoi/epnoi/wiki/Resource-Part) and [word](https://github.com/epnoi/epnoi/wiki/Resource-Word), in a recently analyzed [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain). A threshold value is previously set to define when two resources are considered as similar.

When a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain) is analyzed, it implies that new [models](https://github.com/epnoi/epnoi/wiki/Resource-Model) are built for each representational level, i.e. [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), [part](https://github.com/epnoi/epnoi/wiki/Resource-Part) and [word](https://github.com/epnoi/epnoi/wiki/Resource-Word). Thus, this module will use these models to measure the similarity value among resources at the same level and will create networks of similar resources for each domain.

![comparator](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-comparator.png)

## Routing-keys

These are the routing-keys from the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) that this module is listening for or publishing to:

### Listen for
- `domain.{analyzed}`

### Publish to
- `domain.{analyzed}`
- `document.{analyzed}`
- `item.{analyzed}`
- `part.{analyzed}`
- `word.{analyzed}`



## Use-Case

![comparator-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-comparator-use-case.png)
