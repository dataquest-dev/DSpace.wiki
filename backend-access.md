# Database

In order to connect to database, follow these steps:

0. If run in docker, first exec into it like so: `sudo docker exec -it dspacedb /bin/bash`
1. Then login to postgres with user dspace like so: `psql -U dspace`
	- As shell suggests, type help for help.
2. Misc useful commands:
	- `\dt` to see all tables
	- `\d _tablename_ ` to describe table, e.g. `\d eperson`	
	- `select * from eperson;` to see all entries in eperson. Note the ; here, which is missing in \d commands.


