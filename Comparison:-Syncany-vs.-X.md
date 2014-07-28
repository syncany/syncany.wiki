When we started Syncany, there weren't many competitors. Dropbox was there, Jungle Disk was there and Wuala was there. Nowadays, there are so many sync tools that it's hard to keep track of what differentiates them. This is an attempt to compare the sync tool *as objectively as possible*. Given that we wrote Syncany, our views are certainly a bit subjective, but we try to keep that at a minimum :-)

Comparison Matrix
-----------------

Software Name | File Manager Integration | Versioning | Client-Side Encryption | Provider Independence | Use any type of storage | Clients | Backend | Lic.
:---|:---|:---|:---|:---|:---|:---|:---|:---
Dropbox | yes | partially<sup>1</sup> | - | - | - | D/M/W/C | provider-owned | P
Jungle Disk | - | partially<sup>2</sup> | yes | - | - | D/M/W/C | provider-owned | P
Seafile | ? | ? | yes<sup>3</sup> | yes | - | ? | Seafile server | O
SparkleShare | yes | yes | - | yes | - | D/M/-/C | Git server | O
SpiderOak | - | partially<sup>3</sup> | yes | - | - | ? | provider-owned | P
Syncany | - | yes | yes | yes | yes |  -/-/W<sup>4</sup>/C | S3, (S)FTP, WebDAV, etc.<sup>5</sup> | O
Ubuntu One<sup>6</sup> | - | - | - | - | - | - | - | -
Wuala | - | yes | yes | - | - |  D/?/?/? | P2P/Wuala-owned | P
git-annex | - | yes | yes | yes | - | ?/?/?/C | Git server | O

**D** = Desktop client, **M** = Mobile client, **W** = Web client, **C** = Command line client   
**O** = Open source license, **P** = Proprietary

<sup>1</sup> Basic filename-based versioning, i.e. new filename means new file history. If files are moved or renamed, the history is lost   
<sup>2</sup> ...   
<sup>3</sup> Security of Seafile is not great as *many* security issues prove (see below).
<sup>4</sup> Syncany web interface in development    
<sup>5</sup> Syncany storage backends are extensible
<sup>6</sup> Ubuntu One has been discontinued

Dropbox
-------
Dropbox is mother of them all. Dropbox is a file sync tool with a proprietary server component. It provides various clients on different platforms 

Seafile
-------
Security is not great: [1](https://github.com/haiwen/seafile/issues/714), [2](https://github.com/haiwen/ccnet/issues/35), [3](https://github.com/haiwen/seafile/issues/587), [4](https://github.com/haiwen/seafile/issues/350), [5](https://github.com/haiwen/seafile/issues?q=security), etc.


Others
------
Of course the comparison is not complete. From the top of my head, the following other solutions come to mind. If you know things about them, please feel free to edit this page

* Tahoe-LAFS 
* rsync
* Unison

