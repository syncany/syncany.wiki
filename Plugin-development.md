## This page is work in progress

#### Developing plugins
Plugins managed by the Syncany team are hosted on the [Syncany organziation space](https://github.com/syncany). To create a new plugin, I'd suggest you copy an existing plugin and start from there. If you want to improve an existing plugin, simply check out the plugin like this:

```
git clone git@github.com:syncany/syncany-plugin-<plugin>.git
cd syncany-plugin-<plugin>
gradle eclipse
```

This sets Eclipse and lets you import the plugin as an Eclipse project. See the [building wiki page](Building) for more details.

#### Building plugin JARs
```
./gradlew pluginJar
```	

#### Updating the `core/` folder
The plugins include the main project tree in the `core/` folder. This folder is managed through [git subtree](https://github.com/git/git/blob/master/contrib/subtree/git-subtree.txt) (also: [a git subtree tutorial](http://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/)). Here are a few useful commands to manage this folder.

Initially (for new plugins only), you need to create an empty `core/` folder and add the subtree for the core:
```
xxxxxxx
```

Update subtree:
git subtree pull --prefix=core core feature/easyplugin

BUILD JAR:
