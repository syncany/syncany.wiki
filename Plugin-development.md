Plugins managed by the Syncany team are hosted on the [Syncany organziation space](https://github.com/syncany). To create a new plugin, I'd suggest you copy an existing plugin and start from there. If you want to improve an existing plugin, simply check out the plugin like this:

```
git clone git@github.com:syncany/syncany-plugin-<plugin>.git
cd syncany-plugin-<plugin>
gradle eclipse
```

This sets Eclipse and lets you import the plugin as an Eclipse project. See the [building wiki page](Building) for more details. Note that gradle is not included in the plugin repositories. To obtain it, you can either copy or symlink it from core/, or ensure you have a system-wide install of gradle.

#### Creating a new plugin
As of now, you need to create the following classes/files to create a new plugin. Note that this might change in future versions, but we try to keep it as stable as possible. **&lt;plugin-id&gt;** is a lower case identifier of your plugin, e.g. *sftp*, *s3*, *ftp*. **&lt;camel-plugin-id&gt;** is the same plugin identifier, but written as camel case with a starting upper case letter, e.g. *Sftp*, *S3* or *Ftp*.

Java Code:
- Package `org.syncany.connection.plugins.<plugin-id>` 
- Class `org.syncany.connection.plugins.<plugin-id>.<camel-plugin-id>Plugin` extending `org.syncany.connection.plugins.Plugin`
- Class `org.syncany.connection.plugins.<plugin-id>.<camel-plugin-id>Connection` extending `org.syncany.connection.plugins.Connection`
- Class `org.syncany.connection.plugins.<plugin-id>.<camel-plugin-id>TransferManager` extending `org.syncany.connection.plugins.TransferManager`

Resources:
- Properties file at `org/syncany/connection/plugins/<plugin-id>/plugin.properties` containing `pluginId`, `pluginName`, `pluginVersion`, `pluginDate`, `pluginAppMinVersion` and `pluginRelease`
- JAR Manifest (MANIFEST.MF) containing the same information: `Plugin-Id`, `Plugin-Name`, `Plugin-Version`, `Plugin-Date`, `Plugin-App-Min-Version` and `Plugin-Release`.

#### Building plugin JARs
```
./gradlew pluginJar
```	

#### Updating the `core/` folder
The plugins include the main project tree in the `core/` folder. This folder is managed through [git subtree](https://github.com/git/git/blob/master/contrib/subtree/git-subtree.txt) (also: [a git subtree tutorial](http://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/)). Here are a few useful commands to manage this folder.

Initially (for new plugins only), you need to create an empty `core/` folder and add the subtree for the core:
```
git remote add coreorigin -f git@github.com:syncany/syncany.git    (note the -f)
git subtree add --prefix=core coreorigin/develop --squash               (note the --squash)
```

Once this is done, the `core/` folder contains the entire main project. It won't update/pull anything automatically. This has to be done manually (whenever needed) using the following command:
```
git fetch coreorigin
git subtree pull --prefix=core coreorigin develop --squash
```

#### Committing changes in `core/` back to the core repository
If the plugin needs to change things in the `core/` (aka the main project), just commit normally to the plugin, e.g. change code inside core/...; To commit/push back to the main project, do that:

```
git commit ...
git subtree push --prefix=core coreorigin develop
```

Further `git subtree` resources: http://lostechies.com/johnteague/2014/04/04/using-git-subtrees-to-split-a-repository/

#### Integrating the plugin in the Syncany plugin API
To automatically build a plugin, upload it to the Syncany server and register it in the plugin API (`sy plugin list`). A few steps are necessary:

##### a. Autobuild with Travis
Copy .travis.yml from another plugin

##### b. Adjust the credentials for the FTP server upload
To automatically upload your plugin to the Syncany server, please contact [binwiederhier](https://github.com/binwiederhier) to give you FTP credentials. If you have them, do that:

1. Update the environment variables (`- secure: ...` in .travis.yml):
```
travis encrypt "SYNCANY_FTP_HOST=..."
travis encrypt "SYNCANY_FTP_USER=..."
travis encrypt "SYNCANY_FTP_PASS=..."
```

2. Create `src/main/resources/org/syncany/connection/plugins/<plugin>/plugin.properties`
3. Update `build.gradle` settings, esp. dependencies to include in JAR (`pluginjar`)

#### Testing plugin changes
If you alter a plugin many times and want to test your changes, you can run the following command to install your plugin:

```
gradle clean pluginJar; sy plugin remove sftp; sy plugin install build/libs/*.jar
```