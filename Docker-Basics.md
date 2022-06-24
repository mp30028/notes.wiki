#### Basic docker commands

##### Start up an ubuntu container and provide an interactive shell <span id="Start-up-an-ubuntu-container-and-provide-an-interactive-shell">

`docker run -i -t --name my_ubuntu ubuntu /bin/bash`

`-i` flag instructs docker to keep the STDIN from the container open

`-t` flag instructs docker to attach a tty to the container

`exit` to shutdown the running container

`docker start my_ubuntu` to restart a stopped container 

[Documentation on docker run](https://docs.docker.com/engine/reference/commandline/run/)

##### See a list of containers 
`docker ps -a` to see a list of current containers `-a` to show all including stopped containers. `-l` to show the last container

##### Remove a container
`docker rm my_ubuntu`

##### To create a container but not start it
`docker create --name my_ubuntu ubuntu`

[Documentation on docker start](https://docs.docker.com/engine/reference/commandline/create/)

##### To start a container that was created with the create command 
`docker start my_ubuntu`

##### To create a container and attach to it afterwards
```
docker create -it --name my_ubuntu ubuntu /bin/bash
docker start my_ubuntu
docker attach my_ubuntu
```
##### To run a container in detached mode
`docker run --name hello_world -d ubuntu /bin/sh -c "while true; do echo hello world; sleep 1; done"`

![running-detached-container](https://user-images.githubusercontent.com/78896340/175133649-05520512-f42a-460b-a4df-1bcbe27b5527.png)

`docker logs hello_world` to see what is going on inside the container and 

`docker logs -f hello_world` to tail the logs and 

`docker logs --tail 1 hello_world` to tail  the last item 

`docker logs --tail 1 -f hello_world` to tail the last item and follow from there

`docker logs --tail 1 -f -t hello_world` to add a time stamp to the logs

---

##### See processes running in a container 
`docker top hello_world`

##### To see memory, CPU, I/O etc
`docker stats hello_world` 

---

##### Running a process inside an already running container
`docker exec -d hello_world rm /etc/new_hello_config` to silently run the `rm` command inside the running container hello_world

`docker exec -it hello_world ls /etc` to interactively run the `ls` command inside the container

A full end to end example can be seen in the screenshot where the following commands were executed

```
docker ps
docker exec -it hello_world ls /etc
docker exec -d hello_world rm /etc/new_hello_config
docker exec -it hello_world ls /etc
```

![docker-exec](https://user-images.githubusercontent.com/78896340/175204353-52c98cc6-6e39-4ca7-afd5-16d377756158.png)


---

##### Start a new interactive shell inside a running container
`docker exec -it hello_world /bin/bash`

![docker-exec-interactive](https://user-images.githubusercontent.com/78896340/175206196-3aa1096f-b357-4268-9b37-3a2ea7f272ea.png)

`exit` To exit the interactive shell

![docker-exec-exit](https://user-images.githubusercontent.com/78896340/175206805-7aa60f5e-431c-47bd-af8d-4d6b502b3cfd.png)

---
##### Stop or Kill a daemon container

`docker stop hello_world`  sends a SIGTERM signal to the Docker container’s running process. 

![docker-stop](https://user-images.githubusercontent.com/78896340/175207738-35d1870a-1d61-4329-91a5-7b340ce0d815.png)


`docker kill hello_world` sends a SIGKILL signal to the container’s process.

`docker ps -n x` where the `x` flag shows the last `x` containers running or stopped

---
##### Automatic container restarts
`docker run -d --restart=always --name hello_world ubuntu /bin/sh -c "while true; do echo hello world; sleep 1; done"`

`--restart` option can also be set to `--restart=on-failure` or `--restart=on-failure:n` where `n` is the max number of restart attempts

---

##### Inspecting a container

`docker inspect hello_world`

To inspect a particular attribute, use `--format '{{<attribute>}}'`. For example 

`docker inspect -f '{{.NetworkSettings.IPAddress }}'` to query for the IP-Address of the container

To inspect multiple attributes in several containers

`docker inspect -f '{{.Name}} {{.State.Running}} {{.NetworkSettings.IPAddress}}' hello_world my_ubuntu`

---

##### Deleting containers
`docker rm my_ubuntu`

To remove all containers
`docker rm -f 'docker ps -a -q'`. Note `-f` flag will forces deletion of running containers. Otherwise running containers are skipped.

``docker ps -a -q`` will list all container IDs and it's output is used as input to the `docker rm` command


