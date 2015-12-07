List of [users](https://github.com/epnoi/epnoi/wiki/Resource-User) signed up on the system.

You can define particular search options such as *filtering*, *sorting*, *field selection* and/or *paging*, as described in the [common parameters](https://github.com/epnoi/epnoi/wiki/Api-Common-Parameters) section.

### Request example:
```
* curl:
```sh
curl -i -X GET -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/users
```
### Response example:
```json
{
    "users": [
      {
        "name": "name1",
        "email":"user1@mail1.com"
      },
      {
        "name": "name2",
        "email":"user2@mail2.com"
      }
    ]
}
```
