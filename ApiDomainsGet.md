# Domain List
```
GET /domains
```

## Description
Returns a list of domains

## Fields
For each domain, a short representation composed by **name** and **uri** is returned. If you need more information, you can use the `field selection` parameter (details below)

``` json
{
	"name": "iswc-2015",
	"uri": "/documents/122212"
}
```


## Parameters

### Filtering

Every field can be used as filter by the relational operator `=`. Numeric values also admit `>` and `<`.

```
GET /domains?size>100
```

This returns the list of domains with more than 100 documents

### Sorting
Allows ascending and descending sorting over multiple fields

```
GET /domains?sort=-size,+name
```

This returns a list of documents sorted by descending sizes and ascending names.

### Field Selection

Maybe you need more than default attributes. Choose the returned among described in [Domain](https://github.com/fitash/epnoi/wiki/ApiDomainsIdGet)

```
GET /domains?fields=name,description,size,uri
```

### Paging

- `offset`: specific page to be returned. Default is 0.
- `limit`: max number of resources by page. Default is 20.

```
GET /domains?offset=2&limit=20
```

The number of total entries is sent in the `X-Total-Count` HTTP header.  
Links to the next or previous page are provided in the [HTTP header link](http://tools.ietf.org/html/rfc5988#page-6):  

```
Link: <http://../domains?offset=2&limit=10>; rel="next",<http://../domains?offset=20&limit=10>; rel="last"

```

## Errors

Uses HTTP Standard codes:   

- **400 - Bad Request**: The request was invalid or cannot be served. The exact error is explained in the error payload.

``` json
{
  "message": "Parameter: 'xxxx' does not exist",
  "code": 34,
  "moreInfo": "http://.../errors/34"
} 

```


## Example

### Request
```
GET /domains?sort=-size&fields=name,size,uri
```

### Response
``` json
{
	"domains" :
	[
		{
			"name": "iswc-2015",
			"size": 242,
			"uri": "/domains/122212"
		},
		{
			"name": "drinventor-graphs",
			"size": 193,
			"uri": "/domains/100513"
		},
		{
			"name": "siggraph-2006",
			"size": 102,
			"uri": "/domains/823212"
		},
	]
}
```
