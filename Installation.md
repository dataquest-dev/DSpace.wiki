Instructions for installing this flavor of dspace

# Nginx

Setup that needs to be done in nginx:

## CMDI data for machines
Returning just cmdi metadata must be ensured. 

```nginx

# placed in location block of dspace frontend

# redirect .../handle/123456/123456?format=cmdi to .../cmdi/oai-metadata... which returns just XML file with metadata
# ? at the end of redirect stops nginx from appending original parameters
if ($query_string ~* "format=cmdi"){
    rewrite ^/(.*)handle/(.*)$ http://$http_host/server/cmdi/oai-metadata?metadataPrefix=cmdi&handle=$2? redirect;
}

# if HTTP request to .../handle/123456/123456 contains header "Accept: application/x-cmdi+xml" or similar, redirect
# to the same as above. 
# http_*name*of*header* returns any header, in this case Accept:
if ($http_accept ~ "(.*cmdi.xml*)"){
    rewrite ^/(.*)handle/(.*)$ http://$http_host/server/cmdi/oai-metadata?metadataPrefix=cmdi&handle=$2? redirect;
}

```

***

# Please note

## OAI

There exists fear, that OAI might be unstable. Please check if OAI shows items after adding (or harvesting) many of them.
They should be visible in OAI interface. If something is wrong, either empty site or Error number and short description
will be shown. Check logs of apache-tomcat, try folders `/dspace/log` and `tomcat/logs' (in docker it's usually `/usr/local/tomcat/logs`).


[Inspired by clarin installation wiki](https://github.com/ufal/clarin-dspace/wiki/Installation)