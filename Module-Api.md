Our Unified Interface Access (UIA) lets you execute any operation on the system.   
![uia](https://dl.dropboxusercontent.com/u/299257/epnoi/images/uia.png)
It is a web service API that follows the Representational State Transfer (REST) style. As you know, it is a stateless service so you need to include credentials for every request to service. To avoid this continuous exchange of sensitive information, we have adopted the protocol flow proposed by [OAuth](https://tools.ietf.org/html/draft-ietf-oauth-v2-31) considering the UIA server as *Authorization* and *Resource Server*.
##/login
First of all, you need to request a valid *token* with your credentials (*username* and *password*). After that, you can operate including that ***token*** in the Authorization HTTP header for each request.   
![login](https://dl.dropboxusercontent.com/u/299257/epnoi/images/login.png)  
##/annotations
Operations about formally annotating resources: *create*, *read* and *delete*. Using this service you can annotate the resource as being an instance of an ontology concept, read labels of a resource or remove the annotations of a resource.
##/informationSources
Getting the list of remote services considered to check for new research resources.
##/labels
Operations about resource labeling: *create*, *read* and *delete*. You can annotates a resource using a label, read a label from a URI, read labels of a resource or remove labels of a resource.  
##/notificationsService
Read the subscription of a URI.
##/researchobjects
Operations for handle [Research Objects (RO)](http://www.researchobject.org). You can create a new RO, set a *Researh Object Dublin Core* property and update, read or remove an existing one.
##/resources
Operations about resources of the system. You can create a resource of a given type (e.g *papers*, *annotations*, *researchObjects*, *informationSources*, *informationSourcesSubscriptions* and even *users*). 
##/searchs
Search research objects using Sparql or Solr queries.
##/users/{USER_ID}/notifications/informationSources
Read notifications of the user identified by USER_ID for one or for all the information sources.
##/users/{USER_ID}/subscriptions/informationSources
Read subscriptions of the user identified by USER_ID for one or for all the information sources.
