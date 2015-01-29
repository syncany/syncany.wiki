this page show what automated systems are in place to support development

<a href="https://raw.githubusercontent.com/syncany/syncany/07dad8327ca79f222ec66f165643188e947cd209/syncany-assets/documentation/Diagram%20Continuous%20Integration.png"><img src="https://raw.githubusercontent.com/syncany/syncany/07dad8327ca79f222ec66f165643188e947cd209/syncany-assets/documentation/Diagram%20Continuous%20Integration.png" /></a>

Travis-CI
---------
Whenever something is pushed on the `master` (= release) or the `develop` (= snapshot) branch, [Travis](http://travis.ci.org) checks out the new code and starts building it. See details on the [Travis page for Syncany](https://travis-ci.org/syncany/syncany). Detailed steps by Travis:

- Build Syncany
- Run unit tests 
- Create unit test report 
- Create code coverage report
- Create JavaDoc for current code
- Build distributables (tar.gz/zip/deb/exe)
- Upload reports Syncany FTP server

Travis also does this (or parts of it) for each registered plugin. Details on the instructions for Travis can be found in the [.travis.yml](https://github.com/syncany/syncany/blob/develop/.travis.yml) file.

Post-processing on Syncany Server
---------------------------------
After the Travis files arrive on the Syncany server via FTP in a landing directory, a little script verifies that the correct files were uploaded and moves them to the [syncany.org/dist](https://www.syncany.org/dist/) directory and registeres them in a database. 

The database registry is particularly important for plugins, because the plugin API (for `sy plugin list` and `sy plugin install`) uses this registry. See [api.syncany.org/v1/plugins/list](https://api.syncany.org/v1/plugins/list?appVersion=0.4.2-alpha&snapshots=true).

Docker
------
For all `develop` (= snapshots) and `master` (= release) branch commit, Docker creates a Linux image with Syncany pre-installed, so you can easily test it. Check out the Syncany profile [in the Docker index](https://index.docker.io/u/syncany/)

