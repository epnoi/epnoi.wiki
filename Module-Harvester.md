This module is responsible for add, remove or update the [items](https://github.com/epnoi/epnoi/wiki/Resource-Item), as well as their [parts](https://github.com/epnoi/epnoi/wiki/Resource-Part) and [words](https://github.com/epnoi/epnoi/wiki/Resource-Word), of a  [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) that has been recently added to the system by the [hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder) module. Thus, it is listening for events published in the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) with a routing-key that matches with: **document.#**.

Once a new [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) has been received in the channel reserved to the creation of documents, e.g. `document.new`, this module will take it and will read the file or files associated to it. After that, it will execute an information extraction (IE) process using the [NLP internal service](https://github.com/epnoi/epnoi/wiki/Service-NLP) to obtain annotated and structured information, as well as facts, from them.

![harvester](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-harvester.png)

All the [words](https://github.com/epnoi/epnoi/wiki/Resource-Word) and [parts](https://github.com/epnoi/epnoi/wiki/Resource-Part) discovered for each [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) will be published to the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) and previously stored in the common internal storage. The ***routing key*** must include the type of the processed resource (i.e. *item*, *part* or *word* ) and the executed action ( i.e *new*, *deleted*, etc).


## Use-Case

Following with the use-case started by the [hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder) module, the harvester module will handle every event-message published in the channel: `item.new`. For each message, will read the associated file (e.g. pdf, xml), and will extract the text from it.

Then, the module will parse the text using the internal NLP service to identify the list of [words](https://github.com/epnoi/epnoi/wiki/Resource-Word) and logical [parts](https://github.com/epnoi/epnoi/wiki/Resource-Part) included in it. For each one of them, it will be stored in the internal storage and will be published to the appropriate channel: `part.<action>` or `word.<action>`.

At this point, more extra information could be added to the [items](https://github.com/epnoi/epnoi/wiki/Resource-Item), or even to the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), depending on the external semantic resources used such as [WordNet](https://wordnet.princeton.edu/), [Wikidata](https://www.wikidata.org/wiki/Wikidata) and son.

![harvester-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-harvester-use-case.png)
