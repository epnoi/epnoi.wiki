A new [user](https://github.com/epnoi/epnoi/wiki/Resource-User) will be created. The only information required is: **email**. Optionally, you can also include your **name**, **surname** and **orcid**.

If all went well, a response containing the **authorization token** (UUID objects according to [RFC 4122](https://tools.ietf.org/html/rfc4122.html)) and the **URI of the user** will be answered.

### Request example:
```json
{
    "name": "Guybrush",
    "surname": "Threepwood",
    "email": "gthreepwood@mi.com",
    "orcid": "1111-2222-3333-4444"
}
```
* curl:
```sh
curl -i -X POST -d "{ 'email': 'gthreepwood@mi.com'}" http://zavijava.dia.fi.upm.es:8888/api/users
```
### Response example:
```json
{
    "token": "70b88ce0-9cb8-23e5-62dd-0002a4d3c52c",
    "uri": "users/11111111-2222-3333-4444-555555555555"
}
```
