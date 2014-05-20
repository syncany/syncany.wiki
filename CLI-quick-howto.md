This is a **very short** howto. Check out the **[full example](CLI-full-example)** if you'd like more details or explanations.   
*Command line outputs are shortened to make it easier to read.*

**Directly jump to ...**

1. [Download and install the CLI](#1-download-and-install-the-cli)
2. [Create new repository and automatically sync a local folder](#2-create-new-repository-and-automatically-sync-a-local-folder)
3. [Connect to an existing repository and automatically sync a local folder](#3-connect-to-an-existing-repository-and-automatically-sync-a-local-folder)

#### 1. Download and install the CLI
```
$ wget -O syncany.deb https://syncany.org/r/latest.deb
$ sudo dpkg -i syncany.deb
$ sy --help
``` 

Or for Windows, Mac and other distros: 
- Windows Installer: https://syncany.org/r/latest.exe
- Debian/Ubuntu: https://syncany.org/r/latest.deb
- Archives: https://syncany.org/r/latest.zip or https://syncany.org/r/latest.tar.gz

#### 2. Create new repository and automatically sync a local folder
The `sy init` command creates a remote repository and initializes the local folder "Syncany". This folder will be synced to other machines or users.
```
$ mkdir Syncany
$ cd Syncany
$ sy plugin install ftp
$ sy init
Choose a storage plugin. Available plugins are: ftp, local, webdav
Plugin: ftp

Connection details for FTP connection:
- Hostname: example.com
- Username: ftpuser
- Password (not displayed): 
- Path: /repo-folder
- Port (optional, default is 21): 

Password (min. 10 chars): (user enters repo password)
Confirm: (user repeats repo password)

Repository created, and local folder initialized. To share the same repository
with others, you can share this link: syncany://storage/1/csbxyS6AA+bSK7OxbOxYQXyeouMeoU...
```

Once this is done, run `sy watch` to automatically sync changes in this folder to other devices or users:

```
$ sy watch
   (no output)
```

#### 3. Connect to an existing repository and automatically sync a local folder
If you want to connect to an existing repository, use the `sy connect` command. This command will initialize your local folder.
```
$ mkdir Syncany2
$ cd Syncany2
$ sy connect syncany://storage/1/csbxyS6AA+bSK7OxbOxYQXyeouMeoU...

Password: (user enters repo password)

Repository connected, and local folder initialized.
You can now use the 'syncany' command to sync your files.
```

Again, once this is done, run `sy watch` to automatically sync changes in this folder to other devices or users:

```
$ sy watch
   (no output)
```
