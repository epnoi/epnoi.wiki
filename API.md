
***epnoi API*** provides programmatic access to functionality and content of the system. Version 1 of the API provides an initial set of functionalities to add `sources`, group `documents` in `domains` and extract useful information such as: `topics`, `terms`, `relations` and `entities` from them.   

The API is both a **WS-REST** following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and a **Graph Query** interface. Currently, the return format used for all the endpoints is [JSON](http://json.org).  

From the web-service point of view, it is an API that follows the Representational State Transfer (REST) style. As you know, it is a stateless service so you need to include credentials for every secure request to the service. To avoid this continuous exchange of sensitive information, we have adopted the protocol flow proposed by [OAuth](https://tools.ietf.org/html/draft-ietf-oauth-v2-31) considering the *epnoi* service as *Authorization* and *Resource Server*.

Some details about resources and operations are presented below. However, if you are impatient ( like me ) , you can follow this [4-steps-guide](https://github.com/epnoi/epnoi/wiki/Api-4steps) to start exploring a group of documents.

## Endpoints

You directly can see our list of [common searches](https://github.com/epnoi/epnoi/wiki/Api-Common-Searches) with examples using this API.

### Users
First of all, you have to sign-up in the system creating a `User` with your personal information (*username* and *password*).

![users](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-users.png)

After that, you will receive as response a valid *token* associated to your credentials. As from now, you can operate only including that ***token*** in the Authorization HTTP header for each request.

- [`GET` users/](https://github.com/epnoi/epnoi/wiki/Api-Users-Get): *retrieve user collections*
- [`GET` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Get): *retrieve user instance*
- [`PUT` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Put): *update user information*
- [`POST` users/](https://github.com/epnoi/epnoi/wiki/Api-Users-Post): *create user instance*
- [`DELETE` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Delete): *delete user instance*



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
- [`PUT` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Put)
- [`PUT` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Put)
- [`POST` domains/](https://github.com/epnoi/epnoi/wiki/Api-Domains-Post)
- [`DELETE` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Delete)
- [`DELETE` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Delete)

### Documents
A `Document` is a resource with text, images and so on.
- [`GET` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Get)
- [`GET` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Get)
- [`PUT` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Put)
- [`PUT` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Put)
- [`POST` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Post)
- [`DELETE` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Delete)
- [`DELETE` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Delete)

### Items
An `Item` is a text or an image of a `Document`.
- [`GET` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Get)
- [`GET` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Get)
- [`PUT` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Put)
- [`PUT` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Put)
- [`POST` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Post)
- [`DELETE` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Delete)
- [`DELETE` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Delete)

### Models
A `Model` is a method for learning representations of `Documents`, `Items`, `Parts` and/or `Words` in a `Domain`
- [`GET` models](https://github.com/epnoi/epnoi/wiki/Api-Models-Get)
- [`GET` models/{id}](https://github.com/epnoi/epnoi/wiki/Api-Models-Id-Get)
- [`PUT` models](https://github.com/epnoi/epnoi/wiki/Api-Models-Put)
- [`PUT` models/{id}](https://github.com/epnoi/epnoi/wiki/Api-Models-Id-Put)
- [`POST` models](https://github.com/epnoi/epnoi/wiki/Api-Models-Post)
- [`DELETE` models](https://github.com/epnoi/epnoi/wiki/Api-Models-Delete)
- [`DELETE` models/{id}](https://github.com/epnoi/epnoi/wiki/Api-Models-Id-Delete)

### Parts
A `Part` is an abstract division of a `Document`
- [`GET` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Get)
- [`GET` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Get)
- [`PUT` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Put)
- [`PUT` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Put)
- [`POST` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Post)
- [`DELETE` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Delete)
- [`DELETE` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Delete)

### Words
A `Word` is the smallest unit of a `Document`. It can be a `Term` or an `Entity`.
- [`GET` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Get)
- [`GET` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Get)
- [`PUT` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Put)
- [`PUT` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Put)
- [`POST` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Post)
- [`DELETE` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Delete)
- [`DELETE` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Delete)

### Relations
A relation is a connection between `Entities` or `Terms`. So, it can be a *Semantic Relation* between `Terms` or an *Associative Relation* between `Entities`
- [`GET` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Get)
- [`GET` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Get)
- [`PUT` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Put)
- [`PUT` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Put)
- [`POST` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Post)
- [`DELETE` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Delete)
- [`DELETE` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Delete)
