Modify the [user](https://github.com/epnoi/epnoi/wiki/Resource-User) information identified by the *URI* by the new one attached to the request.

### Request example:
```json
{
    "orcid": "1111-2222-3333-5555"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'orcid': '1111-2222-3333-5555'}" http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555
```
### Response example:
```json
{
    "name": "François",
    "surname": "Sautereau",
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-5555"
}
```
