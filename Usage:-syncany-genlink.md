This command creates a Syncany link (syncany://..) from an existing local
folder. The link can then be sent to someone else to connect to the
repository.

Syncany links contain the connection information of the storage backend,
so in case of an FTP backend, host/user/pass/etc. would be contained in
a link. If the link is shared, be aware that you are giving this information
to the other users.

- [Example 1: Normal usage of 'genlink'](#example1)
- [Example 2: Short output of 'genlink'](#example2)
- [Help page (--help)](#help)

#### Example 1: Normal usage of 'genlink' <a name="example1"></a>
```
$ sy genlink

To share the same repository with others, you can share this link:

   syncany://storage/1/IOl4XYsdjHRazvUJCB4GPOSA+/CDhpE8ooYNkpSCSU8Bh5knX78HiGFVfa1bofUD6a0RjDyNMyr3LXGRFE4T1Q==-U3kC...

This link is encrypted with the given password, so you can safely share it.
using unsecure communication (chat, e-mail, etc.)

WARNING: The link contains the details of your repo connection which typically
         consist of usernames/password of the connection (e.g. FTP user/pass).
```

#### Example 2: Short output of 'genlink' <a name="example2"></a>
```
$ sy genlink --short
syncany://storage/1/IOl4XYsdjHRazvUJCB4GPOSA+/CDhpE8ooYNkpSCSU8Bh5knX78HiGFVfa1bofUD6a0RjDyNMyr3LXGRFE4T1Q==-U3kCBQEMvF...
```

#### Help page <a name="help"></a>
```
# sy genlink --help
Syncany, 0.1.2-alpha, copyright (c) 2011-2014 Philipp C. Heckel
 
SYNOPSIS
  sy genlink [-s | --short]
 
DESCRIPTION
  This command creates a Syncany link (syncany://..) from an existing local
  folder. The link can then be sent to someone else to connect to the
  repository.
 
  Syncany links contain the connection information of the storage backend,
  so in case of an FTP backend, host/user/pass/etc. would be contained in
  a link. If the link is shared, be aware that you are giving this information
  to the other users.
   
OPTIONS
  -S, --short
    Only prints the link and leaves out any explanatory text. Useful if the
    link is used in a script.

```