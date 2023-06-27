## Multiple instances running on [dev-5.pc](http://dev-5.pc/)

There are several active instances on dev-5, each on its own port, built from its own branch:

| branch | version | customer | port | link | link-comm | note |
|---|---|---|---|---|---|---|
| dtq-dev | 7.2  |  --- | 82  | http://dev-5.pc:82/login  | http://dev-5.pc:82/community-list | --- |
| dtq-dev-7.5 | 7.5  | Praha?  | 85  | http://dev-5.pc:85/login  | http://dev-5.pc:85/community-list | uses dtq S3 on Amazon |
| cutomer/TUL | 7.5  | TU Liberec  | 86  |  http://dev-5.pc:86/login | http://dev-5.pc:86/community-list | --- |

Last digit of port also signifies container numbers (e.g. `dspacedb2` or `dspace-angular5`).

When creating new deployment, `deploy.yml` must be modified.



## Importing data to dev-5
If you want to import data to dev-5, first you need erased database. 
Go to dspace-angular repo, click Actions, select Erase Database and dispatch the run.

![image](https://github.com/dataquest-dev/DSpace/assets/88670521/7053f5a9-c733-4ae1-b7a5-fb0b114bccdc)


Note, this assumes running dspace on dev-5. If it is not running, first dispatch deploy dspace
Also note that things take time. 2 or 3 minutes should suffice in each case...

Then you can import from python api. Since we want to import sensitive data, that cannot be uploaded
anywhere, data import must run locally. Download dspace python api project, set `data_import_location`
in `const.py` and run in Docker like usual. 

## Maintain postgres
### Stop DB
docker exec -it --user postgres <CONTAINER_ID> bash
### Create DB
docker exec -it <CONTAINER_ID> createdb --username=dspace --owner=dspace --encoding=UNICODE dspace
### Create extension
docker exec -it 72849f84e051 psql --username=dspace dspace -c "CREATE EXTENSION pgcrypto;"
### Run psql command in the docker
docker exec -it <CONTAINER_ID> psql -U dspace -d postgres -c "DROP DATABASE dspace;
### Connect to the dspace database
docker exec -it <CONTAINER_ID> psql -U dspace -d dspace bash
### Select from dspace database
docker exec -it <CONTAINER_ID> psql -U dspace -d dspace -c "SELECT * FROM handle"
### Restart sequence (start counting from 1)
docker exec -it <CONTAINER_ID> psql -U dspace -d dspace -c "ALTER SEQUENCE <SEQUENCE_NAME> RESTART WITH 1;"
docker exec -it <CONTAINER_ID> psql -U dspace -d dspace -c "UPDATE <TABLE_NAME> SET <ID_COLUMN>=nextval('<SEQUENCE_NAME>');"
### Connect to debug directly on dev-5
It is possible to allow debug connection to dev-5. 
It is necessary to issue command 

`sudo docker exec -d dspace /usr/local/tomcat/bin/redebug.sh` 

on dev-5 ssh command line.
Then it is possible to connect with following configuration:
![image](https://user-images.githubusercontent.com/88670521/220859449-d43c89a1-484e-468c-b4ae-1c85d533ed13.png)
After finishing debugging, issue command

`sudo docker exec -d dspace /usr/local/tomcat/bin/undebug.sh` 

to forbid debugging connections.

Note: Please wait between issuing commands for redebug and undebug at least for a minute or ensure through `docker logs dspace` that server is running, before issuing the commands. 