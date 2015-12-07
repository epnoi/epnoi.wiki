# Update Domain Instance

Modify the [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain) information identified by the *URI* by the new one attached to the request.

## Add one source
### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/source
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "uri": "sources/11111111-2222-1111-1111-111111111111"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'uri': 'sources/11111111-2222-1111-1111-111111111111'}" http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/source
```
### Response
```json
200 OK
```

## Add one document
### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/document
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "uri": "documents/11111111-2222-1111-1111-111111111111"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'uri': 'documents/11111111-2222-1111-1111-111111111111'}" http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/document
```
### Response
```json
200 OK
```


## Update the list of sources

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/sources
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "sources": [
    {
      "uri": "sources/11111111-2222-1111-1111-111111111111"
    },
    {
      "uri": "sources/11111111-3333-1111-1111-111111111111"
    }
    ]
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'sources': [ { 'uri': 'sources/11111111-2222-1111-1111-111111111111' }, { 'uri': 'sources/11111111-3333-1111-1111-111111111111'}  ]}" http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/sources
```
### Response
```json
200 OK
```

## Update the list of documents

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/documents
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "documents": [
    {
      "uri": "documents/11111111-2222-1111-1111-111111111111"
    },
    {
      "uri": "documents/11111111-3333-1111-1111-111111111111"
    }
    ]
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'documents': [ { 'uri': 'documents/11111111-2222-1111-1111-111111111111' }, { 'uri': 'documents/11111111-3333-1111-1111-111111111111'}  ]}" http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555/documents
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
    "name": "new-name",
    "sources": [
    {
      "uri": "sources/11111111-2222-1111-1111-111111111111"
    },
    {
      "uri": "sources/11111111-3333-1111-1111-111111111111"
    }
    ],
    "documents": [
    {
      "uri": "documents/11111111-2222-1111-1111-111111111111"
    },
    {
      "uri": "documents/11111111-3333-1111-1111-111111111111"
    }
    ]
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'name': 'new-name','sources': [{  'uri': 'sources/11111111-2222-1111-1111-111111111111'},{  'uri': 'sources/11111111-3333-1111-1111-111111111111'}],'documents': [{  'uri': 'documents/11111111-2222-1111-1111-111111111111'},{  'uri': 'documents/11111111-3333-1111-1111-111111111111'}]}" http://zavijava.dia.fi.upm.es:8888/api/domains/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
