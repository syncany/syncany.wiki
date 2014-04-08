I generally talk a lot about Syncany, and whenever I explain the idea, people tend to ask the same questions. Here are a few of them -- hopefully with satisfying answers.

**Directly jump to ...**
  1. [Why make something new? Why not use Dropbox/rsync/etc.?](#q1)
  2. [Is there an App/Web-App/GUI for it?](#q2)
  3. [When will it be available? When is the release date?](#q3)
  4. [How can I help?](#q4)
  5. [Does it support multiple users?](#q5)
  6. [Does it work on Windows/Linux/Mac?](#q6)
  7. [Why is it written in Java?](#q7)
  8. [Can you write a plugin for X?](#q8)

##### 1. Why make something new? Why not use Dropbox/rsync/etc.? How is it different from X? <a name="q1"></a>
If there were something like Syncany, I wouldn't be developing it. There are a few alternatives, but they all have a different focus, are not open source, have no versioning, cannot use arbitrary storage or don't encrypt locally. As far as I know, no tool has this exact feature set.

Let's pick the normal contenders: Dropbox, Wuala, SparkleShare, BitTorrent Sync, ownCloud, Ubuntu One, rsync, Unison

And here's how to filter them out: Dropbox, Wuala, and BitTorrent Sync are not open source, ownCloud, rsync and Ubuntu One don't support encryption and don't even get me started about versioning or the need for a central server ...

##### 2. Is there an App/Web-App/GUI for it? <a name="q2"></a>
No. Of course there will be one in the future, but I have no plans to start development any time soon. Right now, we're focusing on the command line interface (CLI). The rest will follow later.

People often ask about the GUI. [Vincent](https://github.com/vwiencek) is developing a GUI, which already looks pretty neat. You [can check out the code yourself](https://github.com/vwiencek/syncany/tree/gui) or [look at some screenshots](http://imgur.com/a/47idl#5). However, our focus in on the core and the CLI for now -- and it will be for a bit. Please contact Vincent if you'd like to help him!

##### 3. When will it be available? When is the release date? <a name="q3"></a>
I don't promise anything, because this is a spare time project. However, we try to follow this [roadmap in the Wiki](https://github.com/binwiederhier/syncany/wiki/Roadmap).

##### 4. How can I help? <a name="q4"></a>
If you're a developer, try out the code, review it and contact us on GitHub if you want to help. Check out the [issues](https://github.com/binwiederhier/syncany/issues?state=open) to find out more.

##### 5. Does it support multiple users? <a name="q5"></a>
You can connect to a single repo from many different machines, but there is no role concept or access control for users. All users have the same rights, meaning there is no administrator and once a user is connected he or she can easily delete all repo data if they want to.

##### 6. Does it work on Windows/Linux/Mac? <a name="q6"></a>
I am mainly developing Syncany on Linux, but we are also testing it on Windows. We've done short cross-platform tests and it seems to work okay. We'll test that even more in the future.

##### 7. Why is it written in Java? <a name="q7"></a>
That's easy: Because I speak Java!

##### 8. Can you write a plugin for X? <a name="q8"></a>
People often ask about plugins for other storage backend -- examples include Hazelcast, OpenStack Swift, Box.net, etc. 

We're currently concentrating on the core functionality -- so plugins are not very high on the list. However, plugins are very easy to develop; just 200 lines of code or so... :-)﻿ If you want, you can of course develop the plugin yourself. 

As soon as the plugins can be easily packaged and installed ([see related issue](https://github.com/binwiederhier/syncany/issues/26)), they can be independently developed and deployed in other repos.

##### 9. Why should I use Syncany? <a name="q9"></a>
TODO

##### 10. What shouldn't I use Syncany for? <a name="q10"></a>
Here are some things Syncany isn't good at, and things you shouldn't use Syncany for:

- **Critical files**: At the moment, **do not use Syncany for critical files**. The software is still alpha software! 
- **Low CPU environments**: Syncany uses up quite a bit of CPU power when it is indexing files. So in general, any situation where the client has little computation power.