This command detects changes in the local folder, indexes new files and
uploads changes to the remote repository. If there are local changes, the
command determines what has changed, packages these changes in new
multichunks, and uploads them to the remote storage alongside with a delta
metadata database. 

To determine the local changes, the 'status' command is used. All options
of the 'status' command can also be used in this command.

If there are no local changes, the 'up' command will not upload anything -
no multichunks and no metadata.

- [Example 1: Basic usage (index and upload locally changed files)](#example1)
- [Example 2: Force checksum calculation per file](#example2)
- [Help page (--help)](#help)

#### Example 1: Basic usage (index and upload locally changed files) <a name="example1"></a>
```
$ sy up
A testfile.txt
A testfile2.txt
Sync up finished.
```

#### Example 2: Force checksum calculation per file <a name="example2"></a>
Forcing checksum calculation means that we don't want to rely on last modified date and size.
```
$ sy up --force-checksum
A testfile.txt
A testfile2.txt
Sync up finished.
```

##ä# Help page <a name="help"></a>
```
$ sy up --help
Syncany, 0.1.2-alpha, rev. c6c816b, copyright (c) 2011-2014 Philipp C. Heckel
 
SYNOPSIS
  sy up [-c | --no-cleanup]
        [options of 'status' command]
 
DESCRIPTION
  This command detects changes in the local folder, indexes new files and
  uploads changes to the remote repository. If there are local changes, the
  command determines what has changed, packages these changes in new
  multichunks, and uploads them to the remote storage alongside with a delta
  metadata database. 
 
  To determine the local changes, the 'status' command is used. All options
  of the 'status' command can also be used in this command.
 
  If there are no local changes, the 'up' command will not upload anything -
  no multichunks and no metadata.
 
OPTIONS
  -c, --no-cleanup
    Do not merge own databases in repo

  In addition to these options, all arguments of the 'status' command can
  be used.
```