[*home*](https://github.com/epnoi/epnoi/wiki)->[*technical-doc*](https://github.com/epnoi/epnoi/wiki/Technical-Documentation)  
        
*** 

**epnoi** is a system composed by a loosely-coupled set of [modules](https://github.com/epnoi/epnoi/wiki/Modules) connected by 
an [event bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) using standardized data protocols and formats.   

![architecture](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-system900x700.png)

It follows a ***Staged Event-Driven Architecture*** ([SEDA](http://www.eecs.harvard.edu/~mdw/proj/seda/)) that decomposes the flow 
into a set of stages connected by queues. When a new research content is published or modified from a remote source, or when someone 
upload a new document using the API, a new event is considered in the system to update or to create the relationships between this new 
information and the existing one. 
 
Each of these modules has specific responsibilities:  
- **api**: deploy a web interface to allow users to do operations on the system
- **hoarder**: download documents to be added to the system
- **harvester**: extract text and meta-information from them
- **learner**: identify relevant terms and relations as well as create ontologies from the text
- **modeler**: create internal models to represent and categorize them
- **comparator**: measure the similarity between them according to the model created
- **watcher**: check that everything is correct
 
This content-based recommender system is updated with both gathered and submitted information handling the following 
[resources](https://github.com/epnoi/epnoi/wiki/Resource):
 
![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resources900x700.png) 
 
- **source**: repository of documents 
- **domain**: logical grouping of documents
- **document**: logic entity that includes meta-information and content of a resource
- **item**: textual content of a document
- **part**: section of a item
- **topic**: sorted list of the most representative words of a text
- **relation**: associative or semantic link between two words
- **word**: term, entity or any other textual unit that composes a text



