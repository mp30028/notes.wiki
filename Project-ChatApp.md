chatapp is a modular project to build a reactive chat app using spring boot and mongodb.

The repository can be found at https://github.com/mp30028/chatapp-modular

---
***Creating an image to run chat-app-modular***
1. Get the base image. `docker pull openjdk:18`
2. Create a container from the base image. `docker create --name docked-chatapp openjdk:18`
3. Check everything is ok. Check the images `docker images`. Check the containers `docker ps -a`
4. Remove a container `docker rm  docked-chatapp`
5. Create and start the container with an interactive shell `docker run -it --name docked-chatapp openjdk:18 bash`
6. To create and start with folder mounted by the container add the `-v G:\path\to\scripts:/usr/scripts` option to the above command. `docker run -it --name docked-chatapp -v G:\path\to\scripts:/usr/scripts openjdk:18 bash`
7. Remove a local image `docker rmi openjdk:latest` 