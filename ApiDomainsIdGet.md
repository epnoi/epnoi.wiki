# Domain Read
```
GET /domain/{id}
```

## Description
Returns details of a domain

## Fields
- **name**: alias
- **description**: an account of the domain
- **size**: number of documents added
- **uri**: unique identifer  

``` json
{
	"name": "iswc-2015",
	"description": "Papers from the 14th International Semantic Web Conference",
	"size": 234,
	"uri": "/domains/122212"
}
```

***

The following fields must be explicity selected by the `field selection` parameter:  
- **documents**: list of [Documents](https://github.com/fitash/epnoi/wiki/ApiDocumentsGet)
- **topics**: list of [Topics](https://github.com/fitash/epnoi/wiki/ApiTopicsGet)
- **parts**: list of [Parts](https://github.com/fitash/epnoi/wiki/ApiPartsGet)
- **terms**: list of [Terms](https://github.com/fitash/epnoi/wiki/ApiTermsGet)
- **relations**: list of [Relations](https://github.com/fitash/epnoi/wiki/ApiRelationsGet)
- **entities**: list of [Entities](https://github.com/fitash/epnoi/wiki/ApiEntitiesGet)
- **words**: list of [Words](https://github.com/fitash/epnoi/wiki/ApiWordsGet)

## Parameters

### Field Selection

Maybe you need different attributes than default. Choose the returned fields.

```
GET /domains?fields=name,description,size,uri,topics,documents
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
GET /domains/1122322?fields=name,size,documents
```

### Response
``` json
{
	"name": "iswc-2015",
	"size": 3,
	"documents" :
	[
		{
			"title": "Modeling and Optimizing Eye Vergence Response to Stereoscopic Cuts",
			"uri": "/documents/122212"
		},
		{
			"title": "On-line Learning of Parametric Mixture Models for Light Transport Simulation",
			"uri": "/documents/100513"
		},
		{
			"title": "Online Motion Synthesis Using Sequential Monte Carlo",
			"uri": "/documents/823212"
		}
	] 
}
```
