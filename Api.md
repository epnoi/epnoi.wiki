# Epnoi API

Epnoi API provides programmatic access to UIA functionality and content. Version 1 of the API provides an initial set of functionalities to create `domains` using existing `documents` and extract useful information such as: `entities`, `terms`, `relations` and `topics` from them.   

The API is both WS-REST following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and Graph Query interface. Currently, return format for all endpoints is [JSON](http://json.org).  

You can try our API in [console]()(NYA)


## Endpoints

### Documents
A `Document` is a textual resource.
- [`GET` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsGet)
- [`GET` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdGet)
- [`GET` documents/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdDomainsGet)
- [`GET` documents/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTopicsGet)
- [`GET` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesGet)
- [`GET` documents/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTermsGet)
- [`GET` documents/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdWordsGet)
- [`GET` documents/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdRelationsGet)
- [`GET` documents/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPiecesGet)
- [`PUT` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsPut)
- [`PUT` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPut)
- [`POST` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsPost)
- [`POST` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPost)
- [`POST` documents/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTermsPost)
- [`POST` documents/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdWordsPost)
- [`POST` documents/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdRelationsPost)
- [`POST` documents/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPartsPost)
- [`DELETE` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsDelete)
- [`DELETE` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdDelete)
- [`DELETE` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesDelete)
- [`DELETE` documents/{id}/entities/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesIdDelete)
- [`DELETE` documents/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTermsDelete)
- [`DELETE` documents/{id}/terms/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTermsIdDelete)
- [`DELETE` documents/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdWordsDelete)
- [`DELETE` documents/{id}/words/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdWordsIdDelete)
- [`DELETE` documents/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdRelationsDelete)
- [`DELETE` documents/{id}/relations/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdRelationsIdDelete)
- [`DELETE` documents/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPartsDelete)
- [`DELETE` documents/{id}/parts/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPartsIdDelete)

### Domains
A `Domain` is a group of `Documents`
- [`GET` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsGet)
- [`GET` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdGet)
- [`GET` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsGet)
- [`GET` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsGet)
- [`GET` domains/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesGet)
- [`GET` domains/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsGet)
- [`GET` domains/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDomainsIdWordsGet)
- [`GET` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsGet)
- [`GET` domains/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDomainsIdPartsGet)
- [`PUT` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsPut)
- [`PUT` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdPut)
- [`POST` domains/](https://github.com/fitash/epnoi/wiki/ApiDomainsPost)
- [`POST` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsPost)
- [`POST` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsPost)
- [`POST` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsPost)
- [`DELETE` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsDelete)
- [`DELETE` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDelete)
- [`DELETE` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsDelete)
- [`DELETE` domains/{id}/documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsIdDelete)
- [`DELETE` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsDelete)
- [`DELETE` domains/{id}/topics/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsIdDelete)
- [`DELETE` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsDelete)
- [`DELETE` domains/{id}/relations/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsIdDelete)

### Topics 
A `Topic` is an abstract notion of distribution of `Words`
- [`GET` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsGet)
- [`GET` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdGet)
- [`GET` topics/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDomainsGet)
- [`GET` topics/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDocumentsGet)
- [`GET` topics/{id}/words](https://github.com/fitash/epnoi/wiki/ApiTopicsIdWordsGet)
- [`PUT` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsPut)
- [`PUT` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdPut)
- [`POST` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsPost)
- [`POST` topics/{id}/words](https://github.com/fitash/epnoi/wiki/ApiTopicsIdWordsPost)
- [`DELETE` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsDelete)
- [`DELETE` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDelete)
- [`DELETE` topics/{id}/words](https://github.com/fitash/epnoi/wiki/ApiTopicsIdWordsDelete)
- [`DELETE` topics/{id}/words/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdWordsIdDelete)

### Entities
An `Entity` is an instance of a category such as *organization*, *place* or *person*.
- [`GET` entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesGet)
- [`GET` entities/{id}](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdGet)
- [`GET` entities/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDomainsGet)
- [`GET` entities/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDocumentsGet)
- [`GET` entities/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdRelationsGet)
- [`GET` entities/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDocumentsGet)
- [`PUT` entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesPut)
- [`PUT` entities/{id}](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdPut)
- [`POST` entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesPost)
- [`DELETE` entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesDelete)
- [`DELETE` entities/{id}](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDelete)

### Words
A `Word` is the smallest unit of a `Document`
- [`GET` words](https://github.com/fitash/epnoi/wiki/ApiWordsGet)
- [`GET` words/{id}](https://github.com/fitash/epnoi/wiki/ApiWordsIdGet)
- [`GET` words/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiWordsIdDomainsGet)
- [`GET` words/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiWordsIdDocumentsGet)
- [`GET` words/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiWordsIdTopicsGet)
- [`PUT` words](https://github.com/fitash/epnoi/wiki/ApiWordsPut)
- [`PUT` words/{id}](https://github.com/fitash/epnoi/wiki/ApiWordsIdPut)
- [`POST` words](https://github.com/fitash/epnoi/wiki/ApiWordsPost)
- [`DELETE` words](https://github.com/fitash/epnoi/wiki/ApiWordsDelete)
- [`DELETE` words/{id}](https://github.com/fitash/epnoi/wiki/ApiWordsIdDelete)

### Terms
A `Term` is a particular definition of a `Word`
- [`GET` terms](https://github.com/fitash/epnoi/wiki/ApiTermsGet)
- [`GET` terms/{id}](https://github.com/fitash/epnoi/wiki/ApiTermsIdGet)
- [`GET` terms/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiTermsIdDomainsGet)
- [`GET` terms/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiTermsIdDocumentsGet)
- [`GET` terms/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiTermsIdTopicsGet)
- [`GET` terms/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiTermsIdRelationsGet)
- [`PUT` terms](https://github.com/fitash/epnoi/wiki/ApiTermsPut)
- [`PUT` terms/{id}](https://github.com/fitash/epnoi/wiki/ApiTermsIdPut)
- [`POST` terms](https://github.com/fitash/epnoi/wiki/ApiTermsPost)
- [`DELETE` terms](https://github.com/fitash/epnoi/wiki/ApiTermsDelete)
- [`DELETE` terms/{id}](https://github.com/fitash/epnoi/wiki/ApiTermsIdDelete)

### Relations 
A relation is a connection between resources. It can be a *Semantic Relation* between `Terms` or an *Associative Relation* between `Entities`
- [`GET` relations](https://github.com/fitash/epnoi/wiki/ApiRelationsGet)
- [`GET` relations/{id}](https://github.com/fitash/epnoi/wiki/ApiRelationsIdGet)
- [`GET` relations/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiRelationsIdDomainsGet)
- [`GET` relations/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiRelationsIdDocumentsGet)
- [`GET` relations/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiRelationsIdTopicsGet)









