1. Setup the LAMP Stack in Docker. [See this for more details](https://github.com/mp30028/notes/wiki/Docker-Setup-LAMP-Stack)

2. Run the container 
`docker run --name lamp-server --volume=absolute\path\to\workspace\folder:/var/www/html -v absolute\path\to\shared\folder:/shared -p 3333:3306 -p 80:80 -it --entrypoint bash -d mp30028/lampbase:latest`

3. Start up the servers and setup the database
* Shell in to the container
* Start the services
* Start the MySql Client
* Create thedatabase and load some data `mysql < thedatabase statements-to-run.sql`
* Create the user `CREATE USER 'newuser' IDENTIFIED BY 'thepassword';`
* Give permissions to the user `GRANT ALL PRIVILEGES ON *.* TO 'newuser';`
* Exit from MySql Client and test the user `mysql -u newuser -pthepassword -h localhost thedatabase --port=3306 --protocol=TCP --host=localhost`

4. PHP logs for Apache2 web server can be found at `/var/log/apache2`. The logs can be tailed with `tail -3f /var/log/apache2/error.log`
