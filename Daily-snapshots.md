We're using the [Travis CI service](https://travis-ci.org/binwiederhier/syncany) to build snapshots of the latest [develop-branch](wiki/Coding-style) commit as soon as they are committed (older snapshots
are removed). At the moment, the build process outputs a \*.tar.gz and a \*.zip archive, as well as
an executable for Windows (\*.exe installer) and a Debian/Ubuntu package (\*.deb).

**To download it, check out the [latest builds](http://syncany.org/dist/snapshots/)!**  
The corresponding [JavaDoc](http://syncany.org/docs/javadoc/), the
[JUnit test reports](http://syncany.org/reports/tests/) and 
the [Cobertura coverage reports](http://syncany.org/reports/coverage/) are also available.

**Please note**: These builds are created from *unstable*, sometimes *erroneous* code. 
Things might change very often and newer versions might not support older repositories.
Please **do NOT** use these builds for important files.