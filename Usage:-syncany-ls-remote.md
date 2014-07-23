This command detects changes in the local folder, indexes new files and
uploads changes to the remote repository. If there are local changes, the
command determines what has changed, packages these changes in new
multichunks, and uploads them to the remote storage alongside with a delta
metadata database. 

To determine the local changes, the 'status' command is used. All options
of the 'status' command can also be used in this command.

If there are no local changes, the 'up' command will not upload anything -
no multichunks and no metadata.

- [Example: Using the ls-remote command](#example1)
- [Help page (--help)](#help)

#### Example: Using the ls-remote command  <a name="example1"></a>
```
$ sy ls-remote
? db-2kjuahomsfgjmpft-0000000002
```

#### Help page <a name="help"></a>
```
$ sy ls-remote --help
NAME
  sy-ls-remote - list changes on remote repository
    
SYNOPSIS
  sy ls-remote
 
DESCRIPTION
  This command compares the list of locally known remote databases with the
  remotely available client databases and prints new/unknown files to the
  console.
   
  This command is used by the 'down' command to detect which remote databases
  to download and compare.
 
COPYRIGHT
  Syncany 0.1.7-alpha+SNAPSHOT.1407211951.git4a2d264, Distributed under GPLv2,
  Copyright (c) 2011-2014 Philipp C. Heckel   
```