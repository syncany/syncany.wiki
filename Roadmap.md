For a long time, we have been developing Syncany without a clear roadmap or project plan. We finally arrived at a point where a release does not seem far away anymore. Here is our plan for Syncany. 

#### Releases
We're planning the following releases in the near future:

| Version | Target Date | Target Audience              | Scope 
|---------|:------------|:-----------------------------|:---------------
| **0.1** | Q1/2014     | Developers and Alpha Testers | Working CLI, no commitment on file formats or repo structure
| **0.2** | Q2/2014     | Beta testers                 | Working CLI, code simplification, reconciliation algorithm updates
| **0.3** | tbd.        | Beta testers                 | Stable CLI, start GUI

#### Feature Matrix
The following features and work packages resemble the planning for the above mentioned releases. **x** indicates that the feature will be developed for this release, **(x)** indicates that it might be available, but we won't focus on it (experimental).

| Module    | Feature | 0.1 | 0.2 | 0.3f
|-----------|:--------|-----|-----|-------
| core      | Deduplication-based versioning (fixed offset based) | x | x | x
| core      | Client side encryption (multiple cipher algorithms) | x | x | x
| core      | Sync: indexing/uploading local changes (up), detecting/reconciling remote changes (down) | x | x | x
| plugins-* | Storage plugins <tt>local</tt>, <tt>ftp</tt> and <tt>s3</tt> | x | x | x
| cli       | Command line client (CLI) with commands `up`, `down`, `status`, `ls-remote` | x | x | x
| core      | File sytem watching | (x) | x | x
| core      | Push notification via pub/sub server | (x) | x | x
| core      | Database and repository cleanup (no endless versioning and ever-growing storage space) | (x) | x | x
| core      | SQL-based local database backend (instead of in-memory database with RAM limit) | | x | x
| gui       | Graphical user interface (GUI) | | (x) | (x)
| service   | REST API for GUIs | | (x) | (x)
| service   | File manager integration (Nautilus, Finder, Windows Explorer) | | | (x)
| plugins-* | Other storage/connection plugins (WebDAV, Samba/NetBIOS, SFTP, etc.) | | | (x)

### Version 0.1
The first release will target only developers and alpha testers. We’re focussing on a stable core with a minimal command line interface (CLI). Automated folder watching, file manager integration and a GUI are out of scope for this release and will follow in subsequent releases.

**High-Level Scope**
- Focus on developers and alpha testers
- Working Syncany core library, including:
  - Deduplication-based versioning (fixed offset based)
  - Client side encryption (multiple cipher algorithms)
  - Storage plugins <tt>local</tt>, <tt>ftp</tt> and <tt>s3</tt>
  - Sync: indexing/uploading local changes (up), detecting/reconciling remote changes (down)
- Command line client (CLI) with commands `up`, `down`, `status`, `ls-remote`

**Out of Scope**
- File sytem watching (implemented, but not in focus)
- Push notification via pub/sub server (implemented, but not in focus)
- Graphical user interface (GUI)
- Other storage/connection plugins (WebDAV, Samba/NetBIOS, SFTP, etc.)
- Database and repository cleanup (endless versioning, ever-growing remote storage space)
- SQL-based local database backend (instead of in-memory database with RAM limit)

**Important Constraints**
This release is a developer release, i.e. we **do not commit** on any file formats or repository structures. Future releases might change formats and might be **incompatible**. We will not provide backward compatibility for this release.


### Version 0.2
The second release will mainly focus on stability and code simplification. This includes a SQL-based database backend and support for database and storage cleanup ( a and the ability to run longlong-term 

**High-Level Scope**
- Focus on beta testers
- Stability and bug fixing
- Database and data model revamp 
  - Database and repository cleanup (endless versioning, ever-growing remote storage space)
  - SQL-based local database backend (instead of in-memory database with RAM limit)
- Optimization of reconciliation strategy in down operation

**Out of Scope**
- File sytem watching (implemented, but not in focus)
- Push notification via pub/sub server (implemented, but not in focus)
- Graphical user interface (GUI)
- Other storage/connection plugins (WebDAV, Samba/NetBIOS, SFTP, etc.)
- Database and repository cleanup (endless versioning, ever-growing remote storage space)
- SQL-based local database backend (instead of in-memory database with RAM limit)

### Version 0.3
Tbd.