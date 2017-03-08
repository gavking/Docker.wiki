##Getting Started##

Docker Compose can be used to specify and quickly deploy multiple Docker containers using a docker-compose.yml file. This file can used with a "Dockerfile" that specifies a docker image to construct.

A quick example that I tested and found works is here:
[Docker Compose Getting Started](https://docs.docker.com/compose/gettingstarted/)

If using Docker-Toolbox on Windows be sure to put all the files in a new folder in 'C:/users/username/' so that they can be shared between the Windows Host and the VirtualBox VM. This share is setup when ToolBox was installed.

##Example docker-compose.yml file##

    version: '2'
    services:
      web:
        build: .
        ports:
            - "5000:5000"
        volumes:
            - .:/code
    redis:
        image: "redis:alpine"

This Compose file defines two services, web and redis. The 'web' service: Uses an image that’s built from the Dockerfile in the current directory. Forwards the exposed port 5000 on the container to port 5000 on the host machine. Mounts the project directory on the host to /code inside the container, allowing you to modify the code without having to rebuild the image. The 'redis' service uses a public Redis image pulled from the Docker Hub registry

##Commands##

`docker-compose` - lists all the commands that docker-compose accepts

`docker-compose up -d` - Reads the compose file and creates the containers. The '-d' flag runs it as a daemon so the CLI is still available after it runs.

`docker-compose run [service]` - used to run commands inside the containers listed as service in docker-compose.yml

**Examples:**
`docker-compose run web pwd` - lists the pwd for containers listed as web in docker-compose.yml
`docker-compose run web env` - lists the environment where 'web' is a service specified in the docker-compose.yml file.