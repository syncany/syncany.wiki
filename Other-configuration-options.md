Syncany stores the repository-specific configuration options in `.syncany` of the synchronized folder and other general user-specific configurations in  `%AppData%\Syncany\` or `~/.config/syncany/`.

#### Prevent standby/hibernate
To make sure that your workstation doesn't go into standby/hibernate while Syncany is uploading/downloading changes, the `userconfig.xml` needs to contain the following setting:

```xml
   <preventStandby>true</preventStandby>
```

#### Add proxy configuration
The proxy config (and other system properties) can be added by creating/editing the `%AppData%\Syncany\userconfig.xml` or `~/.config/syncany/userconfig.xml` file:

```xml
<userConfig xmlns="http://syncany.org/userconfig/1">
   <systemProperties>
      <property name="http.proxyHost">your.proxy.host.tld</property>
      <property name="http.proxyPort">8080</property>
      <property name="https.proxyHost">your.proxy.host.tld</property>
      <property name="https.proxyPort">8080</property>
   </systemProperties>
</userConfig>
```
