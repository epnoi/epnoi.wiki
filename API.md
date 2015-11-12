
***epnoi API*** provides programmatic access to functionality and content of the system. Version 1 of the API provides an initial set of functionalities to add `sources`, group `documents` in `domains` and extract useful information such as: `topics`, `terms`, `relations` and `entities` from them.   

The API is both a **WS-REST** following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and a **Graph Query** interface. Currently, the return format used for all the endpoints is [JSON](http://json.org).  

From the web-service point of view, it is an API that follows the Representational State Transfer (REST) style. As you know, it is a stateless service so you need to include credentials for every secure request to the service. To avoid this continuous exchange of sensitive information, we have adopted the protocol flow proposed by [OAuth](https://tools.ietf.org/html/draft-ietf-oauth-v2-31) considering the *epnoi* service as *Authorization* and *Resource Server*.

Some details about resources and operations are presented below. However, if you are impatient ( like me ) , you can follow this [4-steps-guide](https://github.com/epnoi/epnoi/wiki/Api-4steps) to start exploring a group of documents.

## Resources

![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resources900x700.png)  

## Endpoints

You directly can see our list of [common searches](https://github.com/epnoi/epnoi/wiki/Api-Common-Searches) with examples using this API.

### Users
First of all, you have to sign-up in the system creating a `User` with your personal information (*username* and *password*). After that, you will receive as response a valid *token* associated to your credentials. As from now, you can operate only including that ***token*** in the Authorization HTTP header for each request.

![users](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-users.png)

- [`GET` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Get)
- [`PUT` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Put)
- [`POST` users/](https://github.com/epnoi/epnoi/wiki/Api-Users-Post)
- [`DELETE` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Delete)



### Sources
A `Source` may be a folder, a compressed file, a OAI-PMH server or a RSS server
- [`GET` sources](https://github.com/epnoi/epnoi/wiki/Api-Sources-Get)
- [`GET` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Get)
- [`PUT` sources](https://github.com/epnoi/epnoi/wiki/Api-Sources-Put)
- [`PUT` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Put)
- [`POST` sources/](https://github.com/epnoi/epnoi/wiki/Api-Sources-Post)
- [`DELETE` sources](https://github.com/epnoi/epnoi/wiki/Api-Sources-Delete)
- [`DELETE` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Delete)


### Domains
A `Domain` is a group of `Documents`
- [`GET` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Get)
- [`GET` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Get)
- [`GET` domains/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Documents-Get)
- [`GET` domains/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Topics-Get)
- [`GET` domains/{id}/terms](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Terms-Get)
- [`GET` domains/{id}/entities](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Entities-Get)
- [`GET` domains/{id}/relations](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Relations-Get)
- [`GET` domains/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Parts-Get)
- [`GET` domains/{id}/words](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Words-Get)
- [`PUT` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Put)
- [`PUT` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Put)
- [`POST` domains/](https://github.com/epnoi/epnoi/wiki/Api-Domains-Post)
- [`DELETE` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Delete)
- [`DELETE` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Delete)

### Documents
A `Document` is a resource with text, images and so on.
- [`GET` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Get)
- [`GET` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Get)
- [`GET` documents/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Domains-Get)
- [`GET` documents/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Topics-Get)
- [`GET` documents/{id}/terms](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Terms-Get)
- [`GET` documents/{id}/words](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Words-Get)
- [`GET` documents/{id}/entities](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Entities-Get)
- [`GET` documents/{id}/relations](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Relations-Get)
- [`GET` documents/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Parts-Get)
- [`PUT` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Put)
- [`PUT` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Put)
- [`POST` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Post)
- [`DELETE` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Delete)
- [`DELETE` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Delete)

### Items
An `Item` is a text or an image of a `Document`.
- [`GET` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Get)
- [`GET` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Get)
- [`GET` items/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Domains-Get)
- [`GET` items/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Documents-Get)
- [`GET` items/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Topics-Get)
- [`GET` items/{id}/terms](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Terms-Get)
- [`GET` items/{id}/words](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Words-Get)
- [`GET` items/{id}/entities](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Entities-Get)
- [`GET` items/{id}/relations](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Relations-Get)
- [`GET` items/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Parts-Get)
- [`PUT` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Put)
- [`PUT` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Put)
- [`POST` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Post)
- [`DELETE` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Delete)
- [`DELETE` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Delete)

### Topics
A `Topic` is a sorted list of `Words` based on co-occurrences in `Documents` of a `Domain`
- [`GET` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Get)
- [`GET` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Get)
- [`GET` topics/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Domains-Get)
- [`GET` topics/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Documents-Get)
- [`GET` topics/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Parts-Get)
- [`GET` topics/{id}/words](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Words-Get)
- [`PUT` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Put)
- [`PUT` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Put)
- [`POST` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Post)
- [`DELETE` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Delete)
- [`DELETE` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Delete)

### Parts
A `Part` is an abstract division of a `Document`
- [`GET` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Get)
- [`GET` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Get)
- [`GET` parts/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Domains-Get)
- [`GET` parts/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Documents-Get)
- [`GET` parts/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Topics-Get)
- [`GET` parts/{id}/entities](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Entities-Get)
- [`GET` parts/{id}/terms](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Terms-Get)
- [`GET` parts/{id}/words](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Words-Get)
- [`GET` parts/{id}/relations](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Relations-Get)
- [`PUT` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Put)
- [`PUT` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Put)
- [`POST` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Post)
- [`DELETE` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Delete)
- [`DELETE` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Delete)

### Words
A `Word` is the smallest unit of a `Document`. It can be a `Term` or an `Entity`.
- [`GET` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Get)
- [`GET` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Get)
- [`GET` words/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Domains-Get)
- [`GET` words/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Documents-Get)
- [`GET` words/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Topics-Get)
- [`GET` words/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Parts-Get)
- [`GET` words/{id}/terms](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Terms-Get)
- [`PUT` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Put)
- [`PUT` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Put)
- [`POST` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Post)
- [`DELETE` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Delete)
- [`DELETE` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Delete)

### Relations
A relation is a connection between `Entities` or `Terms`. So, it can be a *Semantic Relation* between `Terms` or an *Associative Relation* between `Entities`
- [`GET` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Get)
- [`GET` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Get)
- [`GET` relations/{id}/domains](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Domains-Get)
- [`GET` relations/{id}/documents](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Documents-Get)
- [`GET` relations/{id}/topics](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Topics-Get)
- [`GET` relations/{id}/parts](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Parts-Get)
- [`PUT` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Put)
- [`PUT` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Put)
- [`POST` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Post)
- [`DELETE` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Delete)
- [`DELETE` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Delete)
