I generally talk a lot about Syncany, and whenever I explain the idea, people tend to ask the same questions. Here are a few of them -- hopefully with satisfying answers.

#### Why make something new? Why not use Dropbox/rsync/etc.? How is it different from X?
If there were something like Syncany, I wouldn't be developing it. There are a few alternatives, but they all have a different focus, are not open source, have no versioning, cannot use arbitrary storage or don't encrypt locally. As far as I know, no tool has this exact feature set.

Let's pick the normal contenders: Dropbox, Wuala, SparkleShare, BitTorrent Sync, ownCloud, Ubuntu One, rsync, Unison

And here's how to filter them out: Dropbox, Wuala, and BitTorrent Sync are not open source, ownCloud, rsync and Ubuntu One don't support encryption and don't even get me started about versioning or the need for a central server ...

#### Is there an App for it?
No. Of course there will be one in the future, but I have no plans to start development any time soon.

#### When will it be available? When is the release date?
I don't promise anything, but we want to have a developer preview ready by the end of the year.

#### How can I help?
If you're a developer, try out the code, review it and contact us on GitHub if you want to help. Check out the [issues](https://github.com/binwiederhier/syncany/issues?state=open)

#### Does it support multiple users?
You can connect to a single repo from many different machines, but there is no role concept or access control for users. All users have the same rights, meaning there is no administrator and once a user is connected he or she can easily delete all repo data if they want to.

#### Does it work on Windows/Linux/Mac?
I am mainly developing Syncany on Linux, but we are also testing it on Windows. We've done short cross-platform tests and it seems to work okay. We'll test that even more in the future.

#### Why is it written in Java?
That's easy: Because I speak Java!