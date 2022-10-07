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