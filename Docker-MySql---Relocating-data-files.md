###  How to move mysql data files from one location to another even on different machines

***Building an image and seeding it with a test database***

1. docker build -t="mp30028/mysqldb" .
2. docker run -d --name addrbook -p 3306:3306 mp30028/mysqldb
3. docker exec -it addrbook bash
4. mysqlsh -u root -proot*P^55word --port=3303
5. \sql
6. show databases

***Reusing the data files with a new or different container***
After removing the orignal container start a new container and mount the same volume used earlier.
1. docker run -d --name testdb -v /data/mysqldb:/var/lib/mysql -p 3306:3306 mysql:8.0.29
2. docker ps
3. docker exec -it testdb bash
4. mysqlsh -uroot -proot*P^55word --port=3306


***Moving the data volumes to windows from linux could create an issue***
Message such as this one

```
Different lower_case_table_names settings for server ('2') and data dictionary ('0').
Data Dictionary initialization failed.
Aborting
```

***To fix this***
1. Stop your_container
2. Transfer the contents of the folder to the another place (clear the folder)
3. Run as Administrator in a terminal `fsutil file setCaseSensitiveInfo path\to\cleared\folder`
4. Move back saved data to path\to\cleared\folder
5. Start the docker container