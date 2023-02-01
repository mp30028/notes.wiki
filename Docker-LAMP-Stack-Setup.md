### Setting up and installing the LAMP stack in an Ubuntu Docker container

1. Pull down the base Ubuntu 20.04 image `docker pull ubuntu:20.04`

2. Start a container based on the image and bring up an interactive shell `docker run --name lamp-container -it ubuntu:20.04 bash`

3. Apply patches etc `apt update` followed by `apt upgrade`

4. Install MySql `apt install mysql-server`

5. Start up MySql `systemctl start mysql.service`