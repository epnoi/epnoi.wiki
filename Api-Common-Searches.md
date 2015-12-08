All the request can use these [common parameters](https://github.com/fitash/epnoi/wiki/ApiCommonParameters).


### search a domain by name

``` sh
curl -i -X GET http://epnoi.org/api/domains?name=iswc*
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
		}
	]
}
```


### read details of a domain

``` sh
curl -i -X GET http://epnoi.org/api/domains/<133203>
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
curl -i -X GET http://epnoi.org/api/documents?domain=133203
```

Sample Response:

``` json
{
	"documents": [
		{
			"name": "Variational Harmonic Maps for Space Deformation",
			"uri": "/documents/223921133"
		},
		{
			"name": "Toward clearer skies: Challenges in regulating transboundary haze in Southeast Asia",
			"uri": "/documents/400921102"
		}
	]
}
```

### list topics discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/models?domain=133203&fields=topics
```

Sample Response:

``` json
{
	"topics": [
		{
			"id": 0,
			"sample": "graphic,computer,category,capture,processing,realism",
			"words": [
				{
					"word": "words/123423423",
					"value": "graphic",
					"weight": 0.4345
				},
				{
					"word": "words/123424433",
					"value": "computer",
					"weight": 0.3745
				},
				{
					"word": "words/123423293",
					"value": "category",
					"weight": 0.3445
				}
				..
			]
		},
		{
			"id": 1,
			"sample": "color,illumination,polarization,video",
			"words": [
				{
					"word": "words/446423423",
					"value": "color",
					"weight": 0.5645
				},
				{
					"word": "words/473424433",
					"value": "illumination",
					"weight": 0.5345
				},
				{
					"word": "words/523423293",
					"value": "polarization",
					"weight": 0.4345
				}
				..
			]
		}
	]
}
```


### list organizations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/words?domain=133203&type=organization
```

Sample Response:

``` json
{
	"words": [
		{
			"name": "Universidad_Politecnica_Madrid",
			"uri": "/words/19374273"
		},
		{
			"name": "Ontology_Engineering_Group",
			"uri": "/words/2239991223"
		}
	]
}
```


### list semantic relations discovered in a domain

``` sh
curl -i -X GET http://epnoi.org/api/relations?domain=133203&type=semantic
```

Sample Response:

``` json
{
	"relations": [
		{
			"uri": "/relations/19374273",
			"domain": {
				"value": "vehicle",
				"uri": "words/11002201"
			},
			"range": {
				"value": "bike",
				"uri": "words/11239383"
			}
		},
		{
			"uri": "/relations/74311293",
			"domain": {
				"value": "university",
				"uri": "words/83384231"
			},
			"range": {
				"value": "graduate_school",
				"uri": "words/43223001"
			}
		}
	]
}
```



### list terms, sorted by frequency, in a domain

``` sh
curl -i -X GET http://epnoi.org/api/words?domain=133203&type=terms&sort=-times
```

Sample Response:

``` json
{
	"words": [
		{
			"name": "world",
			"times": 78,
			"uri": "words/19374273"
		},
		{
			"name": "sense",
			"times": 72,
			"uri": "words/342210933"
		}
	]
}
```


### search a document by name

``` sh
curl -i -X GET http://epnoi.org/api/documents?name=Toward*
```

Sample Response:

``` json
{
	"documents": [
		{
			"name": "Toward Evaluating Lighting Design Interface Paradigms for Novice Users",
			"uri": "/documents/223921102"
		},
		{
			"name": "Toward clearer skies: Challenges in regulating transboundary haze in Southeast Asia",
			"uri": "/documents/400921102"
		}
	]
}
```

### search the last document added from a source

``` sh
curl -i -X GET http://epnoi.org/api/documents?source=mySource&sort=-added&limit=1
```

Sample Response:

``` json
{
	"documents": [
		{
			"name": "Variational Harmonic Maps for Space Deformation",
			"uri": "/documents/437921102"
		}
	]
}
```

### read the topic distribution of a document in a domain

``` sh
curl -i -X GET http://epnoi.org/api/models?domain=1223443&document=437921102&fields=topics
```

Response:

``` json
{
	"topics": [
		{
			"id": "0",
			"rate": 0.56647
		},
		{
			"id": "1",
			"rate": 0.32234
		}
	]
}
```


### list documents, sorted by rate, containing a topic

``` sh
curl -i -X GET http://epnoi.org/api/topics/<2052>/documents?sort=-rate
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
		}
	]
}
```

### list top ten words of a topic sorted by rate

``` sh
curl -i -X GET http://epnoi.org/api/topics/<2052>/words?sort=-rate&limit=10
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
		}
	]
}
```

### search entity by name

``` sh
curl -i -X GET http://epnoi.org/api/entities?type=place&name=madrid*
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
		}
	]
}
```

### search domains where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/entities/<709264>/domains?sort=-times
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
		}
	]
}
```

### search documents where an entity appears

``` sh
curl -i -X GET http://epnoi.org/api/entities/<709264>/documents?sort=-times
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
		}
	]
}
```


### search places (entities) related to a given place (entity) in documents of a domain

``` sh
curl -i -X GET http://epnoi.org/api/entities/<709264>/relations?range=place&document.domain.uri=709264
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
		}
	]
}
```
