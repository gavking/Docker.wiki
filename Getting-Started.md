##Installing Dockers on Windows

First install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)  
If you haven't got Windows Pro, grab and install [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/).  

This creates a Linux VirtualBox VM called "default" which will run the Docker Engine. 

##Launching Docker

Run the Docker Quickstart Terminal

`docker`  //shows a list of Docker commands  
`docker run hello-world`  //useful for testing the docker installation

##Docker Images

A list of docker images can be found on [DockerHub](https://hub.docker.com/)  
`docker images`  //lists all images currently downloaded

##Remove Images
`docker rmi the_image`

##Creating Containers

`docker run docker-image` //creates and starts a container from selected image  

## Listing Containers  

`docker ps -a`  //list all running containers
`docker container-list -a`  //lists all containers including those not running

## Starting and Stopping Containers  

`docker start container_name` //starts the selected container  
`docker stop container_name`  //stops the selected container

## Opening a bash terminal in Container

`docker exec -it container_name /bin/bash`  //opens an interactive terminal

## Managing the Docker Machine Host

`docker-machine ls`  //lists details about the host running the Docker Engine, including IP address
