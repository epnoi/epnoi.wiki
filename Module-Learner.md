This module extracts [terms](https://github.com/epnoi/epnoi/wiki/Resource-Word) and [relations](https://github.com/epnoi/epnoi/wiki/Resource-Relation) ( i.e. *hypernym*, *mereology* and *domain* relations) from the [documents](https://github.com/epnoi/epnoi/wiki/Resource-Documents) of a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain) to create a lexicalized ontology for that domain.

![learner](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-learner.png)

It uses the [Natural Language Processing (NLP)](https://github.com/epnoi/epnoi/wiki/Service-NLP) service to perform any other extra annotation tasks not previously executed by the [harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester) module, e.g *dependency tagging*, and the [Knowledge-Base](https://github.com/epnoi/epnoi/wiki/Service-Knowledge-Base) service, which was previously trained using a large domain‐independent corpus of text and one or more knowledge bases.


## Routing-keys

These are the routing-keys from the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) that this module is listening for or publishing to:

### Listen for
- `domain.{closed}`

### Publish to
- `relation.{new|opened|closed|analyzed}`
- `word.{new|opened|closed|analyzed}`

## Use-Case

![learner-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-learner-use-case.png)
