# Update Model Instance

Modify the [model](https://github.com/epnoi/epnoi/wiki/Resource-Model) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/models/11111111-2222-3333-4444-555555555555/algorithm
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "algorithm": "LSA"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'algorithm': 'LSA'}" http://zavijava.dia.fi.upm.es:8888/api/models/11111111-2222-3333-4444-555555555555/algorithm
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/models/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "name": "upm-topics",
  "algorithm": "LSA",
  "description": "Topic Model based on LSA"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'name': 'upm-topics','algorithm': 'LSA',  'description': 'Topic Model based on LSA'}" http://zavijava.dia.fi.upm.es:8888/api/models/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
