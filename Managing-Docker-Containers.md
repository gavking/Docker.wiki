**Removing Containers that share a common base image**

`docker ps -a -q --filter=ancestor=docker-image| xargs -I {} docker rm {}`

... where docker-image is set to the name of the relevant image.