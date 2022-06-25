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


