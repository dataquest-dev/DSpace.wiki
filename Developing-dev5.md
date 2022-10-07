# Maintain postgres
## Stop DB
docker exec -it --user postgres <DOCKER_ID> bash
## Run psql command in the docker
docker exec -it <DOCKER_ID> psql -U postgres -d dspace -c "SELECT * FROM handle"