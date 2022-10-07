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