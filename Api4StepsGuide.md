# 4-Steps-Guide

This guide is for impatients, like me, so here you have all the information to add documents and explore them quickly. Let's go!

## 1. Create the `source`
We have the documents packed in a zip file in *dropbox* or in a ftp server or in a shared folder in LAN. So, you need to create a new `source` with that url:  
``` sh
curl -i -X POST -d "{ 'name': 'myFirstSource', 'url':'https://dl.dropboxusercontent.com/u/111111/corpus.zip'}" http://epnoi.org/api/v1/sources
```  
At this point, both hoarder and harvester tasks will be initialized to download and to extract the file adding the `documents` in the system.
    
## 2. Create the `domain`
At the same time or after, we can create a `domain` with all the `documents` downloaded from that `source`:  
``` sh
curl -i -X POST -d "{'name':'myFirstDomain', 'documents': { 'source': 'myFirstSource'}}" http://epnoi.org/api/v1/domains
```
This domain is *dynamic*, i.e. when new documents are added from *myFirstSource*, they also are included in *myFirstDomain*. 

## 3. Close the `domain`    
Well, the domain must be closed to be analyzed (See [Domain States](https://github.com/fitash/epnoi/wiki/ApiDomainStates)). This is an automatic task done when no new documents have been added to a `domain` for a time (about 20 minutes). However, if you know the number of documents to add, you can close it as soon as all of them are added.  
First, check how many of them have been added to the `domain` in a time: 
``` sh
curl -i -X GET  http://epnoi.org/api/v1/domains/myFirstDomain?fields=size
```

And, when it is complete, close it:  
``` sh
curl -i -X PUT -d "{'status':'close'}" http://epnoi.org/api/v1/domains/myFirstDomain
```

## 4. Explore!!    
Once all documents are harvested, we can explore the `domain`. To check   

When the system end the analyzing and learning process, you'll can to discover `entities`, `topics`, `terms`, `relations` and more in that `domain`.  
See some of the [tipical requests](https://github.com/fitash/epnoi/wiki/ApiTipicalRequests) used.