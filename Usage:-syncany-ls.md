This command lists and filters the file tree based on the local database.
The file tree selection can be performed using the following selection
criteria:
 
1. Using the <path-expression>, one can select a file pattern (such as
`*.txt`) or sub tree (such as `subfolder/`, only with -r). 

2. Using -r, the command does not only list the folder relative to the
<path-expression>, but to all sub trees of it. 

3. The -t option limits the result set to a certain file type ('f' for files,
'd' for directories, and 's' for symlinks). Types can be combined, e.g. 
`sy ls -tfs` selects files and symlinks.

4. The -D option selects the date/time at which to select the file tree,
e.g. `sy ls -D20m` to select the file tree 20 minutes ago or 
`sy ls -D2014-05-02` to select the file tree at May 2.

- [Example 1: Listing the current file tree (as per database)](#example1)
- [Example 2: Listing a specific subtree (as per database)](#example2)
- [Example 3: Listing all directories, recursively](#example3)
- [Example 4: Listing all versions of all PDF files in a certain folder](#example4)
- [Example 5: Listing all PDF files at a certain time](#example5)
- [Help page (--help)](#help)

#### Example 1: Create new repository (interactive mode) <a name="example1"></a>
```
$ sy ls
14-07-23 22:54:07    rw-r--r--      2174138     FILE 941494aa52 3910ca5c8a 1 140628161200_IMG_3575.jpg
14-07-23 09:08:08    rwxr-xr-x         4096   FOLDER            6ba412f98b 1 Code
14-07-23 22:45:58    rwxr-xr-x         4096   FOLDER            9027a43b2b 1 Pictures
14-07-23 22:54:07    rwxr-xr-x         4096   FOLDER            08319c3f16 1 Untitled Folder
14-07-23 21:10:05    rwxr-xr-x         4096   FOLDER            6215d124dd 1 repeatedly_compiling_test
14-07-23 22:12:11    rw-r--r--          353     FILE 3a0a1ccbba faebf2beb1 1 userconfig.xml
```

#### Example 2: Listing a specific subtree (as per database) <a name="example2"></a>
```
$ sy ls Code/
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            4b25720447 1 Code/fanout
```

#### Example 3: Listing all directories, recursively <a name="example3"></a>
```
$ sy ls --recursive --types=d
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            6ba412f98b 1 Code
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            4b25720447 1 Code/fanout
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            7adc2e20c5 1 Code/fanout/fanout
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            98f8df9aec 1 Code/fanout/fanout/debian
14-07-23 09:08:08    rwxr-xr-x      4096   FOLDER            09fe5113f1 1 Code/fanout/fanout/debian/source
14-07-23 22:45:58    rwxr-xr-x      4096   FOLDER            9027a43b2b 1 Pictures
14-07-23 22:54:07    rwxr-xr-x      4096   FOLDER            08319c3f16 1 Untitled Folder
14-07-23 21:10:05    rwxr-xr-x      4096   FOLDER            6215d124dd 1 repeatedly_compiling_test
14-07-23 21:10:05    rwxr-xr-x      4096   FOLDER            fc5a5966bb 1 repeatedly_compiling_test/scriptie
```

#### Example 4: Listing all versions of all PDF files in a certain folder <a name="example4"></a>
```
$ sy ls --versions --group repeatedly_compiling_test/scriptie/^.pdf
File 33b1042a91, repeatedly_compiling_test/scriptie/Scriptie.pdf
   14-07-23 10:28:25    rw-r--r--      273966     FILE a1d3b30444 33b1042a91 1 repeatedly_compiling_test/scriptie/Scriptie.pdf
   14-07-23 18:48:19    rw-r--r--      273966     FILE a1d3b30444 33b1042a91 2 Code/repeatedly_compiling_test/scriptie/Scriptie.pdf
 * 14-07-23 21:10:05    rw-r--r--      273966     FILE a1d3b30444 33b1042a91 3 repeatedly_compiling_test/scriptie/Scriptie.pdf

File 593a67cd5e, repeatedly_compiling_test/scriptie/VoorlopigeScriptie.pdf
   14-07-23 10:28:25    rw-r--r--      247367     FILE 4b66adf265 593a67cd5e 1 repeatedly_compiling_test/scriptie/VoorlopigeScriptie.pdf
   14-07-23 18:48:19    rw-r--r--      247367     FILE 4b66adf265 593a67cd5e 2 Code/repeatedly_compiling_test/scriptie/VoorlopigeScriptie.pdf
 * 14-07-23 21:10:05    rw-r--r--      247367     FILE 4b66adf265 593a67cd5e 3 repeatedly_compiling_test/scriptie/VoorlopigeScriptie.pdf

```

#### Example 5: Listing all PDF files at a certain time <a name="example5"></a>
```
$ sy ls --date='14-07-23 18:48:20' --recursive ^.pdf
14-07-23 18:48:19    rw-r--r--      273966     FILE a1d3b30444 33b1042a91 2 Code/repeatedly_compiling_test/scriptie/Scriptie.pdf
14-07-23 18:48:19    rw-r--r--      247367     FILE 4b66adf265 593a67cd5e 2 Code/repeatedly_compiling_test/scriptie/VoorlopigeScriptie.pdf
```

#### Help page <a name="help"></a>
``` 
$ sy ls -h
NAME
  sy-ls - lists and filters the current and past file tree
  
SYNOPSIS
  sy ls [-V | --versions] [-t | --types=<types>] [-D | --date=<date>]
        [-r | --recursive] [-f | --full-checksums] [-g | --group]
        [<path-expression>]
 
DESCRIPTION
  This command lists and filters the file tree based on the local database.
  The file tree selection can be performed using the following selection
  criteria:
 
  (1) Using the <path-expression>, one can select a file pattern (such as
  `*.txt`) or sub tree (such as `subfolder/`, only with -r). (2) Using -r,
  the command does not only list the folder relative to the
  <path-expression>, but to all sub trees of it. (3)  The -t option limits
  the result set to a certain file type ('f' for files, 'd' for directories,
  and 's' for symlinks). Types can be combined, e.g. `sy ls -tfs` selects
  files and symlinks. (4) The -D option selects the date/time at which to
  select the file tree, e.g. `sy ls -D20m` to select the file tree 20 minutes
  ago or `sy ls -D2014-05-02` to select the file tree at May 2.
 
  Using the --versions flag, the command also displays the entire version
  history for the selected files. Using --group, the result can be grouped by
  the file history identifier. 
 
OPTIONS
  -V, --versions
    Select and display the entire history of the matching files instead of only
    the last version. Useful with --group.
 
  -t, --types=<t|d|s>           
    Limits the result set to a certain file type ('f' for files, 'd' for
    directories, and 's' for symlinks). Types can be combined, e.g.
    `sy ls -tfs` selects files and symlinks. Default setting is 'tds'.
    
  -D, --date=<relative-date|absolute-date>
    Selects the file tree at a certain date. The date can be given as a
    relative date to the current time, or an absolute date in form of a
    timestamp.
   
    Absolute date format: <yy-MM-dd HH:mm:ss>

    Relative date format: <value><unit>, for which <value> may be any
    floating point number and <unit> may be any of the following: s(econds),
    m(inutes), h(ours), d(ays), w(eeks), mo(nths), y(ears). Units may be
    shortened if they are unique. Examples: 5h30m or 1y1mo2d
   
  -r, --recursive
    Not only selects the folder relative to the <path-expression>, but to all
    sub trees of it.
   
  -g, --group
    Only works with --versions. Displays the file versions grouped by file
    history.
 
  -f, --full-checksums
    Displays full/long checksums instead of shortened checksums.   
   
  <path-expression>
    Selects a file pattern or sub tree of the database using substring and
    wildcard mechanisms. The expression is applied to the relative slash-
    separated path. The only possible wildcard is * (equivalent: ^).
   
    If <path-expression> does not contain a wildcard, it is interpreted as
    prefix and extended to `<path-expression>*`. If a wildcard is present, no
    wildcard is appended.
   
    Note: The Linux shell expands the * wildcard if a matching file is
    present. Either use single quotes (e.g. '*.txt') or use ^ instead.
   
EXAMPLES  
  sy ls -r subfolder/
    Selects all file entries of the current file tree in the folder
    'subfolder/', including for instance 'subfolder/some/other/file.txt'.
   
  sy ls --recursive --types=fs --date=1h30m '*.txt'
    Selects all files and symlinks in the entire file tree that end with .txt
    and existed one and 30 minutes hour ago.
   
  sy ls --versions --group --recursive
    Selects and displays all file versions and their file histories.
    This selects the entire database. Use with caution.
   
COPYRIGHT
  Syncany 0.1.7-alpha+SNAPSHOT.1407211951.git4a2d264, Distributed under GPLv2,
  Copyright (c) 2011-2014 Philipp C. Heckel
```