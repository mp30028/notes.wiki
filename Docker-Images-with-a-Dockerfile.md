### Create a Dockerfile.

```dockerfile
FROM ubuntu
MAINTAINER Map Ahmed "mp30028@gmail.com"
RUN apt-get update; apt-get install -y nginx
RUN echo 'Hi, This message is from the container' > /var/www/html/index.html
EXPOSE 80
```
##### Points to note
 - A ***Dockerfile*** always starts with `FROM` statement. This is the base-image
 - Each subsequent command adds a layer 

---

### Build the image from the Dockerfile
`docker build -t="mebsp/staticweb" .` Run the build command. `-t` parameter specifies the Docker-Hub repository we want to build and save to. The `.` is the path where the Dockerfile is located.