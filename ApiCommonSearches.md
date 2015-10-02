All the request can use these [common parameters](https://github.com/fitash/epnoi/wiki/ApiCommonParameters).


### search a domain by name

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains?name=iswc*
```

Sample Response:

``` json
{
	"domains": [
		{
			"name": "iswc2015",
			"uri": "/domains/133203"
		},
		{
			"name": "iswc2014",
			"uri": "/domains/132200"
		},
		{
			//more records...
		}
	]
}
```


### read details of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>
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

### list documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>/documents
```

Sample Response:

``` json
{
	"documents": [
		{
			"title": "Variational Harmonic Maps for Space Deformation",
			"uri": "/documents/223921133"
		},
		{
			"title": "Toward clearer skies: Challenges in regulating transboundary haze in Southeast Asia",
			"uri": "/documents/400921102"
		},
		{
			//more records...
		}
	]
}
```

### list topics discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>/topics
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
		{
			//more records...
		}
	]
}
```


### list organizations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>/entities?type=organization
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
		{
			//more records...
		}
	]
}
```


### list semantic relations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>/relations?type=semantic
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
		{
			//more records...
		}
	]
}
```



### list terms, sorted by frequency, in a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/domains/<133203>/terms?sort=-times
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
		{
			//more records...
		}
	]
}
```


### search a document by title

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
		{
			//more records...
		}
	]	
}
```

### search the last document added from a source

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

### read the topic distribution of a document

``` sh
curl -i -X GET http://epnoi.org/api/v1/documents/<437921102>/topics
```

Response:

``` json
{
	"topics": [
		{
			"sample": "bound,proceed,overal,connect,necessari,architectur,particular,actual,total,although",
			"uri": "/topics/1102",
			"rate": 0.56647
		},
		{
			"sample": "illumin,frequenc,diffus,reflect,specular,light,valid,materi,scene,simul",
			"uri": "/topics/1376",
			"rate": 0.32234
		},
		{
			"sample": "pixel,either,accur,suffici,render,surfac,control,captur,reproduc,simmilar",
			"uri": "/topics/2052",
			"rate": 0.78828
		},
		{
			"sample": "finit,numer,solid,coupl,scheme,densiti,boundari,physic,discret,author",
			"uri": "/topics/4434",
			"rate": 0.32291
		}
		{
			//more records...
		}
	]	
}
```


### list documents, sorted by rate, containing a topic

``` sh
curl -i -X GET http://epnoi.org/api/v1/topics/<2052>/documents?sort=-rate
```

Response:

``` json
{
	"documents": [
		{
			"title": "ShadowDraw: Real-Time User Guidance for Freehand Drawing",
			"uri": "/documents/11022282",
			"rate": 0.98647
		},
		{
			"title": "Motion Capture from Body-Mounted Cameras",
			"uri": "/documents/11022276",
			"rate": 0.97234
		},
		{
			"title": "Exploration of Continuous Variability in Collections of 3D Shapes",
			"uri": "/documents/20524282",
			"rate": 0.90828
		},
		{
			"title": "A Versatile HDR Video Production System",
			"uri": "/documents/437921102",
			"rate": 0.78828
		},
		{
			//more records...
		}
	]	
}
```

### list top ten words of a topic sorted by rate

``` sh
curl -i -X GET http://epnoi.org/api/v1/topics/<2052>/words?sort=-rate&limit=10
```

Response:

``` json
{
	"words": [
		{
			"uri": "/words/709264",
			"value": "symmetry",
			"rate": 0.38647
		},
		{
			"uri": "/words/54413",
			"value": "system",
			"rate": 0.27234
		},
		{
			"uri": "/words/823812",
			"value": "algorithm",
			"rate": 0.10828
		},
		{
			"uri": "/words/124531",
			"value": "procedure",
			"rate": 0.04291
		},
		{
			//more records...
		}
	]	
}
```

### search entity by name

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
		{
			//more records...
		}
	]	
}
```

### search domains where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/domains?sort=-times
```

Sample Response:

``` json
{
	"domains": [
		{
			"name": "iswc2015",
			"uri": "/domains/709264",
			"times": 791
		},
		{
			"name": "siggraph2006",
			"uri": "/domains/54413",
			"times": 552
		},
		{
			"name": "acmCCS2015",
			"uri": "/domains/823812",
			"times": 323
		},
		{
			"name": "acLing2015",
			"uri": "/domains/124531",
			"times": 292
		},
		{
			//more records...
		}
	]	
}
```

### search documents where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/documents?sort=-times
```

Sample Response:

``` json
{
	"documents": [
		{
			"title": "Using Sensor Metadata Streams to Identify Topics of Local Events in the City",
			"uri": "/documents/709264",
			"times": 111
		},
		{
			"title": "StarSum: A Simple Star Graph for Multi-document Summarization",
			"uri": "/documents/54413",
			"times": 87
		},
		{
			"title": "When Relevance Judgement is Happening? An EEG-based Study",
			"uri": "/documents/823812",
			"times": 80
		},
		{
			"title": "Search Engine Evaluation based on Search Engine Switching Prediction",
			"uri": "/documents/124531",
			"times": 25
		},
		{
			//more records...
		}
	]	
}
```


### search places (entities) related to a given place (entity) in documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/v1/entities/<709264>/relations?range=place&document.domain.uri=709264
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
		{
			//more records...
		}
	]	
}
```

