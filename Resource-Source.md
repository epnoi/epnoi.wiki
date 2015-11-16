A **source** is a repository of one or more [documents](https://github.com/epnoi/epnoi/wiki/Resource-Document). It could be *static* or *dynamic*.


## Static Sources
A **static source** is a repository that will no change along the time. So, once it is processed, never new information will be available from it again.  
Some examples:  
- A single file
```
 http://world.std.com/~rjs/indinf56.pdf
```
- A closed time-based expression, i.e. including *upper* limit, of a digital repository:  
```
http://www.worldsciencepublisher.org/journals/index.php/AASS/oai?from=2012-01-01T00:00:00Z&until=2013-01-01T00:00:00Z
```

## Dynamic Sources
A **dynamic source** is a repository that may will have new documents in the future. This type of resources will be continuously polled by the [hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder) module. Some examples:
- A *digital repository*:
```
http://oa.upm.es/perl/oai2
```
- A *RSS feeder*:
```
http://rss.slashdot.org/Slashdot/slashdot
```
- A *directory*:
```
//192.168.5.125/Public
```
- A *web page*:
```
https://en.wikipedia.org/wiki/Artificial_intelligence
```

## Supported Sources
Currently, our system supports the following *sources*:
- **Open Archives Initiative Protocol for Metadata Harvesting** (AOI-PMH): `http://www.openarchives.org/`
- **Really Simple Syndication** (RSS): `http://www.rssboard.org/rss-specification`  

## Future Integrations

#### Remote file systems:
- *CIFS/SMB*: `smb://foo@myserver.example.com/sharename`
- *FTP/FTPS*: `ftp://[username@]hostname[:port]/directoryname[?options]`
- *Dropbox*: `https://www.dropbox.com/developers`
- *Websites*: `http://papers.nips.cc/`

#### Digital publishers:
- *Elsevier*: `http://dev.elsevier.com/`
- *Figshare*: `http://api.figshare.com/docs/intro.html`
- *arXiv*: `http://arxiv.org/help/api/index`
