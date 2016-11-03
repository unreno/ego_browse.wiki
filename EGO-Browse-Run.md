
Adding `export RAILS_ENV=production` to your `~/.bashrc` or `~/.bash_profile` is prefered but
the development and production servers are set to the same so should work either way.
This option could be set in the call as well with the option `--environment production`.

By default, passenger will start the app on port 3000.
If this is OK, `--port XXX` is unnecessary.
If it is not, specify the port.

```BASH
cd /var/www/ego_browse/
passenger start --port XXX
```

If you wish to run this in the background, simply add the option `--daemonize`

```BASH
cd /var/www/ego_browse/
passenger start --port 8080 --environment production --daemonize
```



To stop it ...

```BASH
cd /var/www/ego_browse/
passenger stop --port XXX
```

