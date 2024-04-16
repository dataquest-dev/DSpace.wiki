# DOI
To set up DOIs, follow 
https://wiki.lyrasis.org/display/DSDOC7x/DOI+Digital+Object+Identifier
Watch out! The `DATACITE_HOST` in `/config/spring/api/identifier-service.xml` 
is supposed to be `mds(.test).datacite.org` not `api(.test).datacite.org`.

There is also a section about pre-registering DOIs, which partially works
(DOI is known beforehand, but never reserved with DOI provider).

If it is properly registered, the announced DOI is used.

Only Administrator can register DOIs (of the collection or above).



