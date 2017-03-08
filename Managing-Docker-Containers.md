**Getting the IP for the VM Host when running Docker-Toolbox on Windows**

When running Docker Toolbox on windows the Docker engine runs on a Linux VirtualBox Host. Run this command to get its IP address, where "default" is the hostname (if you didn't change anything when ToolBox was installed this is probably the host name):

`docker-machine ip default`

or you can run:

`docker-machine ls`

**Removing multiple containers that share a common base image**

`docker ps -a -q --filter=ancestor=docker-image| xargs -I {} docker rm {}`

... where docker-image is set to the name of the relevant image.