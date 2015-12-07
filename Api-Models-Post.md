# Create Model Instance

A new [model](https://github.com/epnoi/epnoi/wiki/Resource-Model) will be created.

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/models/
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
  "name": "upm-topics",
  "algorithm": "LDA",
  "description": "Topic Model"
}
```
* curl:
```sh
curl -i -X POST -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'name': 'upm-topics','algorithm': 'LDA','description': 'Topic Model'}" http://zavijava.dia.fi.upm.es:8888/api/models
```
### Response
```json
202 Accepted
{
    "uri": "models/11111111-2222-3333-4444-555555555555"
}
```
