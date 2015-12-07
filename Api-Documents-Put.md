# Update Documents Collections

Modify the list of [documents](https://github.com/epnoi/epnoi/wiki/Resource-Document) recorded in the system.

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/documents
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "documents": [
      {
        "title": "Guided Visibility Sampling",
        "date": "20070321"
      },
      {
        "title": "Toward Evaluating Lighting Design Interface Paradigms for Novice Users",
        "date": "20080321"
      }
    ]
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "'documents': [  {    'title': 'Guided Visibility Sampling',    'date': '20070321'  },  {    'title': 'Toward Evaluating Lighting Design Interface Paradigms for Novice Users',    'date': '20080321'  }]" http://zavijava.dia.fi.upm.es:8888/api/documents
```
### Response
```json
202 Accepted
```
