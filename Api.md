# Epnoi API

Epnoi API provides programmatic access to UIA functionality and content. Version 1 of the API provides an initial set of functionalities to create `domains` using existing `documents` and extract useful information such as: `entities`, `terms`, `relations` and `topics` from them.   

The API is both WS-REST and Graph Query API. Currently, return format for all endpoints is [JSON](http://json.org).  

You can try our API in [console]()(NYA)

## Endpoints

### Documents
- [`GET` documents/](https://github.com/fitash/epnoi/wiki/Api/documents/get)
- [`GET` documents/{id}](https://github.com/fitash/epnoi/wiki/Api/documents/id/get)
- [`PUT` documents/{id}](https://github.com/fitash/epnoi/wiki/Api/documents/id/put)
- [`POST` documents/](https://github.com/fitash/epnoi/wiki/Api/documents/post)
- [`POST` documents/{id}](https://github.com/fitash/epnoi/wiki/Api/documents/id/post)
- [`DELETE` documents/{id}](https://github.com/fitash/epnoi/wiki/Api/documents/id/delete)