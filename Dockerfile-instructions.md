## Dockerfile Instructions

[Dockerfile Instructions reference](https://docs.docker.com/engine/reference/builder/)

### CMD
Specifies the command to run when a container is launched. Similar to `RUN` except `RUN` is executed when the container is being built whilst `CMD` is executed when the container is launched

The `CMD` instruction can be overwritten by passing a command in `docker run`. For example

`docker run -i -t mebsp/staticweb /bin/bash -l`

---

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

---

### ENTRYPOINT

#### Difference with `CMD`

![docker-notes-ENTRYPOINT vs CMD drawio](https://user-images.githubusercontent.com/78896340/175793832-4e109c21-bfc1-4428-a236-9e2147f171df.png)


