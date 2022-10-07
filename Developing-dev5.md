# How to call psql command in the docker
docker exec -it <DOCKER_ID> psql -U postgres -d dspace -c "SELECT * FROM handle"