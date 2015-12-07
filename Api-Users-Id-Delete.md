# Delete User

Delete the [user](https://github.com/epnoi/epnoi/wiki/Resource-User) identified by the *URI*.

### Request example:
* curl:
```sh
curl -i -X DELETE -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c"  http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555
```
### Response example:
```json
200 OK
{
    "name": "François",
    "surname": "Sautereau",
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-5555"
}
```
