## By Domain

### Number of documents and other details of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<myDomain>
```

### List of documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/myDomain/documents
```

### List of topics of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/myDomain/topics
```

### List of organizations (entities) of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/myDomain/entities?type=organization
```

### List of semantic relations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/myDomain/relations?type=semantic
```

### List of terms discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/myDomain/terms
```


## By Document

### Search a document by title

``` sh
curl -i -X GET http://epnoi.org/api/v1/documents?title=Toward*
```

System will return a list of documents matching to the title:  

``` json
{
	"documents": [
		{
			"title": "Toward Evaluating Lighting Design Interface Paradigms for Novice Users",
			"uri": "/documents/223921102"
		},
		{
			"title": "Toward clearer skies: Challenges in regulating transboundary haze in Southeast Asia",
			"uri": "/documents/400921102"
		},
		..
	]	
}
```

### Get the last document added from a source

``` sh
curl -i -X GET http://epnoi.org/api/v1/documents?source=mySource&sort=-added&limit=1
```

Response:

``` json
{
	"documents": [
		{
			"title": "Variational Harmonic Maps for Space Deformation",
			"uri": "/documents/437921102"
		}
	]	
}
```

### Get the topic distribution of a document

``` sh
curl -i -X GET http://epnoi.org/api/v1/documents/437921102/topics
```

Response:

``` json
{
	"topics": [
		{
			"uri": "/topics/1102",
			"rate": 0.56647
		},
		{
			"uri": "/topics/1376",
			"rate": 0.32234
		},
		{
			"uri": "/topics/2052",
			"rate": 0.78828
		},
		{
			"uri": "/topics/4434",
			"rate": 0.32291
		}
		..
	]	
}
```



## By Topic

### Get Sorted list of documents containing a topic

``` sh
curl -i -X GET http://epnoi.org/api/v1/topics/2052/documents?sort=-rate
```

Response:

``` json
{
	"documents": [
		{
			"uri": "/documents/11022282",
			"rate": 0.98647
		},
		{
			"uri": "/documents/11022276",
			"rate": 0.97234
		},
		{
			"uri": "/documents/20524282",
			"rate": 0.90828
		},
		{
			"uri": "/documents/44341103",
			"rate": 0.54291
		}
		..
	]	
}
```

### Get top ten words of a topic

``` sh
curl -i -X GET http://epnoi.org/api/v1/topics/2052/words?sort=-rate&limit=10
```

Response:

``` json
{
	"words": [
		{
			"uri": "/words/709264",
			"rate": 0.38647
		},
		{
			"uri": "/words/54413",
			"rate": 0.27234
		},
		{
			"uri": "/words/823812",
			"rate": 0.10828
		},
		{
			"uri": "/words/124531",
			"rate": 0.04291
		}
		..
	]	
}
```

## By Entity

### Get the domains where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/madrid/domains?sort=-times
```

Response:

``` json
{
	"domains": [
		{
			"uri": "/domains/709264",
			"times": 791
		},
		{
			"uri": "/domains/54413",
			"times": 552
		},
		{
			"uri": "/domains/823812",
			"times": 323
		},
		{
			"uri": "/domains/124531",
			"times": 292
		}
		..
	]	
}
```

### Get the documents where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/madrid/documents?sort=-times
```

Response:

``` json
{
	"documents": [
		{
			"uri": "/documents/709264",
			"times": 111
		},
		{
			"uri": "/documents/54413",
			"times": 87
		},
		{
			"uri": "/documents/823812",
			"times": 80
		},
		{
			"uri": "/documents/124531",
			"times": 25
		}
		..
	]	
}
```


### Get other places (entities) related to an place (entity) in documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/madrid/relations?range=place&document.domain=myDomain
```

Response:

``` json
{
	"relations": [
		{
			"uri": "/relations/709264",
			"x": "madrid",
			"y": "mostoles",
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		{
			"uri": "/relations/54413",
			"x": "madrid",
			"y": "alcorcon",
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		{
			"uri": "/relations/823812",
			"x": "madrid",
			"y": "boadilla",
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		..
	]	
}
```

