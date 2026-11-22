# Running Warden

## Starting

```
~/warden/bin/warden
```

Warden goes into the background. If the configuration has errors, they are printed and Warden exits; fix them and try again.

For troubleshooting, keep it in the foreground and turn on debugging:

```
~/warden/bin/warden --nofork --debug
```

Other useful options (`warden --help` lists them all):

* `--config=file.conf` loads a different configuration file.
* `--readonly` makes no changes to the databases.
* `--noexpire` stops anything from expiring. This is useful when testing a copied database.
* `--support` prints build and environment details for a bug report.

## Reloading the configuration

Either `/msg OperServ RELOAD` from IRC, or send the process `SIGHUP`. Large forbid files are fine to reload; they take well under a second.

## Stopping

`/msg OperServ SHUTDOWN` saves the databases and quits. `/msg OperServ RESTART` saves and starts again.

## Keeping it running

### systemd

`make install` puts a `warden.service` next to the binary. To run it as your own user:

```
mkdir -p ~/.config/systemd/user
cp ~/warden/bin/warden.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now warden
loginctl enable-linger $USER    # keep it running after you log out
```

### cron

If you can't use systemd, `conf/cron.example.sh` checks whether Warden is running and starts it if not. Copy it to `cron.sh`, edit the settings at the top, `chmod +x` it, and add a crontab entry such as:

```
*/5 * * * * $HOME/warden/conf/cron.sh >/dev/null 2>&1
```

### wardenrc

`bin/wardenrc` is a small start/stop/restart/status script for people who prefer a script to a service manager.
