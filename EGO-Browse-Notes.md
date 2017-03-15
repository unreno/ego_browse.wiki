
### QUICK IMPORTANT NOTE


NEVER, EVER RUN `rake db:drop`.
This app hijacks the EGO Web database.
Running `rake db:migrate VERSION=0` will remove all of its migrations without touching the EGO Web tables.
Running `rake db:drop` WILL DROP THE ENTIRE DATABASE!




#### Notes



Occasional database backups ...

This is an entire database backup straight from MySql.
It includes the EGO Web data as well as the EGO Browse rails app data.
Several fields from the EGO Web app are encrypted.

```BASH
mysqldump -u ruby -p egoweb > ~/dbdumps/20170222a.egoweb.sql
chmod 444 dbdumps/*
```

The database could be restored using one of the files by creating an empty database called "egoweb" and then 

```BASH
mysql  -u ruby -p egoweb < ~/dbdumps/20170222a.egoweb.sql
```






How to start, stop or check the status of ego_browse rails app ...
It has been set to autostart.
sudo vi /etc/init.d/ego_browse_passenger 
systemctl daemon-reload

```BASH

sudo service ego_browse_passenger start 

sudo service ego_browse_passenger stop

sudo service ego_browse_passenger status

```




#
#	Destroy and recreate the rails app users.
#

```Ruby
RailsUser.destroy_all

RailsUser.create(:login => 'admin',
	:password => 'PASSWORD', :password_confirmation => 'PASSWORD')

RailsUser.create(:login => 'dataentry',
	:password => 'PASSWORD', :password_confirmation => 'PASSWORD')

RailsUser.create(:login => 'readonly',
	:password => 'PASSWORD', :password_confirmation => 'PASSWORD')
```




The EGO Web app and EGO Browse rails app will need the same encryption key.

EGO Web's is found in `protected/config/main.php`.

```BASH
grep encryptionKey /var/www/html/protected/config/main.php
```

This same value needs to be used in EGO Browse in `/var/www/ego_browse/config/mcrypt.yml`




####	Make the dbdumps files inaccessible by users other than ruby or root.



```BASH
chmod 600 ~/dbdumps/

setfacl -d -m o::--- ~/dbdumps/
setfacl -d -m g::--- ~/dbdumps/

getfacl ~/dbdumps/
```




####	Worst Case Scenario


The rails user passwords are only needed for accessing rails resources through the rails app.
Outside of the app, they serve no purpose. The users can be recreated with new passwords and without repercussion.
The exported rails data are not encrypted.
The EGO Web XML or CSV files do not contain encrypted data.

However, the mysql dump files will contain encrypted data fields from the EGO Web app.
In order to access them, the encrypting ego web's encryption key will be required.

So having, the mysqldump file, the encryption key and knowledge of how to use it should provide full access to the dataset.

However, since the system administrator will likely be abducted by aliens and one wants access to the ongoing dataset, the project owner should maintain a current copy of the following items, so that an educated linux administrator should be able to provide.
*	The server's name / ip address
*	root user or sudo user's username and password
*	path / location of ???
*	mysql root, and other, password
	*	although these will be in the ego web app, rails app and ~/.my.cnf
*	any required ssh keys
*	the ego web encryption key
	*	in the ego web app and rails app configurations
*	the current ego web version with any noted manual patches (although getting old versions is unlikely)
	*	not sure exactly why, but couldn't hurt












