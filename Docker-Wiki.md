##How Docker Works

For a good explanation of how Docker works go here:

[https://blog.docker.com/2015/10/docker-basics-webinar-qa/](https://blog.docker.com/2015/10/docker-basics-webinar-qa/)

In basic terms, Docker containers virtualise the runtime environment of an application. Containers all run on the same host OS i.e they are share a common kernel. As a result they are very lightweight as each container does not need its own OS like in traditional virtualisation. Above the kernel layer sits an "Image" layer. These images can be pulled from Dockerhub. Containers can share a base image as on top of the image layer sits the "Writable" layer where differences between containers are written. Containers can be created and destroyed incredibly quickly. Containers get assigned individual IP address and can be networked e.g. a database container networked to a web server container. Data volumes can be created between host and container to persist data outside of containers.