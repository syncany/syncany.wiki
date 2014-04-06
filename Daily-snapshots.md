We're using the [Travis CI service](https://travis-ci.org/binwiederhier/syncany) to build snapshots of the latest [develop-branch](Branching-Model-and-Semantic-Versioning) commit as soon as they are committed (older snapshots
are removed). At the moment, the build process outputs

- a \*.tar.gz
- a \*.zip archive
- a \*.exe installer for Windows
- a \*.deb Debian/Ubuntu package

**To download it, check out the [latest builds](http://syncany.org/dist/snapshots/)!**  
The corresponding [JavaDoc](http://syncany.org/docs/javadoc/), the
[JUnit test reports](http://syncany.org/reports/tests/) and 
the [Cobertura coverage reports](http://syncany.org/reports/coverage/) are also available.

**Please note**: These builds are created from *unstable*, sometimes *erroneous* code. 
Things might change very often and newer versions might not support older repositories.
Please **do NOT** use these builds for important files.