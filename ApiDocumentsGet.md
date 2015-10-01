# Document Resource
```
GET /documents
```

## Description
Returns a listing of documents

## Fields
This a ***short representation*** of `Document`:  

- `title`: a name given to the resource
- `uri`: unique identifier
- `domains`: groups where the document is included  

``` json
{
	"title": "Guided Visibility Sampling",
	"uri": "/documents/122212",
	"domains": [
		{
			"name": "siggraph-2006",
			"uri": "/domains/1123"					
		},
		{
			"name": "drinventor",
			"uri": "/domains/3423"					
		}
	]
}
```


## Parameters

### Filtering

- `domain`: Set the corpus to be retrieved

```
GET /documents?domain=iswc-2015
```

This returns the list of documents assigned to the *iswc-2015* domain

### Sorting
Allows ascending and descending sorting over multiple fields

```
GET /documents?sort=-title,+domain
```

This returns a list of documents sorted by descending titles and ascending domains.

### Field Selection

Maybe you don't need all the attributes. Choose returned fields.

```
GET /documents?fields=uri,domain
```

### Paging

- `offset`: specific page to be returned. Default is 0.
- `limit`: max number of documents by page. Default is 20.

```
GET /documents?offset=2&limit=20
```

The number of total entries is sent in the `X-Total-Count` HTTP header.  
Links to the next or previous page are provided in the [HTTP header link](http://tools.ietf.org/html/rfc5988#page-6):  

```
Link: <http://../documents?offset=2&limit=10>; rel="next",<http://../documents?offset=20&limit=10>; rel="last"

```

## Errors

Uses HTTP Standard codes:   

- **400 - Bad Request**: The request was invalid or cannot be served. The exact error is explained in the error payload.

``` json
{
  "message": "Parameter: 'name' does not exist",
  "code": 34,
  "moreInfo": "http://.../errors/12345"
} 

```


## Example

### Request
```
GET /documents?sort=+title
```

### Response
``` json
{
	"documents" :
	[
		{
			"title": "Guided Visibility Sampling",
			"uri": "/documents/122212",
			"domains": [
				{
					"name": "siggraph-2006",
					"uri": "/domains/1123"					
				},
				{
					"name": "drinventor",
					"uri": "/domains/3423"					
				}
			]
		},
		{
			"title": "Intrinsic Images in the Wild",
			"uri": "/documents/4225211",
			"domains": [
				{
					"name": "siggraph-2014",
					"uri": "/domains/1123"					
				},
				{
					"name": "drinventor",
					"uri": "/domains/3423"					
				}
			]
		}
	]
}
```
