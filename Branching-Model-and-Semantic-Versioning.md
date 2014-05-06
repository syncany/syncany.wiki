#### Branching and release model
We follow the [nvie.com branching and release model](http://nvie.com/posts/a-successful-git-branching-model/).  
If you'd like to develop with us, please read and understand what that means exactly. 

If you're too lazy, here are the **most important parts**:

- The main development happens on the `develop` branch
- The `master` branch is only used for releases, it is always production-ready
- Releases on the `master` are tagged with `vX.Y.Z` (see versioning below)
- Feature branches are prefixed with `feature/` (e.g. `feature/ignoreoperation`) and will be merged into `develop` eventually

Also, there's a bit of **tool support** for this model: 

- **[git-flow](https://github.com/nvie/gitflow)** implements this model. 
- On Debian/Ubuntu, it can be installed with `sudo apt-get install git-flow`

### Semantic versioning
Syncany uses semantic versioning as described by [semver.org](http://semver.org).  
Basically, that means that our version numbers follow a certain semantic -- namely X.Y.Z, X being the major version, Y being the minor version and Z being the patch version.

There is obviously more to it. If you're interested, feel free to read the above mentioned website.


