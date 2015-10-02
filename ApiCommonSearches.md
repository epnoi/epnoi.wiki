## By Domain

### Number of documents and other details of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>
```

Sample Response:

``` json
{
	"name": "iswc2015",
	"description": "Papers from the 14th International Semantic Web Conference",
	"uri": "/domains/iswc2015",
	"documents": 67,
	"topics": 8,
	"terms": 1123,
	"entities": 776,
	"relations": 16321
}
```

### List of documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>/documents
```

Sample Response:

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

### List of topics of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>/topics
```

Sample Response:

``` json
{
	"topics": [
		{
			"sample": "bound,proceed,overal,connect,necessari,architectur,particular,actual,total,although",
			"uri": "/topics/7439991222"
		},
		{
			"sample": "symmetr,toward,higher,accord,bottom,match,comment,label,global,account",
			"uri": "/topics/5109991223"
		},
		..
	]
}
```


### List of organizations (entities) of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>/entities?type=organization
```

Sample Response:

``` json
{
	"entities": [
		{
			"name": "Universidad_Politecnica_Madrid",
			"uri": "/entities/19374273"
		},
		{
			"name": "Ontology_Engineering_Group",
			"uri": "/entities/2239991223"
		},
		..
	]
}
```


### List of semantic relations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>/relations?type=semantic
```

Sample Response:

``` json
{
	"relations": [
		{
			"uri": "/relations/19374273",
			"domain": {
				"value": "vehicle",
				"uri": "terms/11002201"
			},
			"range": {
				"value": "bike",
				"uri": "terms/11239383"
			}
		},
		{
			"uri": "/relations/74311293",
			"domain": {
				"value": "university",
				"uri": "terms/83384231"
			},
			"range": {
				"value": "graduate_school",
				"uri": "terms/43223001"
			}
		},
		..
	]
}
```



### Sorted list of terms discovered in a domain by frequency

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<iswc2015>/terms?sort=-times
```

Sample Response:

``` json
{
	"terms": [
		{
			"name": "word",
			"times": 78,
			"uri": "/terms/19374273"
		},
		{
			"name": "sense",
			"times": 72,
			"uri": "/terms/342210933"
		},
		..
	]
}
```

## By Document

### Search a document by title

System will return a list of documents matching to the title:  

``` sh
curl -i -X GET http://epnoi.org/api/v1/documents?title=Toward*
```

Sample Response:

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

Sample Response:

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
curl -i -X GET http://epnoi.org/api/v1/documents/<437921102>/topics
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
curl -i -X GET http://epnoi.org/api/v1/topics/<2052>/documents?sort=-rate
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
curl -i -X GET http://epnoi.org/api/v1/topics/<2052>/words?sort=-rate&limit=10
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

### Get a entity by name

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities?type=place&name=madrid*
```

Sample Response:

``` json
{
	"entities": [
		{
			"name": "madrid",
			"uri": "/entities/709264"
		},
		{
			"name": "madrid_arena",
			"uri": "/entities/883732"
		},
		..
	]	
}
```

### Get the domains where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/domains?sort=-times
```

Sample Response:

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
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/documents?sort=-times
```

Sample Response:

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


### Get other places (entities) related to a place (entity) in documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/relations?range=place&document.domain=iswc2015
```

Response:

``` json
{
	"relations": [
		{
			"uri": "/relations/709264",
			"x": {
				"name": "madrid",
				"uri": "/terms/709264"
			},
			"y": {
				"name": "mostoles",
				"uri": "/terms/283375"	
			},
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		{
			"uri": "/relations/54413",
			"x": {
				"name": "madrid",
				"uri": "/terms/709264"
			},
			"y": {
				"name": "alcorcon",
				"uri": "/terms/104375"	
			},
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		{
			"uri": "/relations/823812",
			"x": {
				"name": "madrid",
				"uri": "/terms/709264"
			},
			"y": {
				"name": "boadilla_del_monte",
				"uri": "/terms/5473366"	
			},
			"document" : {
				"uri" : "/documents/2223323"
			}
		},
		..
	]	
}
```

