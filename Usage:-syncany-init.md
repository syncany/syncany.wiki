
#### Example: Create new repository (interactive mode)
```
$ sy init --create-target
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

#### Example: Create new repository (with prefilled settings)
```
$ sy init --plugin=s3 -o accessKey=AKIAJL7... -o secretKey=... -o bucket=syncanytest3 -o location=EU
(...)
```
