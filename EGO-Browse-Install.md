
## EGO Browse Install

The following describes how this app was initially installed in production.





This is a simple rails app. Seriously, nothing special.
Production installation and running required the following pre-steps ...

Adding `export RAILS_ENV=production` to your ~/.bashrc or ~/.bash_profile is prefered but
the development and production servers are set to the same so should work either way.

```BASH
ssh -L 3000:localhost:3000 rdots
sudo apt install ruby ruby-dev libmysqlclient-dev libsqlite3-dev nodejs libmcrypt-dev
cd /var/www/
git clone https://github.com/unreno/ego_browse
cd ego_browse
gem install bundler
bundle install
cp config/database.yml.example config/database.yml
vi config/database.yml
cp config/secrets.yml.example config/secrets.yml
vi config/secrets.yml
cp config/mcrypt.yml.example config/mcrypt.yml
vi config/mcrypt.yml
passenger start --port XXX
#	OR	rails server -d
open http://localhost:3000
```

Prefering to use passenger.
Adding apache configuration.
Need to not use port 80, which is being a problem.
Server or router not cooperating.


In production, ego_browse is installed in `/var/www/ego_browse/`

