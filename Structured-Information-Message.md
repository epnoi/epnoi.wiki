The structure of the message is inspired by the manifest file that describes a *[Research Object Bundle](https://researchobject.github.io/specifications/bundle/#manifest)*. It is given by a JSON object with the following members:  
* **id**: universally unique message identifier (UUID). It is mandatory.
* **createdOn**:
* **createdBy**:
    * **name**:
    * **uri**:
* **authoredOn**:
* **authoredBy**:
    * **name**:
    * **uri**:
* **retrievedFrom**: a string of characters used to identify a name of a resource. Every URI is defined as consisting of four parts, as follows:  
`<scheme name> : <hierarchical part> [ ? <query> ] [ # <fragment> ]` 
* **retrievedOn**:
* **retrievedBy**:
    * **name**:
    * **uri**:
* **mediatype**: The [IANA](http://www.iana.org/assignments/media-types/media-types.xhtml) media type of the resource.  
* **code**: a number (2 digits) that identifies the type of operation, e.g *create*, *update*, *remove*.  
* **annotations**:
    * **Content**: a string of characters containing a brief description of the document.  
    * **Authors**: list of authors of the resource.
* **status**: 