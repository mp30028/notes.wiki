#### Basic unix commands

`hostname`

`cat /etc/hosts`

`ps -aux`

`apt-get update; apt-get install vim`

---
`scp /path/to/source <uname>@<server>:/path/to/dest`

to remove a directory `rmdir`

`pwd` --> /root

installing unzip `apt install unzip`

---
### How to Create Users in Linux (useradd Command)

#### Create a user 
`sudo useradd -m -r gitwfuser`


#### Setup a password for the user 
`sudo passwd username`

#### Change permissions recursively
`chmod -R 557 /installed-apps`

#### Web resources and examples
[See this for more info on useradd command](https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command)

[See this for more info on permissions](https://www.linuxfoundation.org/blog/blog/classic-sysadmin-understanding-linux-file-permissions)


[See this on ](https://arc.ucar.edu/knowledge_base/68878469)

---

![image](https://user-images.githubusercontent.com/78896340/219867242-fe7ceb1e-f5a8-42c2-bed7-f454be778769.png)

---

killing a running jar which has 'persons-api' in its name `jps | grep "persons-api" | cut -d " " -f 1 | xargs kill -s SIGINT 2> /dev/null`

---

[A very useful way to cut lines](https://linuxize.com/post/linux-cut-command/#view-10-most-frequently-used-commands)

---

Find a running process `ps -ef | grep java`
