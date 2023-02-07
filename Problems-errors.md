# Laggy dspace
## Solr memory
DSpace uses solr for searches and for caching some data. If many users add extremely long text data or create items with extremely long descriptions (or other fields), solr might have trouble with memory and might crash.
### How to detect
DSpace appears non-functional, impossible to find communities, collections, items.. when clicking on [Catalogue](http://dev-5.pc/community-list):
![image](https://user-images.githubusercontent.com/88670521/217223557-ad66d58f-90f3-4116-96b8-764570b40458.png)

site is just loading and no results are visible

### What to do? (in docker environment)
#### Short term
Nothing. Solr will restart itself and work normally in a few tens of seconds or minutes. It might happen that it fails several times in a row for the same entry, but it will resolve the problem eventually.
#### Long term
##### Check memory
Check and/or increase memory. To check, enter solr docker `docker exec -it dspacesolr bash` and execute `solr status`
![image](https://user-images.githubusercontent.com/88670521/217224229-964141aa-9c2e-4502-b602-b0844764440a.png)

last line shows currently used memory and max memory. If it's low, it can be increased
##### Increase memory
In our case, docker-compose-rest.yml must be modified. 
https://github.com/dataquest-dev/dspace-angular/blob/bf743b702de6b09c292911d14f6771b42b37e5c9/docker/docker-compose-rest.yml#L116
Command `solr -f -m 4g` (where -m 4g is argument specifying 4GB of memory) can be modified to for example `solr -f -m 8g`. Then rerun deploy of dspace, preferably from github action on front-end repository. Similar procedure is to be expected when running outside of docker.


# Known Errors
## Failing integration tests
- WorkspaceItemRestRepositoryIT.lookupPubmedMetadataTest is still failing in vanilla DSpace also.
- WorkspaceItemRestRepositoryIT.createPubmedWorkspaceItemFromFileTest is failing after some our change. If is run only this test it pass but if are run all tests it pass. The test fail in the `PubmedImportMetadataSourceServiceImpl.splitToRecords`, row 329, code: `OMElement element = records.getDocumentElement();`