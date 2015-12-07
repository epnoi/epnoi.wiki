# Update Domain Collections

Modify the list of [domains](https://github.com/epnoi/epnoi/wiki/Resource-Domain) recorded in the system.

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/domains
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "domains": [
      {
        "name": "upm-domain",
        "documents": [
        {
          "uri": "documents/11111111-2222-1111-1111-111111111111"
        },
        {
          "uri": "documents/11111111-3333-1111-1111-111111111111"
        }
        ]
      },
      {
        "name": "slashdot-domain",
        "sources": [
        {
          "uri": "sources/11111111-2222-1111-1111-111111111111"
        },
        {
          "uri": "sources/11111111-3333-1111-1111-111111111111"
        }
        ]
      }
    ]
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'domains': [  {'name': 'upm-domain','documents': [{  'uri': 'documents/11111111-2222-1111-1111-111111111111'},{  'uri': 'documents/11111111-3333-1111-1111-111111111111'}]  },  {'name': 'slashdot-domain','sources': [{  'uri': 'sources/11111111-2222-1111-1111-111111111111'},{  'uri': 'sources/11111111-3333-1111-1111-111111111111'}]  }]}" http://zavijava.dia.fi.upm.es:8888/api/domains
```
### Response
```json
202 Accepted
```
