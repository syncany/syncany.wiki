From:
https://wiki.debian.org/SettingUpSignedAptRepositoryWithReprepro


as "root"
---------
```bash
useradd -d /home/debarchive -m -s/bin/bash debarchive
mkdir -p /silv/www/syncany.org/archive.syncany.org/html/apt/debian
chown -R debarchive:debarchive /silv/www/syncany.org/archive.syncany.org

vi /etc/apache2/sites-available/syncany.org
```

	<VirtualHost *:80>
		DocumentRoot "/silv/www/syncany.org/archive.syncany.org/html"
		ServerName archive.syncany.org

		<Directory "/silv/www/syncany.org/archive.syncany.org/html">
			# We want the user to be able to browse the directory manually
			Options Indexes FollowSymLinks Multiviews
			Order allow,deny
			Allow from all
		</Directory>

		# This syntax supports several repositories, e.g. one for Debian, one for Ubuntu.
		# Replace * with debian, if you intend to support one distribution only.
		<Directory "/silv/www/syncany.org/archive.syncany.org/html/apt/*/db/">
			Order deny,allow
			Deny from all
		</Directory>

		<Directory "/silv/www/syncany.org/archive.syncany.org/html/apt/*/conf/">
			Order deny,allow
			Deny from all
		</Directory>

		<Directory "/silv/www/syncany.org/archive.syncany.org/html/apt/*/incoming/">
			Order allow,deny
			Deny from all
		</Directory>	
	</VirtualHost>

```bash
/etc/init.d/apache2 reload
```

as "debarchive"
---------------
```bash
su debarchive
```

	# Export private key (e.g. with Seahorse) and save to key.asc

```
gpg --import key.asc
rm key.asc
gpg --list-keys
```

	/home/debarchive/.gnupg/pubring.gpg
	-----------------------------------
	pub   4096R/651D12BD 2014-05-24
	uid                  Syncany Team <hello@syncany.org>
	sub   4096R/C587DF8B 2014-05-24

```bash
gpg --edit-key 651D12BD
```

	gpg> passwd 
	Key is protected.

	You need a passphrase to unlock the secret key for
	user: "Syncany Team <hello@syncany.org>"
	4096-bit RSA key, ID 651D12BD, created 2014-05-24

	Enter the new passphrase for this secret key.

	You don't want a passphrase - this is probably a *bad* idea!

	Do you really want to do this? (y/N) y

	gpg> quit
	Save changes? (y/N) y

```bash
mkdir /silv/www/syncany.org/archive.syncany.org/html/apt/snapshot/conf
vi /silv/www/syncany.org/archive.syncany.org/html/apt/snapshot/conf/distributions
```

	Origin: syncany
	Label: Syncany
	Codename: snapshot
	Architectures: i386 amd64
	Components: main
	Description: Official Syncany Snapshot APT Repository
	SignWith: 651D12BD
             
```      
vi /silv/www/syncany.org/archive.syncany.org/html/apt/snapshot/conf/options
```

	verbose
	basedir /silv/www/syncany.org/archive.syncany.org/html/apt/snapshot
                  
README (for users)
------------------                  
```                  
# Add the repository to your APT sources
echo deb http://archive.syncany.org/apt/snapshot/ snapshot main > /etc/apt/sources.list.d/syncany.list

# Then import the repository key
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys A3002F0613D342687D70AEEE3F6B7F13651D12BD

# Install Syncany
apt-get update
apt-get install -y syncany
```

