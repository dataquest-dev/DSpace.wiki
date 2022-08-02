## Nginx

Setup that needs to be done in nginx:

### CMDI data for machines
Returning just cmdi metadata must be ensured. 

```nginx

if ($query_string ~* "format=cmdi"){
            rewrite ^/(.*)handle/(.*)$ http://$http_host/server/cmdi/oai-metadata?metadataPrefix=cmdi&handle=$2? redirect;
        }

        if ($http_accept ~ "(.*cmdi.xml*)"){
            rewrite ^/(.*)handle/(.*)$ http://$http_host/server/cmdi/oai-metadata?metadataPrefix=cmdi&handle=$2? redirect;
        }

```










***

[Inspired by clarin installation wiki](https://github.com/ufal/clarin-dspace/wiki/Installation)