Once a [SIM](https://github.com/fitash/epnoi/wiki/Structured-Information-Message) is published in the *Resource Box*, this module will take it and will download the resource referenced in its URI. After that, it will execute an information extraction (IE) process using the GATE's Annie framework to obtain facts and structured information.   
![informationExtraction](https://dl.dropboxusercontent.com/u/299257/epnoi/images/InformationExtraction.png)

ANNIE is an IE system distributed with GATE, that relies on ﬁnite state algorithms and the JAPE language to retrieve terms from large text collections (*see [GATE](https://gate.ac.uk/sale/tao/splitch6.html#chap:annie)*).  
All these terms are added to the [SIM](https://github.com/fitash/epnoi/wiki/Structured-Information-Message) that will be published to ***Persistence Box*** to be stored.  
Now, the ***routing key*** must include details about the format of the resource that was processed and how important it is. It is defined as consisting of two parts, as follows:  
`<format>.<priority>`  
The valid priority values are: *low*, *normal* and *high*, e.g `pdf.normal`.  
