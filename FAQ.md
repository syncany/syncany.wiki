We generally talk a lot about Syncany, and whenever we explain the idea, people tend to ask the same questions. Here are a few of them -- hopefully with satisfying answers.

**Directly jump to ...**
  1. [What is Syncany?](#q1)
  2. [Why make something new? Why not use Dropbox/rsync/etc.?](#q2)
  3. [Is there an App / Web interface / desktop GUI for it?](#q3)
  4. [When will it be available? When is the release date?](#q4)
  5. [How can I help?](#q5)
  6. [Does it support multiple users?](#q6)
  7. [Does it work on Windows/Linux/Mac?](#q7)
  8. [Why is it written in Java?](#q8)
  9. [Can you write a plugin for X?](#q9)
  10. [What shouldn't I use Syncany for?](#q10)
  11. [Can I use Syncany to sync two unencrypted folders? Can I mirror two folders?](#q11)

##### 1. What is Syncany? <a name="q1"></a>
Syncany is open source Dropbox-like file sync tool. It syncs files between computers either manually or automatically. Users can define certain folders of their computers and keep this folder in sync with friends. 

So what make Syncany **awesome**?
- Use-your-own storage (FTP, S3, WebDAV, NFS, Samba/Windows file share, ...)
- Files are encrypted before upload (don't trust anybody but yourself)
- Files are [deduplicated](http://en.wikipedia.org/wiki/Data_deduplication) locally (massive space savings on remote storage)

What Syncany is **not**:
- A service. You don't pay for it. You don't get storage from us. 
- Usable for critical files. It's alpha software. Don't do it!
- A large network of interconnected machines. You can't share folders with strangers. You must trust the persons you share files with.
- A fully fledged version control system. 

##### 2. Why make something new? Why not use Dropbox/rsync/etc.? How is it different from X? <a name="q2"></a>
If there were something like Syncany, I wouldn't be developing it. There are a few alternatives, but they all have a different focus, are not open source, have no versioning, cannot use arbitrary storage or don't encrypt locally. As far as I know, no tool has this exact feature set.

Let's pick the normal contenders: Dropbox, Wuala, SparkleShare, BitTorrent Sync, ownCloud, Ubuntu One, rsync, Unison

And here's how to filter them out: Dropbox, Wuala, and BitTorrent Sync are not open source, ownCloud, rsync and Ubuntu One don't support encryption and don't even get me started about versioning or the need for a central server ...

##### 3. Is there an App/Web-App/GUI for it? <a name="q3"></a>
While the focus is still on stability and the CLI, a web interface and GUI are in development. There
are currently no efforts towards mobile apps.

The web interface is being developed as a [plugin](https://github.com/syncany/syncany-plugin-simpleweb).

People often ask about the GUI. [Vincent](https://github.com/vwiencek) is developing a GUI, which already looks pretty neat. You [can check out the code yourself](https://github.com/vwiencek/syncany/tree/gui) or [look at some screenshots](http://imgur.com/a/47idl#5). However, our focus in on the core and the CLI for now -- and it will be for a bit. Please contact Vincent if you'd like to help him!

##### 4. When will it be available? When is the release date? <a name="q4"></a>
I don't promise anything, because this is a spare time project. However, we try to follow this [roadmap in the Wiki](https://github.com/syncany/syncany/wiki/Roadmap).

##### 5. How can I help? <a name="q5"></a>
If you're a developer, try out the code, review it and contact us on GitHub if you want to help. Check out the [issues](https://github.com/syncany/syncany/issues?state=open) to find out more.

If you like testing and breaking software, run a [release](https://github.com/syncany/syncany/releases),
[daily snapshot](https://github.com/syncany/syncany/wiki/Daily-snapshots) or compile from source.
Then try your best to break Syncany by using your weirdest characters, cross-platform setups or
20 parallel clients.

##### 6. Does it support multiple users? <a name="q6"></a>
You can connect to a single repo from many different machines, but there is no role concept or access control for users. All users have the same rights, meaning there is no administrator and once a user is connected he or she can easily delete all repo data if they want to.

##### 7. Does it work on Windows/Linux/Mac? <a name="q7"></a>
I am mainly developing Syncany on Linux, but we are also testing it on Windows. We've done short cross-platform tests and it seems to work okay. We'll test that even more in the future.

##### 8. Why is it written in Java? <a name="q8"></a>
That's easy: Because we speak Java!

##### 9. Can you write a plugin for X? <a name="q9"></a>
People often ask about plugins for other storage backend -- examples include Hazelcast, OpenStack Swift, Box.net, etc. 

We're currently concentrating on the core functionality -- so plugins are not very high on the list. However, plugins are very easy to develop; just 200 lines of code or so... :-)﻿ If you want, you can of course develop the plugin yourself. 

Plugins can be independently developed and deployed in other repos.

##### 10. What shouldn't I use Syncany for? <a name="q10"></a>
Here are some things Syncany isn't good at, and things you shouldn't use Syncany for:

- **Critical files**: At the moment, **do not use Syncany for critical files**. The software is still alpha software! 
- **Low CPU environments**: Syncany uses up quite a bit of CPU power when it is indexing files. So in general, any situation where the client has little computation power.

##### 11. Can I use Syncany to sync two unencrypted folders? Can I mirror two folders? <a name="q11"></a>
No this is not possible. Syncany stores data in a packed repository form. While this might seem as a disadvantage at first, it makes great things possible:

- Save space: Using the deduplication mechanisms in Syncany, you can save a lot of remote storage space (>90% space savings)
- File versioning: Syncany versions files, so if you overwrite or lose a file, you can restore it very easily
- Huge files: Syncany splits files into chunks, so it doesn't matter how large the original file is.

To sync two folders directly, you can use rsync or Unison.
