This module is responsible to persist the [SIM](https://github.com/fitash/epnoi/wiki/Information-Message-Structure) in some different formats. It is composed by light parallel workers specialized by the type of repository handled. 
![persistence](https://dl.dropboxusercontent.com/u/299257/epnoi/images/persistence.png)
Exist four type of repositories, one for each data model: *Rdf*, *Text*, *Graph* and *Object*.

### RDF Store
[4Store](http://4store.org) is the database storage and query engine used in this system to holds RDF data. It is a scalable, secure, fast and efficient RDF store.

### Text Store
We use [Apache SOLR](http://lucene.apache.org/solr/) to store textual documents such as *pdf*, *txt* or even *Word*. It provides distributed search and index replication.

### Graph Store
[Neo4j](http://neo4j.com/) is the graph database used in this system. All data stored here is in form of either an edge, a node or an attribute. 

### Object Store
[SIMs](https://github.com/fitash/epnoi/wiki/Structured-Information-Message) are stored in this repository. Thinking in handle large amounts of data across many servers, providing high availability with no single point of failure, we decided to use [Apache Cassandra](http://cassandra.apache.org/).  