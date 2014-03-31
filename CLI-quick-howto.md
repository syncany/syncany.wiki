This is a **very short** howto. Check out the **[full example](wiki/CLI-full-example)** if you'd like more details or explanations.
#### 1. Download and install the CLI
```
$ wget http://syncany.org/dist/syncany_0.1.0-alpha_all.deb
$ sudo dpkg -i syncany_0.1.0-alpha_all.deb
``` 

#### 2. Create new repository (and connect to it)
The follow commands create a remote repository and initialize the local folder
```
$ sy init
Choose a storage plugin. Available plugins are: ftp, local, webdav
Plugin: ftp

Connection details for FTP connection:
- Hostname: example.com
- Username: ftpuser
- Password (not displayed): 
- Path: /repo-folder
- Port (optional, default is 21): 

The password is used to encrypt data on the remote storage.
Choose wisely!

Password (min. 10 chars): (user enters repo password)
Confirm: (user repeats repo password)

Generating master key from password (this might take a while) ...

Repository created, and local folder initialized. To share the same repository
with others, you can share this link:

syncany://storage/1/csbxyS6AA+bSK7OxbOxYQXyeouMeoUHLbUbyQPcHEJEusWMIgI75V7Kas6qU8Hn7nP9PFyh5ARH7Yz84wR4V9A==-
U3kCBQEkETMCsy0W7yqMP68CAYJMbDxqSlXoQxMwxmOcL+sgJEaSzyfyXWYQoAsCs10jrpNhYA73aToIoxSBS7JVsPUTO09Y8nNuLLoTixtiA
6sjyeSi+Sxr5deIccl8ywiCTGRZyILgqcocCkL/mJ0ZMc4giQ1Ft6YwE4HrYv8cWy7cldkeMFMqOFxqL36U92wJkhvB0vZqiQFdv00OONSdZM
Z5lx2HS5UN4JtkoAe45ePy0FsBaH5CK4Z2L1d4W/aJtQPAR+5nB1z5t/SHwMq9nsBsFjO8SPMaotaO1w0ju7onMjwjUdWyy+RxiFpuFw==

This link is encrypted with the given password, so you can safely share it.
using unsecure communication (chat, e-mail, etc.)

WARNING: The link contains the details of your repo connection which typically
         consist of usernames/password of the connection (e.g. FTP user/pass).
```




Now that Client A is connected to the repository, he/she can sync files with the repository by using `sy up` and `sy down`. Obviously this doesn't make much sense without another user.

##### 3.2. Client B connects to the repository (using a syncany:// link)
To connect a client to an existing repository, the `sy connect` command can be used. If a `syncany://` link exists, it can be passed to the command (like in this example). The link contains all the connection data (here: the local folder; for FTP: host/user/pass/etc.). If no link is present, the command will ask for the connection details.
```
pheckel@pbox:~/clientB$ sy connect syncany://storage/1/csbxyS6AA+bSK7OxbOxYQXyeouMeoUHLbUbyQPc
HEJEusWMIgI75V7Kas6qU8Hn7nP9PFyh5ARH7Yz84wR4V9A==-U3kCBQEkETMCsy0W7yqMP68CAYJMbDxqSlXoQxMwxmOc
L+sgJEaSzyfyXWYQoAsCs10jrpNhYA73aToIoxSBS7JVsPUTO09Y8nNuLLoTixtiA6sjyeSi+Sxr5deIccl8ywiCTGRZyI
LgqcocCkL/mJ0ZMc4giQ1Ft6YwE4HrYv8cWy7cldkeMFMqOFxqL36U92wJkhvB0vZqiQFdv00OONSdZMZ5lx2HS5UN4Jtk
oAe45ePy0FsBaH5CK4Z2L1d4W/aJtQPAR+5nB1z5t/SHwMq9nsBsFjO8SPMaotaO1w0ju7onMjwjUdWyy+RxiFpuFw==

Password: (user enters repo password)

Creating master key from password (this might take a while) ...

Repository connected, and local folder initialized.
You can now use the 'syncany' command to sync your files.
```

#### 4. Synchronizing files
##### 4.1. Manually synchronizing files
Once the two clients are connected, files can be synced between them using the commands `sy up` and `sy down`. Let's assume Client B creates a file *firstfile.txt* and wants to upload his/her changes.
```
pheckel@pbox:~/clientB$ echo "First synced file" > firstfile.txt
pheckel@pbox:~/clientB$ sy up
A firstfile.txt
Sync up finished.
```

These changes can now be detected by Client A using the `sy ls-remote` command. This command displays the newly uploaded client databases. In short: If it displays something, we are not up-to-date and should download the newest changes. 
```
pheckel@pbox:~/clientB$ cd ../clientA
pheckel@pbox:~/clientA$ sy ls-remote
? db-pboxpheckel1292114506-0000000001
```

To download and apply the new changes, the `sy down` command can be used. It first downloads the metadata, the required file data and then applies the changes locally. As you can see, the file content of *firstfile.txt* is identical.
```
pheckel@pbox:~/clientA$ sy down
A firstfile.txt
Sync down finished.
pheckel@pbox:~/clientA$ cat firstfile.txt
First synced file
```

Now let's change the file on Client A and upload the changes again with `sy up`. To see what has changed locally, `sy status` can be used.
```
pheckel@pbox:~/clientA$ echo "Added a line" >> firstfile.txt
pheckel@pbox:~/clientA$ cat firstfile.txt
First synced file
Added a line
pheckel@pbox:~/clientA$ sy status
M firstfile.txt
pheckel@pbox:~/clientA$ sy up
M firstfile.txt
Sync up finished.
```

If we now change the file on Client B and then use `sync down`, Syncany will create a **conflict file** for the locally conflicting file. In this case, Client B lost, so his/her file will be renamed to the conflicting file.
```
pheckel@pbox:~/clientA$ cd ../clientB
pheckel@pbox:~/clientB$ sy status
No local changes.
pheckel@pbox:~/clientB$ sy ls-remote
? db-pboxpheckel255949496-0000000001
pheckel@pbox:~/clientB$ echo "Some conflicting change" >> firstfile.txt
pheckel@pbox:~/clientB$ sy down
M firstfile.txt
Sync down finished.
pheckel@pbox:~/clientB$ ls -l
total 8
-rw-rw-r-- 1 pheckel pheckel 42 Mar 31 11:26 firstfile (pheckel's conflicted copy, 31 Mar 14, 11-26 AM).txt
-rw-rw-r-- 1 pheckel pheckel 31 Mar 31 11:25 firstfile.txt
pheckel@pbox:~/clientB$ sy status
? firstfile (pheckel's conflicted copy, 31 Mar 14, 11-26 AM).txt
```

##### 4.2. Automatically synchronizing files
In order to sync the two clients automatically, Syncany supports the `sy watch` command. This command does three things:

1. It performs the `sy down` and `sy up` commands in a loop, repeating in a fixed interval (default is 2 minutes)
2. It subscribes to a simply pub/sub server at notify.syncany.org (no private data is shared, can be turned off, own instance can be used)
3. It watches the local folder for any changes

Using these three functions, clients are synced constantly without any delay -- without constantly having to poll for changes.

Let's start run this command for both clients (in two console windows):
```
[console 1] pheckel@pbox:~/clientB$ sy watch
  (no output)
  
[console 2] pheckel@pbox:~/clientA$ sy watch
  (no output)
```

If we follow our example from above, here's what will happen to the two clients:

- First, both clients will register a watcher to the local folders (clientA/ and clientB/), and subscribe to the repository's channel of the pub/sub server.
- Then, they will both run `sync down`. Client A will not detect any changes, neither will Client B, because there are no unknown remote changes to any of them.
- Then, both will run `sync up`. Client A has no local changes so nothing will happen. Client B has a new file, namely the conflict file from the last download. This file will be indexed and uploaded.
- After the upload, Client B will publish a message to the pub/sub server. This message will be received by Client A and a `sync down` will be triggered and *firstfile (pheckel's conflicted copy, 31 Mar 14, 11-26 AM).txt* will be created at Client A.
- After that, both clients are in sync.

Now let's assume that Client B deletes the file *firstfile (pheckel's conflicted copy, 31 Mar 14, 11-26 AM).txt*:

- The local watcher in Client B will register the change and immediately call `sy up`, and subsequently publish a message to the pub/sub server.
- Client A received the message, triggers a `sync down` and deletes the conflict file locally. 
- After that, both clients are in sync.
