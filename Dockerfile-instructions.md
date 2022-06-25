## Dockerfile Instructions

[Dockerfile Instructions reference](https://docs.docker.com/engine/reference/builder/)

### CMD
Specifies the command to run when a container is launched. Similar to `RUN` except `RUN` is executed when the container is being built whilst `CMD` is executed when the container is launched

The `CMD` instruction can be overwritten by passing a command in `docker run`. For example

`docker run -i -t mebsp/staticweb /bin/bash -l`