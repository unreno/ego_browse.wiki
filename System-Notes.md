# System Notes


##	General System Info

```BASH
sudo apt full-upgrade
sudo apt autoremove
sudo reboot
```


##	Box Info

```BASH
sudo apt install davfs2
sudo echo "https://dav.box.com/dav /home/ruby/box davfs user,rw,noauto 0 0" >> /etc/fstab
sudo gpasswd -a ruby davfs2
mkdir /home/ruby/box
mkdir /home/ruby/.davfs
chmod 600 /home/ruby/.davfs
echo "/home/ruby/box boxdchs@people.unr.edu <PASSWORD>" >> /home/ruby/.davfs2/secrets
chmod 400 /home/ruby/.davfs/secrets

#	Log out and back in?

mount /home/ruby/box
```

or possibly for more global use ...

```BASH
sudo apt install davfs2
sudo echo "https://dav.box.com/dav /mnt/box davfs user,rw,noauto 0 0" >> /etc/fstab
sudo mkdir /mnt/box
sudo echo "/mnt/box boxdchs@people.unr.edu <PASSWORD>" >> /etc/davfs2/secrets

#	Log out and back in?

sudo mount /mnt/box
```


##	EGO Web

Apache and MySQL autostart and this is available on reboot after login.


##	EGO Browse

This is set to autostart from init script `/etc/init.d/ego_browse_passenger`

```BASH
sudo service ego_browse_passenger start 
sudo service ego_browse_passenger stop
sudo service ego_browse_passenger status
```

##	Backups

Currently there is a cron job that runs mysqldump backing up locally.

The mysql credentials are in `/home/ruby/.my.cnf`.

I've written the following script that mounts, dumps and unmounts and is now called by cron `@daily /home/ruby/backup.bash`.

```BASH
#!/usr/bin/env bash

set -x

mount_point="/home/ruby/box"
dump_dir="$mount_point/DOTS Global/Data/dbdumps"

mount $mount_point

mkdir -p "$dump_dir"

mysqldump egoweb | gzip > "$dump_dir/$(date '+%Y%m%d%H%M%S').egoweb.sql.gz"

umount $mount_point
```

##	Restore

To restore the EGO Web app and database on some completely new machine...

*	The machine will need to have apache, mysql and php installed
*	Copy and unarchive the latest ego web app from "DOTS Global/Data/app_backups" to Apache's DocumentRoot
	*	Likely /var/www/html or /opt/local/apache2/htdocs
*	Load the latest copy database from "DOTS Global/Data/dbdumps"
	*	mysql -u root egoweb < LATEST_DUMP.sql
*	Done








