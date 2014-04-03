- [Build and test Syncany](#build-and-test-syncany)
- [Setup Eclipse IDE for development](#setup-eclipse-ide-for-development)
- [Continuous integration, code coverage and tests](#continuous-integration-code-coverage-and-tests)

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


Continuous integration, code coverage and tests
-----------------------------------------------
We're building snapshots of the latest master-branch commit as soon as they are committed (older snapshots
are removed). At the moment, the build process outputs a \*.tar.gz and a \*.zip archive, as well as
an executable for Windows (\*.exe installer) and a Debian/Ubuntu package (\*.deb).

**To download it, check out the [latest builds](http://syncany.org/dist/)!**  
The corresponding [JavaDoc](http://syncany.org/docs/javadoc/), the
[JUnit test reports](http://syncany.org/reports/tests/) and 
the [Cobertura coverage reports](http://syncany.org/reports/coverage/) are also available.

**Please note**: These builds are created from *unstable*, sometimes *erroneous* code. 
Things might change very often and newer versions might not support older repositories.
Please **do NOT** use these builds for important files.

