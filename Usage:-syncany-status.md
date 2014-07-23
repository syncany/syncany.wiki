This command compares the local file tree on the disk with the local
database and detects local changes. These changes are printed to the
console.

Local changes are detected using the last modified date and the file size
of a file. If they match the local database, the command assumes that the
content has not changed (no checksum comparison). If -f is enabled, the
checksum is additionally compared.

This command is used by the 'up' command to detect local changes. 

- [Example 1: Basic usage (display new/changed file content)](#example1)
- [Example 2: Force checksum calculation per in 'status'](#example2)
- [Help page (--help)](#help)

#### Example 1: Basic usage (display new/changed file content) <a name="example1"></a>
```
$ echo "new file content" > newfile.txt
$ echo "changed content" > testfile.txt 
$ sy status
? newfile.txt
M testfile.txt
```

#### Example 2: Force checksum calculation per in 'status' <a name="example2"></a>
Forcing checksum calculation means that we don't want to rely on last modified date and size. If size and last modified date are equal, changes in local files will not be detected unless `--force-checksum` is set.

Create a file `one-thousand.txt` containing `1000`, and setting the last modified date to a specific date:
```
$ echo 1000 > one-thousand.txt 
$ touch --date="Sun, 27 Apr 2014 11:11:11 +0200" one-thousand.txt
$ sy up
A one-thousand.txt
Sync up finished.
```

Now we change the `one-thousand.txt` file, but change the timestamp back to the same date as before:
```
$ echo 9999 > one-thousand.txt 
$ touch --date="Sun, 27 Apr 2014 11:11:11 +0200" one-thousand.txt
```

As you can see below, the regular `sy status` command does not detect the changes. The command with the `--force-checksum` detects the changes:

```
$ sy status
No local changes.
$ sy status --force-checksum
M one-thousand.txt
```

#### Help page <a name="help"></a>
```
$ sy status --help
NAME
  sy-status - list new and changed files in local Syncany folder
   
SYNOPSIS
  sy status [-f | --force-checksum]
 
DESCRIPTION
  This command compares the local file tree on the disk with the local
  database and detects local changes. These changes are printed to the
  console.
 
  Local changes are detected using the last modified date and the file size
  of a file. If they match the local database, the command assumes that the
  content has not changed (no checksum comparison). If -f is enabled, the
  checksum is additionally compared.
 
  This command is used by the 'up' command to detect local changes. 
 
OPTIONS
  -f, --force-checksum
    Enforces this command to compare files by checksum, not by file size
    and last modified date only. This option is particularly useful if
    files are modified in-place very often (last modified date and size
    do not change). For large local folders, this option can tremendously
    decrease the performance of this command and increase I/O significantly. 

COPYRIGHT
  Syncany 0.1.7-alpha+SNAPSHOT.1407211951.git4a2d264, Distributed under GPLv2,
  Copyright (c) 2011-2014 Philipp C. Heckel
```