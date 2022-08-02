Also checkout  
- [Tips and tricks](Tips-and-tricks)
- [[CLI-commands]]



[//]: # (This should be comment)
[//]: # (This serves more like a future reference than actual table of contents)
Contents:
- [Database](#Database)
- [Code](#Code)

# Database

In order to connect to database, follow these steps:

0. If run in docker, first exec into it like so: `sudo docker exec -it dspacedb /bin/bash`
1. Then login to postgres with user dspace like so: `psql -U dspace`
   (You might need to locate psql. It can be placed in postgres installation folder or in its subfolder `/bin` ) 
	- As shell suggests, type help for help.
2. Misc useful commands:
	- `\dt` to see all tables
	- `\d tablename` to describe table, e.g. `\d eperson`	
	- `select * from eperson;` to see all entries in eperson. Note the *;* here, which is missing in `\d` commands.

# Code

## Define autocomplete input field
In _dspace/config/submission-forms.xml_ set input type to `<input-type>autocomplete</input-type>` and the values will be loaded from the appropriate metadata field.


