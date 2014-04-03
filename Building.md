**Directly jump to ...**

- [Build and test Syncany](#build-and-test-syncany)
- [Documentation, diagrams and screencasts](#documentation-diagrams-and-screencasts)
- [Setup Eclipse IDE for development](#setup-eclipse-ide-for-development)

Build and test Syncany
----------------------

**0. Requirements**: Syncany is based on Java 7 and we use Gradle for dependency management
and as build tool. Gradle does all the dependency magic. All you need to build Syncany
is a **JDK 7**. If you like to create a Debian package (optional), you also need
[FPM](https://github.com/jordansissel/fpm) installed.

On a Debian-based system that would be:

        $ sudo apt-get install openjdk-7-jdk
   
And optional for building Debian packages (*debian* task):

        $ sudo apt-get install ruby ruby-dev build-essential rubygems
        $ sudo gem install fpm

**1. Checkout code and build**

        git clone http://github.com/binwiederhier/syncany
        cd syncany        
        ./gradlew installApp         (on Linux / Mac OS)
        gradlew installApp           (on Windows)

This compiles and installs the Syncany command line client to 
`syncany-cli/build/install/syncany/bin/syncany`. You can run it from there.

**2. Install command line client (to run `syncany` from anywhere)**

To be able to run `syncany` (or short: `sy`) from anywhere, you can install a 
symbolic link on your system. On Linux, the link is placed in `/usr/local/bin`,
on Windows, a batch file is placed in `C:\Windows`. To do this, run the
following commands:

*On Linux / Mac OS:*

        sudo ./gradlew fakeinstall   (on Linux / Mac OS)
        
*On Windows:*
  - Click *Start*, type `cmd`, and then press CTRL+SHIFT+ENTER. If a warning appears, click *Yes*.
  - In the command box, `cd` to your checkout directory and run `gradlew fakeinstall`
        
Please note: There is no easy way to permanently install Syncany on your system, 
yet. We're working on an installer for Windows, and packages for Linux.
        
**3. Run it!**

        syncany --help        
 

Documentation, diagrams and screencasts
---------------------------------------

There is quite a bit of reading material on Syncany already. Check out the following links:

**Posts and papers**
- [Blog post: Syncany explained: idea, progress, development and future (part 1)](http://blog.philippheckel.com/2013/10/18/syncany-explained-idea-progress-development-future/) (Oct 2013)
- [Blog post: Deep into the code of Syncany – CLI, application flow and data model (part 2)](http://blog.philippheckel.com/2014/02/14/deep-into-the-code-of-syncany-cli-application-flow-and-data-model/) (Feb 2014)
- [Master's thesis: Minimizing remote storage usage and synchronization time using deduplication and multichunking: Syncany as an example](http://blog.philippheckel.com/2013/05/20/minimizing-remote-storage-usage-and-synchronization-time-using-deduplication-and-multichunking-syncany-as-an-example/) (2011)

**Screencasts**
- [Screencast: Developer How-to - Checkout code, compile and run two clients on Linux, using FTP plugin](http://www.youtube.com/watch?v=xE8nGL8U4Gg) (14 minutes)
- [Screencast: Conflict handling on Linux, using local plugin](http://www.youtube.com/watch?v=tvsZcuhVH8c) (2 minutes)
- [Screencast: Setup Amazon S3 for two users, and sync two clients with Syncany](http://www.youtube.com/watch?v=skKzqID_Zrc) (9 minutes)

**Diagrams**
- [Diagram: Syncany application flow example](https://raw.github.com/binwiederhier/syncany/15efd1df039253a3884dea36ca21f58628b32c04/docs/Diagram%20Application%20Flow%202.png)
- [Diagram: Chunking framework class diagram](https://raw.github.com/binwiederhier/syncany/15efd1df039253a3884dea36ca21f58628b32c04/docs/Diagram%20Chunking%20Framework.png)
- [Diagram: Storage plugins class diagram](https://raw.github.com/binwiederhier/syncany/15efd1df039253a3884dea36ca21f58628b32c04/docs/Diagram%20Connection%20Plugins.png)
- [Diagram: Database class diagram](https://raw.github.com/binwiederhier/syncany/15efd1df039253a3884dea36ca21f58628b32c04/docs/Diagram%20Database.png)
- [Diagram: Cryptography concept](https://raw.github.com/binwiederhier/syncany/a51fafbe736c304dd809a89af7e1144b20316642/syncany-assets/documentation/Diagram%20Crypto%20Concept.png)

**Generated JavaDoc and JUnit Reports**    
The up-to-date JavaDoc of the master branch is always compiled to [syncany.org/docs/javadoc](http://syncany.org/docs/javadoc). It includes the JavaDoc of all Gradle
modules in the repo. All results of the JUnit tests and Cobertura coverage reports are compiled to [syncany.org/reports](http://syncany.org/reports/). The corresponding distributables for this code are located at [syncany.org/dist](http://syncany.org/dist/).


Setup Eclipse IDE for development
---------------------------------

1. Checkout Syncany on the command line: 

        cd /home/user/workplace
        git clone http://github.com/binwiederhier/syncany
        cd syncany
        
2. Generate Eclipse project files and download dependencies:

        ./gradlew eclipse      (on Linux / Mac OS)
        gradlew eclipse        (on Windows)   

3. Open Eclipse and create a new workplace, e.g. at "/home/user/workplace"
   
4. In Eclipse: File -> Import -> Existing Projects Into Workplace
   -> Select Root Directory --> Browse
   
   - Select "/home/user/workplace/syncany"
   - [x] Tick the *Search nested projects* checkbox (only available in *Eclipse Kepler*)
   
5. Click "Finish"
