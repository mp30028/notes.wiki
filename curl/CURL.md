

## Using CURL for FTP and SFTP

#### FTP Login
`curl  -P - --insecure "ftp://82.45.34.23:21/" --user "testuser:testpassword"`
 
#### FTP Upload
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/" --user "testuser:testpassword" -T "C:\test\testfile.xml" --ftp-create-dirs`
 
#### FTP Download
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/testfile.xml" --user "testuser:testpassword" -o "C:\test\testfile.xml" --ftp-create-dirs`

#### FTP Rename
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/" --user "testuser:testpassword" -Q "-RNFR /CurlPutTest/testfile.xml"  -Q "-RNTO /CurlPutTest/testfile.xml.tmp"   --ftp-create-dirs`
 
#### FTP Delete
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/testfile.xml" --user "testuser:testpassword" -Q "–DELE  /CurlPutTest/testfile.xml" --ftp-create-dirs`

#### FTP Make directory
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/test" --user "testuser:testpassword" -Q "-MKD /CurlPutTest/test"  --ftp-create-dirs`
 
#### FTP Remove directory
`curl -p - --insecure  "ftp://82.45.34.23:21/CurlPutTest/test" --user "testuser:testpassword" -Q "-RMD /CurlPutTest/test"  --ftp-create-dirs`
 
--- 

### CURL WITH SFTP
SFTP or “SSH File Transfer Protocol or “Secure File Transfer Protocol”. Used to transfer the data over a secure connection.

#### SFTP Login
`curl  -k "sftp://83.46.38.23:22/" --user "testuser:testpassword"`

#### SFTP Upload
`curl  -k "sftp://83.46.38.23:22/CurlPutTest/" --user "testuser:testpassword" -T "C:\test\testfile.xml" --ftp-create-dirs`

#### SFTP Download
`curl  -k "sftp://83.46.38.23:22/CurlPutTest/testfile.xml" --user "testuser:testpassword" -o "C:\test\testfile.xml" --ftp-create-dirs`
 
#### SFTP Rename
`curl  -k "sftp://83.46.38.23:22/CurlPutTest/" --user "testuser:testpassword" -Q "-RENAME ‘/CurlPutTest/testfile.xml’  ‘/CurlPutTest/testfile.xml.tmp’"   --ftp-create-dirs`

#### SFTP Delete
curl  -k "sftp://83.46.38.23:22/CurlPutTest/ " --user "testuser:testpassword" -Q "–RM /CurlPutTest/testfile.xml" --ftp-create-dirs
 
#### SFTP Make directory
curl  -k "sftp://83.46.38.23:22/CurlPutTest/test " --user "testuser:testpassword" -Q "–MKDIR /CurlPutTest/Test" --ftp-create-dirs
 
#### SFTP Remove directory
curl  -k "sftp://83.46.38.23:22/CurlPutTest/test " --user "testuser:testpassword" -Q "–RMDIR /CurlPutTest/Test" --ftp-create-dirs
 
---

#### CURL REFERENCE
Docs can be found [here](https://curl.se/docs/) - https://curl.se/docs

#### CURL DOWNLOADS
Download from [here](https://curl.se/download.html) - https://curl.se/download.html