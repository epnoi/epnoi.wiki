# Epnoi API

Epnoi API provides programmatic access to UIA functionality and content. Version 1 of the API provides an initial set of functionalities to create `domains` using existing `documents` and extract useful information such as: `entities`, `terms`, `relations` and `topics` from them.   

The API is both WS-REST following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and Graph Query interface. Currently, return format for all endpoints is [JSON](http://json.org).  

You can try our API in [console]()(NYA)

## Endpoints

### Documents
- [`GET` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsGet)
- [`GET` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdGet)
- [`GET` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesGet)
- [`GET` documents/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesOrganizationsGet)
- [`GET` documents/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPeopleGet)
- [`GET` documents/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPlacesGet)
- [`PUT` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdPut)
- [`POST` documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsPost)
- [`POST` documents/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesOrganizationsPost)
- [`POST` documents/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPeoplePost)
- [`POST` documents/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPlacesPost)
- [`DELETE` documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdDelete)
- [`DELETE` documents/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesDelete)
- [`DELETE` documents/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesOrganizationsDelete)
- [`DELETE` documents/{id}/entities/organizations/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesOrganizationsIdDelete)
- [`DELETE` documents/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPeopleDelete)
- [`DELETE` documents/{id}/entities/people/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPeopleIdDelete)
- [`DELETE` documents/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPlacesDelete)
- [`DELETE` documents/{id}/entities/places/{id}](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdEntitiesPlacesIdDelete)

### Domains
- [`GET` domains](https://github.com/fitash/epnoi/wiki/ApiDomainsGet)
- [`GET` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdGet)
- [`GET` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsGet)
- [`GET` domains/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesGet)
- [`GET` domains/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesOrganizationsGet)
- [`GET` domains/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPeopleGet)
- [`GET` domains/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPlacesGet)
- [`GET` domains/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsGet)
- [`GET` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsGet)
- [`GET` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsGet)
- *[`GET` domains/{id}/hypothesis](https://github.com/fitash/epnoi/wiki/ApiDomainsIdHypothesisGet)
- *[`GET` domains/{id}/abstracts](https://github.com/fitash/epnoi/wiki/ApiDomainsIdAbstractsGet)
- *[`GET` domains/{id}/conclusions](https://github.com/fitash/epnoi/wiki/ApiDomainsIdConclusionsGet)
- [`PUT` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdPut)
- [`POST` domains/](https://github.com/fitash/epnoi/wiki/ApiDomainsPost)
- [`POST` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsPost)
- [`POST` domains/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesOrganizationsPost)
- [`POST` domains/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPeoplePost)
- [`POST` domains/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPlacesPost)
- [`POST` domains/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsPost)
- [`POST` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsPost)
- [`POST` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsPost)
- *[`POST` domains/{id}/hypothesis](https://github.com/fitash/epnoi/wiki/ApiDomainsIdHypothesisPost)
- *[`POST` domains/{id}/abstracts](https://github.com/fitash/epnoi/wiki/ApiDomainsIdAbstractsPost)
- [`DELETE` domains/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDelete)
- [`DELETE` domains/{id}/documents](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsDelete)
- [`DELETE` domains/{id}/documents/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdDocumentsIdDelete)
- [`DELETE` domains/{id}/entities](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesDelete)
- [`DELETE` domains/{id}/entities/organizations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesOrganizationsDelete)
- [`DELETE` domains/{id}/entities/organizations/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesOrganizationsIdDelete)
- [`DELETE` domains/{id}/entities/places](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPlacesDelete)
- [`DELETE` domains/{id}/entities/places/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPlacesIdGet)
- [`DELETE` domains/{id}/entities/people](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPeopleDelete)
- [`DELETE` domains/{id}/entities/people/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdEntitiesPeopleIdDelete)
- [`DELETE` domains/{id}/terms](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsDelete)
- *[`DELETE` domains/{id}/terms/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTermsIdDelete)
- [`DELETE` domains/{id}/relations](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsDelete)
- *[`DELETE` domains/{id}/relations/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdRelationsIdDelete)
- [`DELETE` domains/{id}/topics](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsDelete)
- [`DELETE` domains/{id}/topics/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdTopicsIdDelete)
- *[`DELETE` domains/{id}/hypothesis](https://github.com/fitash/epnoi/wiki/ApiDomainsIdHypothesisDelete)
- *[`DELETE` domains/{id}/hypothesis/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdHypothesisIdDelete)
- *[`DELETE` domains/{id}/abstracts](https://github.com/fitash/epnoi/wiki/ApiDomainsIdAbstractsDelete)
- *[`DELETE` domains/{id}/abstracts/{id}](https://github.com/fitash/epnoi/wiki/ApiDomainsIdAbstractsIdDelete)

### Entities

by domain, by document