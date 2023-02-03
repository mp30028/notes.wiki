1. [Plans](https://github.com/mp30028/notes/wiki/plans.Layout)
2. [Docker Notes](https://github.com/mp30028/notes/wiki/Docker-Notes)
3. [Basic Unix](https://github.com/mp30028/notes/wiki/Basic-Unix)
4. [Current Stuff - chatapp](https://github.com/mp30028/notes/wiki/chatapp)
5. [Searching on GitHub](https://docs.github.com/en/search-github)
6. [Reactive Programming](https://github.com/mp30028/notes/blob/main/docs/reactive-programming.md)
7. [Fixes for issues encountered](https://github.com/mp30028/notes/wiki/Fixes)
8. [Docker Related Notes](https://github.com/mp30028/notes/wiki/Docker-Related)
9. [PHP Related](https://github.com/mp30028/notes/wiki/PHP-Related)


---
`scp /path/to/source <uname>@<server>:/path/to/dest`

to remove a directory `rmdir`

`pwd` --> /root

installing unzip `apt install unzip`

---
***Creating an image to run chat-app-modular***
1. Get the base image. `docker pull openjdk:18`
2. Create a container from the base image. `docker create --name docked-chatapp openjdk:18`
3. Check everything is ok. Check the images `docker images`. Check the containers `docker ps -a`
4. Remove a container `docker rm  docked-chatapp`
5. Create and start the container with an interactive shell `docker run -it --name docked-chatapp openjdk:18 bash`
6. To create and start with folder mounted by the container add the `-v G:\path\to\scripts:/usr/scripts` option to the above command. `docker run -it --name docked-chatapp -v G:\path\to\scripts:/usr/scripts openjdk:18 bash`
7. Remove a local image `docker rmi openjdk:latest` 

