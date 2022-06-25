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
 - Each subsequent instruction adds a layer to the image and commits it
 - ***Run Container*** from image ==> ***Execute instruction*** which will ***Make a change*** to running container ==> ***Commit changed container*** to ***Create new image***
 - the `RUN` instruction executes inside a shell using `/bin/sh -c <instruction>` form.
 - To run without a shell the command can be specified in `exec` format e.g. `RUN [ "apt-get", " install", "-y", "nginx" ]`
 - `EXPOSE` instruction tells Docker that the application in the container will use this port

---

### Build the image from the Dockerfile
`docker build -t="mebsp/staticweb" .` Run the build command. `-t` parameter specifies the Docker-Hub repository we want to build and save to. The `.` is the path where the Dockerfile is located.

---

### Run the image
`docker run -d -p 8080:80 --name staticweb docker.io/mebsp/staticweb nginx -g "daemon off;"`

---

### Invoke a URI on command prompt to check the static web is running inside the container

`invoke-webrequest -Uri 'http://localhost:8080'`

![invoke-request](https://user-images.githubusercontent.com/78896340/175779905-b18625b3-372c-4edb-bb4a-7963d739a340.png)

### Update Dockerfile to start web-server automatically

```dockerfile
FROM ubuntu
MAINTAINER Map Ahmed "mp30028@gmail.com"
RUN apt-get update; apt-get install -y nginx
RUN echo 'Hi, This message is from the container' > /var/www/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

![docker-notes-Page-2 drawio](https://user-images.githubusercontent.com/78896340/175792386-3c038e60-8bb1-4e17-851a-3d095d99cc09.png)



Now when the container is started the web-server will start automatically

``` 
docker rm staticweb
docker build -t="mebsp/staticweb" .
docker run -d --name staticweb -p 8080:80 mebsp/staticweb
invoke-webrequest -Uri 'http://localhost:8080'
```


