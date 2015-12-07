# Update Source Collections

Modify the list of [sources](https://github.com/epnoi/epnoi/wiki/Resource-User) recorded in the system.

### Request
```json
PUT http://zavijava.dia.fi.upm.es:8888/api/sources
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "sources": [
      {
        "name": "upm",
        "url": "oaipmh://oa.upm.es/perl/oai2"
      },
      {
        "name": "slashdot",
        "url": "rss://rss.slashdot.org/Slashdot/slashdot"
      }
    ]
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'sources': [ { 'name': 'upm', 'url': 'oaipmh://oa.upm.es/perl/oai2'},{ 'name': 'slashdot', 'url': 'rss://rss.slashdot.org/Slashdot/slashdot'}]}" http://zavijava.dia.fi.upm.es:8888/api/sources
```
### Response
```json
202 Accepted
```
