This is a quick example of the basic Syncany CLI usage -- including installation on Ubuntu/Debian. The example 

#### 1. Download and install the CLI
```
pheckel@pbox:~$ wget http://syncany.org/dist/syncany_0.1.0-alpha_all.deb
--2014-03-31 11:35:48--  http://syncany.org/dist/syncany_0.1.0-alpha_all.deb
Resolving syncany.org (syncany.org)... 87.230.14.116
Connecting to syncany.org (syncany.org)|87.230.14.116|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 9219342 (8.8M) [application/x-debian-package]
Saving to: `syncany_0.1.0-alpha_all.deb'

100%[=============================================================>] 9,219,342   5.67M/s   in 1.5s

2014-03-31 11:35:50 (5.67 MB/s) - `syncany_0.1.0-alpha_all.deb' saved [9219342/9219342]

pheckel@pbox:~$ sudo dpkg -i syncany_0.1.0-alpha_all.deb
[sudo] password for pheckel:
(Reading database ... 231402 files and directories currently installed.)
Preparing to replace syncany 0.1.0-alpha (using syncany_0.1.0-alpha_all.deb) ...
Unpacking replacement syncany ...
Setting up syncany (0.1.0-alpha) ...
``` 

#### 2. Run CLI (help page)
To see what Syncany has to offer, run the command `sy` (or `syncany`). It will show you the currently implemented commands. Here's an excerpt -- check out the **[see the full output here](wiki/CLI-help-page)**.

```
Syncany, 0.1.0-alpha, copyright (c) 2011-2014 Philipp C. Heckel
Usage: sy [-l|--localdir=<path>] [--log=<path>]
          [--loglevel=OFF|SEVERE|..] [--print]
          [-d|--debug] [-h|--help] <command> [<args>]

Global options:
  (...)

Commands:
  init [<args>]
    Initialize the current folder as a Syncany folder (interactive).
    Currently loaded plugins: ftp, local, webdav

  connect [<args>] [<syncany link>]
    Connect the current folder to an existing Syncany repository. To
    initialize the connection a Syncany link (syncany://..) can be used.

  up [<args>]
    Detect local changes and upload to repo (commit)

  down
    Detect remote changes and apply locally (update)

  status [<args>]
    Detect local changes and print to STDOUT.

  ls-remote
    Detect remote changes and print to STDOUT.

  watch [<args>]
    Performs the sync-command in a loop. In future releases, this command
    will watch the file system.
```

