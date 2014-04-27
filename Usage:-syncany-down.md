This command detects changes made by other clients and applies them
locally. If there are remote changes, the command downloads the relevant
metadata, evaluates which multichunks are required and then downloads them.
It then determines what files need to be created, moved, changed or deleted,
and performs these actions, if possible.

In some cases, file conflicts may occur if the local file differs from the
expected file. If that happens, this command can either automatically rename
conflicting files and append a filename suffix, or it can ask the user what
to do.

- [Example 1: Download and apply remote changes (no conflicts)](#example1)
- [Example 2: Download and apply remote changes (with conflicts) ](#example2)
- [Help page (--help)](#help)

#### Example 1: Download and apply remote changes (no conflicts) <a name="example1"></a>
```
$ sy down
A testfile.txt
A testfile2.txt
Sync down finished.
$ ls
testfile.txt
testfile2.txt
```

#### Example 2: Download and apply remote changes (with conflicts) <a name="example2"></a>
```
$ echo "conflicting content" > testfile.txt
testfile.txt
$ sy down
A testfile.txt
A testfile2.txt
Sync down finished.
$ ls
testfile2.txt
testfile (pheckel's conflicted copy, 27 Apr 14, 6-46 PM).txt
testfile.txt
```

#### Help page <a name="help"></a>
```
$ sy down --help
Syncany, 0.1.2-alpha, copyright (c) 2011-2014 Philipp C. Heckel
 
SYNOPSIS
  sy down [-C | --conflict-strategy=<rename|ask>]
 
DESCRIPTION
  This command detects changes made by other clients and applies them
  locally. If there are remote changes, the command downloads the relevant
  metadata, evaluates which multichunks are required and then downloads them.
  It then determines what files need to be created, moved, changed or deleted,
  and performs these actions, if possible.
  
  In some cases, file conflicts may occur if the local file differs from the
  expected file. If that happens, this command can either automatically rename
  conflicting files and append a filename suffix, or it can ask the user what
  to do.
 
  To determine the remote changes, the 'ls-remote' command is used.
 
OPTIONS
  -C, --conflict-strategy=<rename|ask>
    Chooses the conflict resolve strategy if a local file does not match the
    expected local file (as per the local database). The conflict strategy
    describes the behavior of this command.
   
    * The 'rename' strategy automatically renames conflicting files to a
      conflicting file name (e.g. "Italy (Philipp's conflicted copy).txt").
   
    * The 'ask' strategy lets the user decide whether to keep the local file,
      apply the remote file, or create a conflicting file (as above).
     
    The default strategy is 'rename'.
    The 'ask' strategy is currently NOT implemented!           

```