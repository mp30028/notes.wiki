## Docker Images

Images reside in repositories and repositories in registries. The default registry is the public registry managed by Docker-Inc called **Docker Hub**.

#### Types of Repositories
There are two types. 
 - User Repositories - contain images contributed by users
 - Top Level Repositories - controlled by Docker-Inc

**User repository** names contain the username e.g. `mp30028/sunshine`

**Top Level repository** names are simple names e.g. `ubuntu`

---

### Image management commands
`docker images` - to see a list of images

A repository can contain multiple images each with a tag. To get a specific image specify the tag as part of the name
`docker pull ubuntu:20.01`

### Searching for images
`docker search kafka`

---

### Logging into Docker-Hub
`docker login`

![docker-login-cmd](https://user-images.githubusercontent.com/78896340/175759957-34034550-b4f5-4e70-bc43-006d1f463053.png)

`docker logout` - to logout

### Building images

#### Using commit. 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***Note:*** The recommended way to create an image is to use a **Dockerfile**

1. Start a container
`docker run -it --name my_ubuntu ubuntu /bin/bash`

2. Once inside the container install the web server then `exit`
```
apt-get -yqq update
apt-get -yqq install apache2
exit
```

![docker-install-web-server](https://user-images.githubusercontent.com/78896340/175761502-cd852d0c-971b-411a-a116-2074fa3ae8c3.png)

3. Finally commit the container as an image

```
docker commit -m "playing around with commits" -a "mebsp" my_ubuntu mebsp/apache2:webserver
docker images mebsp/apache2
```
where `-m "<commit_message>` is the commit message and `-a "<author>"` is the author information and `:webservr` is the tag.

![docker-images-check](https://user-images.githubusercontent.com/78896340/175761661-dcd945bb-995f-4807-b4e4-252c2eff2c38.png)

To keep the update lightweight docker only commits the differences between the image the container was created from and the updated state of the container.

4. Running the newly committed image
`docker run -it --name my_apache mebsp/apache2:webserver`

![docker-run-commited-image](https://user-images.githubusercontent.com/78896340/175762671-59033361-2c3b-42c6-9ff2-10be6a6fa063.png)


