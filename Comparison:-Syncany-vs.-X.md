# This is a work in progress. Feel free to contribute! // 30 Jul 2014 @binwiederhier


When we started Syncany, there weren't many competitors. Dropbox was there, Jungle Disk was there and Wuala was there. Nowadays, there are so many sync tools that it's hard to keep track of what differentiates them. This is an attempt to compare the sync tool *as objectively as possible*. Given that we wrote Syncany, our views are certainly a bit subjective, but we try to keep that at a minimum :-)

Comparison Matrix
-----------------
Software Name | File Mgr. Integr. | File Version. | Client Side Encr. | Provider Indep. | Clients | Backend | Lic.
:---|:---|:---|:---|:---|:---|:---|:---                                          
Dropbox | yes | partially<sup>1</sup> | - | - | D/M/W/C | provider-owned | P     
Seafile | ? | yes/partially? | yes<sup>2</sup> | yes | D/M/W/C | Seafile server | O
SparkleShare | yes | yes | - | yes | D/M/-/C | Git server | O                    
SpiderOak | - | partially | yes | - | ? | provider-owned | P                     
Syncany | - | yes | yes | yes |  D/-/W<sup>3</sup>/C | S3, (S)FTP, WebDAV, etc.<sup>4</sup> | O
Ubuntu One<sup>5</sup> | - | - | - | - | - | - | -                               
git-annex | - | yes | yes | yes | ?/M/W/C | Git server | O                       
camlistore | Fuse | yes | - | yes | W/C | S3,POSIX FS,G Storage,... | O
[Syncthing](https://syncthing.net/) | no? | yes<sup>6</sup> | yes | yes | M/W/C | P2P | O
[ownCloud](https://doc.owncloud.org/server/6.0/user_manual/files/index.html) | no? | yes | no | yes | D/M/W | ownCloud server | O
                                                                                 
**D** = Desktop client, **M** = Mobile client, **W** = Web client, **C** = Command line client
**O** = Open source license, **P** = Proprietary                                 
                                                                                 
<sup>1</sup> Basic filename-based versioning, i.e. new filename means new file history. If files are moved or renamed, the history is lost.<br />
<sup>2</sup> Security of Seafile is not great as *many* security issues prove.<br />
<sup>3</sup> Syncany web interface in development<br /> 
<sup>4</sup> Syncany storage backends are extensible<br />
<sup>5</sup> Ubuntu One has been discontinued<br />
<sup>6</sup> Syncthing recommends to use other tools for versioning<br />


Dropbox
-------
Dropbox is mother of them all. Dropbox is a file sync tool with a proprietary server component. It provides various clients on different platforms (mobile, web, desktop) as well as an API. Backend and clients are proprietary (exception: The Dropbox Nautilus extension is open source). Users can share links and folders among each other. User data is not encrypted before the upload.

**Syncany is superior because ...**:
- Syncany is open source
- Syncany encrypts data before upload (strong crypto focus!)
- Syncany doesn't need an intelligent server instance, dumb storage is sufficient
- Syncany doesn't rely on a single provider and storage backend (any storage backend possible)

**Dropbox is superior because ...**:
- Syncany does not allow sharing links with friends (as of now, in development)
- Syncany has no web/desktop/mobile clients yet

Seafile
-------

**Difference to Syncany**:
- Syncany doesn't rely on a single provider and storage backend (any storage backend possible)
- Syncany doesn't need an intelligent server instance, dumb storage is sufficient
- Syncany does not allow sharing links with friends (as of now, in development)
- Syncany has no web/desktop/mobile clients yet
- Seafile has a rather bad security record: [1](https://github.com/haiwen/seafile/issues/714), [2](https://github.com/haiwen/ccnet/issues/35), [3](https://github.com/haiwen/seafile/issues/587), [4](https://github.com/haiwen/seafile/issues/350), [5](https://github.com/haiwen/seafile/issues?q=security), etc.

SparkleShare
------------



Others
------
Of course the comparison is not complete. From the top of my head, the following other solutions come to mind. If you know things about them, please feel free to edit this page

* Tahoe-LAFS 
* rsync
* Unison

Other comparisons
-----------------

* Pat Regan's [Self-Hosted Cloud-Storage Comparison – 2014 Edition](http://blog.patshead.com/2014/09/self-hosted-cloud-storage-comparison-2014-edition.html)
