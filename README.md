# Docker Project


# Images
docker build -t name:tag .        # build image
docker images                      # list images
docker rmi image_id                # delete image
docker pull nginx                  # pull from hub

# Containers
docker run -d -p 8080:80 nginx    # run detached, map ports
docker ps                          # running containers
docker ps -a                       # all containers
docker logs container_name         # view logs
docker exec -it container bash     # enter container
docker stop/rm container_name      # stop/delete

# Volumes & Networks
docker volume create mydata
docker run -v mydata:/app/data nginx
docker network create mynet
docker run --network mynet nginx

# Multi-container
docker-compose up -d
docker-compose down
docker-compose logs
