# Maintain postgres
## Stop DB
docker exec -it --user postgres <DOCKER_ID> bash
## Run psql command in the docker
docker exec -it <CONTAINER_ID> psql -U dspace -d postgres -c "DROP DATABASE dspace;