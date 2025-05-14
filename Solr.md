### What is Solr

Solr is a free, open-source search engine. It helps find information quickly in large amounts of text or data. Solr is often used on websites or apps to power search boxes. It works by creating an index, which is like a map of the data, so it can search faster. You send it a query (a question), and Solr finds matching results using the index. It supports features like filtering, sorting, and showing suggestions. Solr uses a web-based API, so other programs can talk to it easily.

### Local run
- Solr is runnin at http://localhost:8983/solr. Where are defined 4 cores (authority, oai, search, statistic). Each cores has files attached after build in [dspace]/solr/.For local run is necessery to copy this 4 files to your local solr [solr]/server/solr/configsets/search/conf/. 
- these cores are defined in schema.xml based on core name in path. 
- in .xml there are defined fields of indexes defined in files as for example submission-forms.xml.
- you can run/stop/restart local solr as `solr restart -p 8983`

## Suggestion
For solr suggestions (like suggestions for authors when item is creating) are defined by SuggestionRestController - filter method. Solr returns all options for searching index (like sor-author) and based on filtered value and filtering only values contained this search values from solr result -processSolrSearchSerults. In fronthent there is ds-dynamic-autocomplete.component.ts.

##How to improve fast of build
When some change is made in schema.xml, the build can be made as:
0. stop running tomcat
1. stop solr
2. copy your changes from schema.xml (code) to [dspace]/solr/[core]/conf/schema.xml and to [solr]/server/solr/configsets/search/conf/[core]/conf/schema.xml
3. start solr
4. restart database
5. run in [dspace]/bin dspace index-discovery -b (if you made changes in field definition)
6. start tomcat