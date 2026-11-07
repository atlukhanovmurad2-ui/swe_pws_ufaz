TO run the program:
python -m src.app

Before running the container create a new docker group in the terminal:
newgrp docker

Validate:
groups  

docker must appear in the line

docker start - start an existing container
docker run - create a new container
docker stop -stop a container
docker rm -delete the container