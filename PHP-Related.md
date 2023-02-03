1. Setup the LAMP Stack in Docker. [See this for more details](https://github.com/mp30028/notes/wiki/Docker-Setup-LAMP-Stack)

2.Run the container 

`docker run --name lamp-server --volume=absolute\path\to\workspace\folder:/var/www/html -v absolute\path\to\shared\folder:/shared -p 3333:3306 -p 80:80 -it --entrypoint bash -d mp30028/lampbase:latest`