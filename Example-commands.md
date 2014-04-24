This page lists a few examples of things you can do with the Syncany command line interface.

#### List all available plugins (including snapshots
```
$ sy plugin list --snapshots
Id     | Name      | Local Version                              | Remote Version                             | Inst. | Upgr.
-------+-----------+--------------------------------------------+--------------------------------------------+-------+------
ftp    | FTP       |                                            | 0.1.0+SNAPSHOT.1404181428.git1a14769       |       | yes  
local  | Local     | 0.1.2-alpha+SNAPSHOT.1404200229.gitadd2848 |                                            | yes   |      
rest   | Amazon S3 |                                            | 0.1.0+SNAPSHOT.1404182149.gitb7b2918       |       | yes  
s3     | Amazon S3 | 0.1.0+SNAPSHOT.1404182252.git78f0f1a       |                                            | yes   |      
sftp   | SFTP      |                                            | 0.1.0-alpha+SNAPSHOT.1404191549.git10ae8b7 |       | yes  
webdav | WebDAV    | 0.1.0-alpha+SNAPSHOT.1404200235.git79d610f | 0.1.0-alpha+SNAPSHOT.1404192343.git93fdc0b | yes   | yes  
```
#### Install an available plugin
```
$ sy plugin install sftp --snapshot
Plugin successfully installed from https://www.syncany.org/dist/plugins/snapshots/sftp/syncany-plugin-sftp-0.1.0-alpha+SNAPSHOT.1404191549.git10ae8b7.jar
Install location: /home/pheckel/.config/syncany/plugins/syncany-plugin-sftp-0.1.0-alpha+SNAPSHOT.1404191549.git10ae8b7.jar

Plugin details:
- ID: sftp
- Name: SFTP
- Version: 0.1.0-alpha+SNAPSHOT.1404191549.git10ae8b7
```

#### Remove installed plugin
```
$ sy plugin remove sftp
Plugin successfully removed.
Original local was /home/pheckel/.config/syncany/plugins/syncany-plugin-sftp-0.1.0-alpha+SNAPSHOT.1404191549.git10ae8b7.jar
```

#### Create new repository (interactive mode)
```
$ sy init -t
Choose a storage plugin. Available plugins are: local, s3, webdav
Plugin: local

Connection details for Local connection:
- Local Folder: /tmp/x

The password is used to encrypt data on the remote storage.
Choose wisely!

Password (min. 10 chars): 
Confirm: 

WARNING: The password is a bit short. Less than 12 chars are not future-proof!
Are you sure you want to use it (y/n)? y

Generating master key from password (this might take a while) ...

Repository created, and local folder initialized. To share the same repository
with others, you can share this link:

   syncany://storage/1/y8aqJUCsXqPtH9Ku+aoAKAKO0vccIUH32k/tPRCineNLLcCUDGHuGRBklmvhciUCe7WbTNw9M7sHN1z8V0HZ+A==-U3kCBQE6vaVzgXOJ0LJ1IdcCAaje3G5GTYV+4EMtSz/1bl9gDlWYu5CD8fjlOmUCdGAenEVvXjCiOZ3bL7ELZXIsshZPP2xJnQHguaf3WeL/mmVOjeSRT53fvBVonsTVzpJpvrFFceAXMnUb9PwOJOqOtljX00sUWSNMV/BMy4mUR5M0drTKLNzI9xX5rRtUWZufVtu7u0JZLUdI1b+IoMYOzCGwMC7xp3LwdlLw6l5dmQ9ngJAynM9qPxvuWiaN/4iPsto3rBxkBKGPf+bFTHFoqXv1ZmHoGDg0IhuXkzOxLw==

This link is encrypted with the given password, so you can safely share it.
using unsecure communication (chat, e-mail, etc.)

WARNING: The link contains the details of your repo connection which typically
         consist of usernames/password of the connection (e.g. FTP user/pass).
```

#### Create new repository (with prefilled settings)
```
$ sy init -P s3 -o accessKey=AKIAJL7... -o secretKey=... -o bucket=syncanytest3 -o location=EU
(...)
```

#### Connect to an existing repository (with prefilled settings)
```
sy connect --plugin=webdav --plugin-option=url=http://dav.example.com/repo1 --plugin-option=username=pheckel --plugin-option=password=<somepass>

Password: (user enters password)

Creating master key from password (this might take a while) ...

Repository connected, and local folder initialized.
You can now use the 'syncany' command to sync your files.
```

#### Add proxy configuration
The proxy config (and other system properties) can be added by creating/editing the `%AppData%\Syncany\userconfig.xml` or `~/.config/syncany/userconfig.xml` file:

```xml
<userConfig xmlns="http://syncany.org/userconfig/1">
   <systemProperties>
      <property name="http.proxyHost">your.proxy.host.tld</property>
      <property name="http.proxyPort">8080</property>
      <property name="https.proxyHost">your.proxy.host.tld</property>
      <property name="https.proxyPort">8080</property>
   </systemProperties>
</userConfig>
```
