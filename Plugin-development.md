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
git remote add coreorigin -f git@github.com:binwiederhier/syncany.git    (note the -f)
git subtree add --prefix=core coreorigin/develop --squash               (note the --squash)
```

Once this is done, the `core/` folder contains the entire main project. It won't update/pull anything automatically. This has to be done manually (whenever needed) using the following command:
```
git fetch coreorigin
git subtree pull --prefix=core coreorigin develop --squash
```

#### One-time actions for new plugins

1. Create a .travis.yml file: copy from other plugin and update environment variables:
```
travis encrypt "SYNCANY_FTP_HOST=..."
travis encrypt "SYNCANY_FTP_USER=..."
travis encrypt "SYNCANY_FTP_PASS=..."
```

2. Create `src/main/resources/org/syncany/connection/plugins/<plugin>/plugin.properties`
3. Update `build.gradle` settings, esp. dependencies to include in JAR (`pluginjar`)