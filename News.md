This is the news archive of the [Syncany website](https://www.syncany.org/). 

## 2016

<b>13 Jun 2016</b>: The core team of Syncany is on hiatus for an indefinite amount of time. 
Feel free to do with the code what the license allows and encourages, but please don't expect any maintenance. 
The team thanks everyone who has contributed to Syncany in one way or another. We might pick up development again,
or we might not. Feel free to contact us via e-mail or IRC.

## 2015

<b>20 Jun 2015</b>: We had a couple of releases since December. In version
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.1-alpha">v0.4.1-alpha</a> &amp; 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.2-alpha">v0.4.2-alpha</a> 
we added a new 'Preferences' dialog to add/remote plugin and a copy-link feature in the GUI. 
With version 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.3-alpha">v0.4.3-alpha</a>,
we released our first Mac OSX version, added a history browser to the GUI and made plugins updatable.
For version 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.4-alpha">v0.4.4-alpha</a>,
we rewrote the Syncany API on the website, added 3rd party plugins and update checks for the 
application and plugins. 
In version 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.5-alpha">v0.4.5-alpha</a>,
we added automatic OAuth token handling, added optional transfer manager features, added 
a default .syignore file, and much more.

In all releases, we also fixes countless bugs! Check out <a href="https://github.com/syncany/syncany/releases">the releases page</a>
for more details.

## 2014

<b>28 Dec 2014</b>: We've reached another milestone. The Syncany core feels more stable by the minute. We released 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.2.0-alpha">v0.2.0-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.3.0-alpha">v0.3.0-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.4.0-alpha">v0.4.0-alpha</a>, 
with v0.4.0-alpha being the best release we have ever had. The GUI (tray icon and 'New folder' wizard) works quite well. 
You can see it in action on our <a href="https://www.youtube.com/channel/UCzegH3dpTK5HHQx6jJ5yhdQ">YouTube channel</a>. 
Screenshots are to come on this site. We also made a couple of new plugins for 
	<a href="https://github.com/syncany/syncany-plugin-flickr">Flickr</a> (encode data in images, <a href="https://www.youtube.com/watch?v=zdUucWr3wKA">video here</a>),
	<a href="https://github.com/syncany/syncany-plugin-dropbox">Dropbox</a>,
	<a href="https://github.com/syncany/syncany-plugin-swift">OpenStack Swift</a> and
	<a href="https://github.com/syncany/syncany-plugin-raid0">RAID0</a>.
Beta is just around the corner!

<b>20 Oct 2014</b>: In releases 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.6-alpha">v0.1.6-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.7-alpha">v0.1.7-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.8-alpha">v0.1.8-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.9-alpha">v0.1.9-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.10-alpha">v0.1.10-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.11-alpha">v0.1.11-alpha</a> and
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.12-alpha">v0.1.12-alpha</a>,
we have added a <a href="https://github.com/syncany/syncany-plugin-samba">Samba plugin</a>,
a working REST/WS-based daemon, 
a <a href="https://github.com/syncany/syncany-plugin-gui">first version of the GUI</a> (<a href="https://www.youtube.com/watch?v=eHoA5_8gRBc">cross-platform demo on YouTube</a>),
and written an awesome <a href="https://syncany.org/r/userguide">user guide</a>. 
We've also created an <a href="http://archive.syncany.org/">APT archive</a> for Debian/Ubuntu users, 
and made a <a href="https://get.syncany.org/windows/">Windows installer</a> includes the GUI plugin.
And of course, we've fixed countless bugs, slowly approaching stability. Unfortunately, we're still not there
yet -- we still have <a href="https://github.com/syncany/syncany/labels/prio:high">some nasty bugs</a> ...

<b>25 Jun 2014</b>: Here are some updates: stability, an already implemented basic daemon, a preview of the REST/WebSocket-API-enabled daemon and a web interface. This is <a href="https://lists.launchpad.net/syncany-team/msg00724.html">from an e-mail</a> to the mailing list:

> Hello everyone, long time no see! Before I go on my 3-week vacation, I wanted to let you all know about the state of the project. Since it's been a while, there are some updates.

> **1. Stability:** Number one goal is still stability and we have done quite a bit of work to get there. We've made uploads/downloads a little more fault tolerant (connection retries, especially important with "wobbly" connections) and fixed a lot of integrity issues on the database layer. Once in a while there are some issues with the "cleanup" (throwing away too much metadata and such), but it's getting better.

> **2. Basic daemon:** In 0.1.4ff we have added a user daemon that can handle many Syncany folders and run in the background. It can be started with `syd start` and is available in the default installation. Configuration via ~/.config/syncany/daemon.xml.

> **3. Daemon with WebSocket and REST API:** In the feature/daemon branch, we started developing an extended daemon with a WebSocket and REST API that can be used by user frontends to retrieve the status of the application or asynchronously receive events. Via HTTP/REST, it can also deliver any file in any version (e.g. "get file 123 in version 2"). Currently implemented requests: "get file tree at specific date", "run CLI command", "get database versions", "get file", "get file history", "list watched folders", "restore file".

> **4. Web interface plugins:** By default, the daemon only offers the REST and WebSocket API, but no web interface. However, web interfaces can be plugged in using the plugin API. we started implementing a JavaScript-based web interface in the "simpleweb" plugin. A first demo can be seen here: https://www.youtube.com/watch?v=2NPVffywZVs -- this demo is a bit older; as of today you can browse the tree at different times and restore now works. Also, you can click on files to view them in different versions.

> That's the status as of today. We would love some help with the web interface stuff (as it's something that can be worked on individually) or all the other things. Also: If you look closely on GitHub, the "we" is currently just an "I", so please consider helping out if you like what we're doing.

> Well then, I'm off to Canada-eh!

<b>12 Jun 2014</b>: As promised, we released bi-weekly: The releases 
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.3-alpha">v0.1.3-alpha</a>,
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.4-alpha">v0.1.4-alpha</a> and
	<a href="https://github.com/syncany/syncany/releases/tag/v0.1.5-alpha">v0.1.5-alpha</a>
bring a nice daemon implementation (run in background), more security for the 
	<a href="https://github.com/syncany/syncany-plugin-sftp">SFTP plugin</a> (host checking)
	and the <a href="https://github.com/syncany/syncany-plugin-webdav">WebDAV plugin</a> (HTTPS), 
<a href="https://github.com/syncany/syncany/issues/15">and</a> 
<a href="https://github.com/syncany/syncany/issues/104">a</a> 
<a href="https://github.com/syncany/syncany/issues/128">whole</a> 
<a href="https://github.com/syncany/syncany/issues/135">lot</a> 
<a href="https://github.com/syncany/syncany/issues/123">of</a> 
<a href="https://github.com/syncany/syncany/issues/129">bugfixes</a> -- 
<a href="https://github.com/syncany/syncany/issues/132">really</a> 
<a href="https://github.com/syncany/syncany/issues/58">a</a> 
<a href="https://github.com/syncany/syncany/issues/119">lot</a>! Also, we started working on a proof-of-concept
<a href="https://www.youtube.com/watch?v=2NPVffywZVs">web interface</a> (YouTube preview).	

<b>27 Apr 2014</b>: We decided to release bi-weekly and make development a little bit more agile. So here's the new version:	<b><a href="https://github.com/syncany/syncany/releases/tag/v0.1.2-alpha">Syncany v0.1.2-alpha</a></b> brings lots of bug fixes, behind-the-firewall support through proxy, and most importantly very dynamic storage plugin installation/removal. Supported plugins in this release are: <a href="https://github.com/syncany/syncany-plugin-ftp">FTP</a>, <a href="https://github.com/syncany/syncany-plugin-sftp">SFTP</a> (no host checking), <a href="https://github.com/syncany/syncany-plugin-webdav">WebDAV</a> (HTTP only), <a href="https://github.com/syncany/syncany-plugin-s3">Amazon S3</a>. Also check out the <a href="https://github.com/syncany/syncany/wiki/CLI-quick-howto">install instructions</a>.

<b>14 Apr 2014</b>: <a href="https://plus.google.com/u/0/116322433395948356002/posts">Mathieu Velten</a>  is talking about Syncany <b>at EclipseCon</b> in France. The title of the talk is <a href="https://www.eclipsecon.org/france2014/session/syncany-secure-open-source-file-sync-tool-concepts-architecture-and-work-progress">Syncany, a secure open-source file sync tool: concepts, architecture and work in progress</a> . If you're interested, go spread the word about the talk to get it selected. <a href="https://twitter.com/eclipsecon/status/455738635401187328">Retweet it</a> or <a href="https://plus.google.com/117151669220976773787/posts/efyJasBHeuv">share a post on Google+</a>! And of course, if you live nearby, you are very welcome to drop by.

<b>30 Mar 2014</b>: We finally <b>released a first alpha version of Syncany!</b> Checkout the <a href="https://github.com/syncany/syncany/releases">releases page on GitHub</a> to download it, and the <a href="https://github.com/syncany/syncany/wiki/CLI-quick-howto">install instructions</a> for more details.

## 2013

<b>28 Oct 2013</b>: I uploaded a couple of small screencasts on YouTube demonstrating the current code base, for those of you who don't like to read: (a) <a href="https://www.youtube.com/watch?v=xE8nGL8U4Gg">developer demo, FTP plugin, with detailed explanations</a>, (b) <a href="https://www.youtube.com/watch?v=tvsZcuhVH8c">2-minute conflict handling demo, local plugin</a>, and (c) <a href="https://www.youtube.com/watch?v=skKzqID_Zrc">Amazon S3 demo</a>

<b>19 Oct 2013</b>: Believe it or not, we are stiiilll working on Syncany. We recently <a href="https://github.com/syncany/syncany">moved to Github</a> for the main development. If you're interested, I wrote a detailed <a href="http://blog.philippheckel.com/2013/10/18/syncany-explained-idea-progress-development-future/">blog post about where we are and where we're going</a>.

<b>7 Mar 2013</b>: We're still hanging in there. Even though the direction is now a different one. We're first trying to integrate Syncany with <a href="http://sparkleshare.org/">SparkleShare</a> as a backend. Check out a detailed status <a href="https://lists.launchpad.net/syncany-team/msg00531.html">in my recent mailing list post</a>.

## 2012

<b>10 Apr 2012</b>: After many people have asked: No, the project is not dead. However, my full-time job does not leave me much time for the project. At the moment, we're stripping down the code base to a minimium and are writing tests for the components. We're also reviewing much of the code -- and have to change a lot on core parts of it (sync algorithm, in-memory database, update files). We have reduced the code base from > 20.000 LOC to 8.000 LOC, introduced Ivy as build tool, changed the update-file semantics to make indefinite runtime of the application possible, daemonized the core, stripped out the GUI, stripped out the profiling capability, Singleton-ized everything, changed the config-mechanisms, incorporated some of the chunking mechanisms of my <a href="http://www.philippheckel.com/files/syncany-heckel-thesis.pdf" title="Minimizing remote storage usage and synchronization time using deduplication and multichunking: Syncany as an example">Master's thesis</a>, etc.

The reason why we cannot share the progress in a public repository is that the project is now partly being developed by students, and is part of their grade. So we cannot share every step of the way. But I understand that we should at least publish something. I'll meet again with the students soon and we'll discuss finally publishing some code...

## 2011

<b>20 Nov 2011</b>: Development update: we decided to reduce complexity in the current code base to make a stable Syncany core. As a first step in that direction, we 
will remove a couple of things for the first release: (1) the graphical user interface (command line daemon for now), (2) multi root folder functionality (only one folder for now),
(3) remove JPA (speed optimization). Target date for this is end of January 2012. 

<b>11 Oct 2011</b>: I started working, so my spare time is very limited right now. Luckily I found a way to keep the project going: five 
<a href="http://www.uni-mannheim.de/english">Uni Mannheim</a> post-grad students will make a stable version of Syncany as part of their curriculum.
The students' task is to stabilize the current code base and refactor necessary parts to create a fully working version of Syncany. Time horizon for the project
is one year, but I expect a working version in a few months. I will of course still be hugely involved in everything!

<b>18 Jul 2011</b>: About a month ago I <a href="http://twitter.com/#!/syncany/status/79202658644262912">announced</a> a preview release for end of July.
It now looks like we won't be able to make this release in time. Maybe August/September is more realistic. Stay tuned!

<b>3 Jun 2011</b>: We're making good progress: the team is growing, the Windows version almost on the same level as the Linux version,
and many people offered to translate Syncany in their language. We now have an <a href="http://webchat.freenode.net/?channels=syncany">IRC channel #syncany on Freenode</a> for
as well as a <a href="http://wiki.syncany.org">Wiki page</a> to gather important information for developers. Thanks for everyone's support!		

<b>27 May 2011</b>: I created a Syncany developer team and a developer <a href="https://launchpad.net/~syncany-team">mailing list</a>
on Launchpad. Please sign up if you'd like to help out or are interested in details. I'll post some specifications there soon.		

<b>25 May 2011</b>: I was interviewed on the <a href="http://podcast.ubuntu-uk.org/2011/05/25/s04e07-powerslave/">Ubuntu UK Podcast</a> on 
Tuesday about Syncany. And Andrew from Web Upd8 wrote a very nice <a href="http://www.webupd8.org/2011/05/syncany-great-dropbox-alternative-which.html">blog post</a>
about the software. I also created a Twitter account. Follow <a href="http://twitter.com/#!/syncany">@syncany</a> to stay up-to-date.

<b>23 May 2011</b>: First code is available on <a href="https://launchpad.net/syncany/trunk">Launchpad</a>. Detailed instructions
on how to build and install can be found in the <a href="http://bazaar.launchpad.net/~syncany-team/syncany/trunk/view/head:/syncany/DEVELOPMENT">DEVELOPMENT</a> file. 
Please be aware that this is a veeerrry early version. It's unstable and slow!

<b>27 Apr 2011</b>: Launched the website and the <a href="https://launchpad.net/syncany">Launchpad</a> project. 
I will publish the first working code and a demo video in a couple of weeks.