# Document List
```
GET /documents
```

## Description
Returns a list of documents

## Fields
For each document, a short representation composed by **title** and **uri** is returned. If you need more information, you can use the `field selection` parameter (details below)

``` json
{
	"title": "Modeling and Optimizing Eye Vergence Response to Stereoscopic Cuts",
	"uri": "/documents/223921102"
}
```


## Parameters

### Filtering

Every field can be used as filter by the relational operator `=`. Numeric values also admit `>` and `<`.

```
GET /documents?words.size>100
```

This returns the list of documents with more than 100 words

### Sorting
Allows ascending and descending sorting over multiple fields

```
GET /documents?sort=-title,+published
```

This returns a list of documents sorted by descending titles and ascending publication dates.

### Field Selection

Maybe you need more than default attributes. Choose the returned among described in [Document](https://github.com/fitash/epnoi/wiki/ApiDocumentsIdGet)

```
GET /documents?fields=title,creators,published,uri
```

### Paging

- `offset`: specific page to be returned. Default is 0.
- `limit`: max number of resources by page. Default is 20.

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
  "message": "Parameter: 'xxxx' does not exist",
  "code": 34,
  "moreInfo": "http://.../errors/34"
} 

```


## Example

### Request
```
GET /documents?sort=-title&language=en&fields=title,format,uri
```

### Response
``` json
{
	"documents" :
	[
		{
			"title": "Modeling and Optimizing Eye Vergence Response to Stereoscopic Cuts",
			"format": "pdf",
			"uri": "/documents/122212"
		},
		{
			"title": "On-line Learning of Parametric Mixture Models for Light Transport Simulation",
			"format": "pdf",
			"uri": "/documents/100513"
		},
		{
			"title": "Online Motion Synthesis Using Sequential Monte Carlo",
			"format": "pdf",
			"uri": "/documents/823212"
		},
	]
}
```
