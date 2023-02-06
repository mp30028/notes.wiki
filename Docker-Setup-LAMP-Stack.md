### Setting up and installing the LAMP stack in an Ubuntu Docker container

1. Pull down the base Ubuntu 20.04 image `docker pull ubuntu:20.04`

2. Start a container based on the image and bring up an interactive shell `docker run --name lamp-container -it ubuntu:20.04 bash`

3. Apply patches etc `apt update` followed by `apt upgrade`

4. Install MySql `apt install mysql-server`

5. Start up MySql `service mysql start`. NB to stop run `service mysql stop`. Note if we were running outside a docker container we would start MySql with `systemctl start mysql.service`

6. You may get an error `[su: warning: cannot change directory to /nonexistent: No such file or directory]`. In this case stop the service and run `usermod -d /var/lib/mysql/ mysql`. This command changes the home directory of the mysql user.

7. You should now be able to start an interactive mysql console type `mysql` and you should see the <i>mysql></i> prompt.

8. Once MySql has been installed and setup commit the image. `docker commit 348716f4b809 lamp-interim-mysql`

9. Check the image has been created `docker images`

10. Now install php and apache webserver `apt install php libapache2-mod-php`

11. start the web-server `service apache2 start`

12. check the status `service --status-all`

13. exit and stop the container

14. commit the container as a local image `docker commit lamp-container lamp-interim-mysql-php`

15. check the image is there

16. Create a new container from image just created `docker run -p 80:80 -p 8080:8080 -p 33060:3306 --name lamp-container-2 -it --entrypoint bash lamp-interim-mysql-php`

17. check that everything is work `http://localhost`. The default web page should show.

18. exit and stop the container and commit it `docker commit lamp-container-2 lamp-base`

19. The base image on docker-hub `docker pull mp30028/lampbase:latest`

#### Creating and starting the container from the mp30028/lampbase image
20. ` docker run --name lamp-server --volume=G:\dev\seedsio-projects\seedsio\www-html:/var/www/html -v G:\dev\seedsio-projects\seedsio\shared:/shared -p 3333:3306 -p 80:80 -it --entrypoint bash -d mp30028/lampbase:latest`

#### Priming the database

21. `create database addressbook;`

22. `mysql addressbook < /shared/create_adressbook_db.sql`

23. `CREATE USER 'addrbkuser' IDENTIFIED BY 'addrbkuser';`

24) `GRANT ALL PRIVILEGES ON *.* TO 'addrbkuser';`

25 Try out the newly created account `mysql -u addrbkuser -paddrbkuser -h localhost addressbook --port=3306 --protocol=TCP --host=localhost`

26. Install MySqli on server where the application runs `apt-get update` followed by `apt-get install php-mysql`