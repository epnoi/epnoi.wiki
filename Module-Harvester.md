Once a [SIM](https://github.com/fitash/epnoi/wiki/Structured-Information-Message) is published in the *Resource Box*, this module will take it and will download the resource referenced in its URI. After that, it will execute an information extraction (IE) process using the GATE's Annie framework to obtain facts and structured information.   
![informationExtraction](https://dl.dropboxusercontent.com/u/299257/epnoi/images/InformationExtraction.png)

ANNIE is an IE system distributed with GATE, that relies on ﬁnite state algorithms and the JAPE language to retrieve terms from large text collections (*see [GATE](https://gate.ac.uk/sale/tao/splitch6.html#chap:annie)*).  
All these terms are added to the [SIM](https://github.com/fitash/epnoi/wiki/Structured-Information-Message) that will be published to ***Persistence Box*** to be stored. The ***routing key*** must include details about the format of the resource that was processed and how important it is. It is defined as consisting of two parts, as follows:  
`<format>.<priority>`  
The valid priority values are: *low*, *normal* and *high*, e.g `pdf.normal`. For each repository, a SIM will be published on *Persistence OutBox*. When data is stored in all repositories, that SIM will be published on *Learning Box* to be analyzed.


The structure of the message is extracted from the manifest file that describes a *[Research Object Bundle](https://researchobject.github.io/specifications/bundle/#manifest)*. It is given by a JSON object with the following members:  
* **id**: universally unique message identifier ([UUID](http://www.ietf.org/rfc/rfc4122.txt)) of the resource. It is mandatory.
* **createdOn**: The time the resource representation was created (e.g. when it was saved from an application). Should be present, in which case it must be a `xsd:dateTime` formatted timestamp (ISO 8601), and should include the time zone.
* **createdBy**: The creator of the resource representation (e.g. who saved it from an application). The creator is an agent, e.g. a person, organization or software. This may be different from the agent who conceptually formed the resource (e.g. wrote the document), which should be indicated with authoredBy. The creator should be an object with the following members:
    * **name**: The full name of the agent. The name must be present.  
    * **uri**: A URI identifying the agent. The URI should be present, and should be a valid [WebID](http://www.w3.org/wiki/WebID).  
    * **orcid**: An [ORCID](http://orcid.org) identifier for this agent. An ORCID may be present if known, and must be a URI.
* **authoredOn**: The time the resource was conceptually formed. The author time should be present if different from **createdOn**. The value must be a `xsd:dateTime` formatted timestamp (ISO 8601), and should include the time zone.
* **authoredBy**: The author of the resource, i.e. the agent(s) that conceptually formed its content. The author should be present if different from **createdBy**. The author should be a JSON object with the same members and requirements as for **createdBy**, but may be a list to indicate multiple authors.  
* **retrievedFrom**: The absolute URI where a resource has been retrieved from. This property should be accompanied with **retrievedOn** and **retrievedBy**.
* **retrievedOn**: The time the resource was retrieved on. If this property is present, then **retrievedFrom** must also be present. The value must be a `xsd:dateTime` formatted timestamp (ISO 8601), and should include the time zone.
* **retrievedBy**: The agent that the resource was retrievedBy, i.e. the person that uploaded the resource using the UIA API. If this property is present, then retrievedFrom must also be present. The agent should be a JSON object with the same members and requirements as for **createdBy**.
* **mediatype**: The [IANA](http://www.iana.org/assignments/media-types/media-types.xhtml) media type of the resource.   
* **annotations**: Annotations about this research resource. This member may be present, in which case it member must be a list. An [annotation](http://www.openannotation.org/spec/core/) provides additional metadata or descriptions which are somewhat about or related to the research resource. An annotation is specified as an object, which have the following members:  
    * **uri**: The identifier for this annotation. The identifier should be present, and should consist of the prefix `urn:uuid:` and a lowercased UUID string [RFC4122]. For example: urn:uuid:1a876f9e-4ffe-4c99-a05d-cd9d0cbd4cbb.
    * **about**: The identifier for the annotated resource. It must be present. This is considered the target of the annotation, the resource the annotation content is "somewhat about". The "about" identifier should be one of these types:  
        * The research resource itself, which must match the value of its **id**.
        * Another annotation, which must match the uri as listed under annotations.
* **code**: a number (4 digits) that identifies the current operation.     
* **status**: a number (4 digits) that identifies the status of the operation.
* **frequency vector**: set of terms where each term is associated with its frequency. It represents the content description of the resource.
* **probability density vector**: set of probability distributions associated with the term vector. It represents the structural properties of a document.