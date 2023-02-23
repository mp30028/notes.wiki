## Setting up SSL (https) for an application

### Register domain and configure DNS
Before SSL can be enabled for an application it should already be accessible via plain http such as `http://some.registered.domain/`

### Get a SSL certificate from a Certificate Authority (CA)
There are many ways to do this, including creating a self signed certificate. 

A nice option is to request a certificate from [Let's Encrypt](https://letsencrypt.org/). They have a [Getting Started Page](https://letsencrypt.org/getting-started/) with several options. The most straight forward of these is the **With Shell Access** option using **Certbot**, a client tool to request certificates from [Let's Encrypt](https://letsencrypt.org/)

#### Instructions

1. SSH into the remote host running your application, as a user with sudo privileges.

2. Install **Snap**. 
Snap is a software packaging and deployment tool and should already be installed on an Ubuntu system. Run `sudo snap install core; sudo snap refresh core` to check that it is there and up to date. If not then it can be installed using these [Instructions](https://snapcraft.io/docs/installing-snap-on-ubuntu)

3. Check **Certbot** is not already installed and if installed remove it. To do this run `sudo apt-get remove certbot`

4. Install **Certbot**. `sudo snap install --classic certbot`

5. Create a symlink so that **Snap** installs **Certbot** in the `/usr/bin` directory. `sudo ln -s /snap/bin/certbot /usr/bin/certbot`

5. Get the certificate using **Certbot** by running `sudo certbot certonly`. It will output something like the following and pause for input

```
>># sudo certbot certonly
Saving debug log to /var/log/letsencrypt/letsencrypt.log

How would you like to authenticate with the ACME CA?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
1: Runs an HTTP server locally which serves the necessary validation files under
the /.well-known/acme-challenge/ request path. Suitable if there is no HTTP
server already running. HTTP challenge only (wildcards not supported).
(standalone)
2: Saves the necessary validation files to a .well-known/acme-challenge/
directory within the nominated webroot path. A seperate HTTP server must be
running and serving files from the webroot path. HTTP challenge only (wildcards
not supported). (webroot)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 1
```
At input prompt **select option 1**. You should then see the following prompt


```
Please enter the domain name(s) you would like on your certificate (comma and/or
space separated) (Enter 'c' to cancel): mp30028.com www.mp30028.com
Requesting a certificate for mp30028.com and www.mp30028.com
```

At input prompt provide the domain names for which the certificate is being requested. If everything goes well you should see something like the following.

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/my-domain/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/my-domain/privkey.pem
This certificate expires on 2023-05-23.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
 * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
 * Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

6. Note the locations where the key and certificate files are located in the **Certbot** output. 

```
Certificate is saved at: /etc/letsencrypt/live/my-domain/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/my-domain/privkey.pem
```

### Convert the certificates to a format that Java applications can use
7. Convert certificate and private key to PKCS#12 format. **Certbot** has got the private key and certificate but they are in PEM format, which can not be used by a Java Program.

a) Start by making a folder to which the application can access easily and `cd` into it.

b) Run this command to convert and create the PKCS#12 format certificate file
`openssl pkcs12 -export -out mycert.p12 -in /etc/letsencrypt/live/my-domain/fullchain.pem -inkey /etc/letsencrypt/live/my-domain/privkey.pem`

c) When the above command is run it will prompt for password. 

```
Enter Export Password:
Verifying - Enter Export Password:
```
Create one and make a note of it. It will be needed when configuring the java application.

If everything went right you should now have the **mycert.p12** (or whatever filename you provided to the `-out` parameter in the command) file in your folder

`>>># ls` should show the `mycert.p12` file


### Configure the Java Application to use SSL

8. Update the application.properties file by adding the following. For the `server.ssl.key-store-password` add the **export password** you noted earlier

```
server.ssl.key-store=/installed-apps/my_certs_folder/mycert.p12
server.ssl.key-store-password=*********
server.ssl.key-store-type=PKCS12
```
**IMPORTANT** For security reasons, avoid committing the `application.properties` file with `server.ssl.*` property values to GitHub. Consider creating environment variables and referencing them in the `application.properties` instead.

9. You should not have to make any other changes and should be able to run the application as usual. Once the application is running you should be able to access with both **http** and **https**. If you want to disable **http** you will need to make some code changes for a spring boot application.
