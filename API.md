# EPNOI API

Epnoi API provides programmatic access to UIA functionality and content. Version 1 of the API provides an initial set of functionalities to include `sources`, create `domains` with `documents` and extract useful information such as: `entities`, `terms`, `relations` and `topics` from them.   

The API is both a WS-REST following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and a Graph Query interface. Currently, the return format used for all the endpoints is [JSON](http://json.org).  

Some details about resources and operations are presented below. However, if you are impatient like me, you can follow this [4-steps-guide](https://github.com/fitash/epnoi/wiki/Api4StepsGuide) to start exploring a group of documents.

## Resources

![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-uia-resources900x700.png)  

## Endpoints

You directly can see our list of [common searches](https://github.com/fitash/epnoi/wiki/ApiCommonSearches) with examples using this API.

### Sources
A `Source` may be a folder, a compressed file, a OAI-PMH server or a RSS server
- [`GET` sources](https://github.com/fitash/epnoi/wiki/ApiSourcesGet)
- [`GET` sources/{id}](https://github.com/fitash/epnoi/wiki/ApiSourcesIdGet)
- [`PUT` sources](https://github.com/fitash/epnoi/wiki/ApiSourcesPut)
- [`PUT` sources/{id}](https://github.com/fitash/epnoi/wiki/ApiSourcesIdPut)
- [`POST` sources/](https://github.com/fitash/epnoi/wiki/ApiSourcesPost)
- [`DELETE` sources](https://github.com/fitash/epnoi/wiki/ApiSourcesDelete)
- [`DELETE` sources/{id}](https://github.com/fitash/epnoi/wiki/ApiSourcesIdDelete)


### Domains
A `Domain` is a group of `Documents`
- [`GET` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsGet)
- [`GET` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdGet)
- [`GET` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsGet)
- [`GET` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsGet)
- [`GET` domains/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsGet)
- [`GET` domains/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesGet)
- [`GET` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsGet)
- [`GET` domains/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDomainsIdPartsGet)
- [`GET` domains/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDomainsIdWordsGet)
- [`PUT` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsPut)
- [`PUT` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdPut)
- [`POST` domains/](https://github.com/fitash/epnoi/wiki/ApiDomainsPost)
- [`DELETE` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsDelete)
- [`DELETE` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDelete)

### Documents
A `Document` is a textual resource.
- [`GET` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsGet)
- [`GET` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdGet)
- [`GET` documents/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdDomainsGet)
- [`GET` documents/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTopicsGet)
- [`GET` documents/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdTermsGet)
- [`GET` documents/{id}/words](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdWordsGet)
- [`GET` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesGet)
- [`GET` documents/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdRelationsGet)
- [`GET` documents/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPartsGet)
- [`PUT` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsPut)
- [`PUT` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPut)
- [`POST` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsPost)
- [`DELETE` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsDelete)
- [`DELETE` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdDelete)

### Topics 
A `Topic` is a sorted list of `Words` based on co-occurrences in `Documents` of a `Domain`
- [`GET` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsGet)
- [`GET` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdGet)
- [`GET` topics/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDomainsGet)
- [`GET` topics/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDocumentsGet)
- [`GET` topics/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiTopicsIdPartsGet)
- [`GET` topics/{id}/words](https://github.com/fitash/epnoi/wiki/ApiTopicsIdWordsGet)
- [`PUT` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsPut)
- [`PUT` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdPut)
- [`POST` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsPost)
- [`DELETE` topics](https://github.com/fitash/epnoi/wiki/ApiTopicsDelete)
- [`DELETE` topics/{id}](https://github.com/fitash/epnoi/wiki/ApiTopicsIdDelete)

### Parts
A `Part` is an abstract division of a `Document`
- [`GET` parts](https://github.com/fitash/epnoi/wiki/ApiPartsGet)
- [`GET` parts/{id}](https://github.com/fitash/epnoi/wiki/ApiPartsIdGet)
- [`GET` parts/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiPartsIdDomainsGet)
- [`GET` parts/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiPartsIdDocumentsGet)
- [`GET` parts/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiPartsIdTopicsGet)
- [`GET` parts/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiPartsIdEntitiesGet)
- [`GET` parts/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiPartsIdTermsGet)
- [`GET` parts/{id}/words](https://github.com/fitash/epnoi/wiki/ApiPartsIdWordsGet)
- [`GET` parts/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiPartsIdRelationsGet)
- [`PUT` parts](https://github.com/fitash/epnoi/wiki/ApiPartsPut)
- [`PUT` parts/{id}](https://github.com/fitash/epnoi/wiki/ApiPartsIdPut)
- [`POST` parts/{id}](https://github.com/fitash/epnoi/wiki/ApiPartsIdPost)
- [`DELETE` parts](https://github.com/fitash/epnoi/wiki/ApiPartsDelete)
- [`DELETE` parts/{id}](https://github.com/fitash/epnoi/wiki/ApiPartsIdDelete)

### Entities
An `Entity` is an instance of a category such as *organization*, *place* or *person*.
- [`GET` entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesGet)
- [`GET` entities/{id}](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdGet)
- [`GET` entities/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDomainsGet)
- [`GET` entities/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdDocumentsGet)
- [`GET` entities/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiEntitiesIdTopicsGet)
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
- [`GET` words/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiWordsIdPartsGet)
- [`GET` words/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiWordsIdTermsGet)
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
- [`GET` terms/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiTermsIdPartsGet)
- [`PUT` terms](https://github.com/fitash/epnoi/wiki/ApiTermsPut)
- [`PUT` terms/{id}](https://github.com/fitash/epnoi/wiki/ApiTermsIdPut)
- [`POST` terms](https://github.com/fitash/epnoi/wiki/ApiTermsPost)
- [`DELETE` terms](https://github.com/fitash/epnoi/wiki/ApiTermsDelete)
- [`DELETE` terms/{id}](https://github.com/fitash/epnoi/wiki/ApiTermsIdDelete)

### Relations 
A relation is a connection between `Entities` or `Terms`. So, it can be a *Semantic Relation* between `Terms` or an *Associative Relation* between `Entities`
- [`GET` relations](https://github.com/fitash/epnoi/wiki/ApiRelationsGet)
- [`GET` relations/{id}](https://github.com/fitash/epnoi/wiki/ApiRelationsIdGet)
- [`GET` relations/{id}/domains](https://github.com/fitash/epnoi/wiki/ApiRelationsIdDomainsGet)
- [`GET` relations/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiRelationsIdDocumentsGet)
- [`GET` relations/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiRelationsIdTopicsGet)
- [`GET` relations/{id}/parts](https://github.com/fitash/epnoi/wiki/ApiRelationsIdPartsGet)
- [`PUT` relations](https://github.com/fitash/epnoi/wiki/ApiRelationsPut)
- [`PUT` relations/{id}](https://github.com/fitash/epnoi/wiki/ApiRelationsIdPut)
- [`POST` relations](https://github.com/fitash/epnoi/wiki/ApiRelationsPost)
- [`DELETE` relations](https://github.com/fitash/epnoi/wiki/ApiRelationsDelete)
- [`DELETE` relations/{id}](https://github.com/fitash/epnoi/wiki/ApiRelationsIdDelete)
