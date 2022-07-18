# Database

In order to connect to database, follow these steps:

0. If run in docker, first exec into it like so: `sudo docker exec -it dspacedb /bin/bash`
1. Then login to postgres with user dspace like so: `psql -U dspace`
   1.1 As shell suggests, type help for help.
2. Misc useful commands:
   2.1 `\dt` to see all tables
   2.2 `\d _tablename_ ` to describe table, e.g. `\d eperson`


