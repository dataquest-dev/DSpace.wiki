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

# Harvesting

How to harvest in the Docker

Related issue: https://github.com/dataquest-dev/dspace-angular/issues/48

0. go to [dspace-angular] - in our case /opt/actions-runner-dq-1/_work/dspace-angular/dspace-angular [[Dataquest-access]]
1. remove entrypoint in the _docker/cli.yml_
2. connect to the docker-cli: `docker-compose --env-file /opt/actions-runner-dq-1/_work/dspace-angular/dspace-angular/build-scripts/import/../run/envs/.default -p dq-d7 -f docker/cli.yml run -v $(pwd)/build-scripts/import/assets:/assets --rm dspace-cli /bin/bash`
3. create collection: `./dspace structure-builder -f /assets/test_community_collection.xml -o /assets/test_import_output.xml -e test@test.edu`
4. prepare collection for harvesting: `./dspace harvest -s -c 123456789/2 -a http://lindat.mff.cuni.cz/repository/oai/request -i hdl_11234_3430 -m dc -t 1 -e test@test.edu`
5. harvest to the collection: `./dspace harvest -r -c 123456789/2 -a http://lindat.mff.cuni.cz/repository/oai/request -i hdl_11234_3430 -m dc -t 1 -e test@test.edu`

**Unresolved problems:**
- The script harvest.sh harvest the items to the collection 123456789/2 but it works only in the first run because database remember all historical collection ids.

