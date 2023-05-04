# Run a container in interactive mode
> docker container run -i -t --name mycontainer ubuntu /bin/bash
*** --name : nom du container
*** Ubuntu : à remplacer avec l'image
*** /bin/bash : commande à executer
*** -i : mode interactif

# Liste image 
> docker images

# Build image from Dockerfile
* create dockerfile into a dedicated folder
> docker build . -t "{nom image}:Dockerfile"

# Show running containers
> docker ps

# show all containers
> docker ps -a

# remove containers
> docker rm ID (ie.76189d4455f9)

# connect a running container
> docker exec -it 55ff782b9eb3 /bin/bash