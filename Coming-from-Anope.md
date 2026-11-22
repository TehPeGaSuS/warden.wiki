# Coming from Anope

Warden starts from Anope 2.1, so an existing Anope 2.x install can move over without starting again.

## Before anything else

**Back up your Anope `conf` and `data` directories.** Warden leaves the original files alone, but a backup costs nothing.

## What carries over

* **The database.** If Warden finds no `warden.json` but does find `anope.json`, it copies it to `warden.json` and loads that. The original stays where it was. The same applies to the old flatfile database (`anope.db`).
* **The configuration.** If there is no `warden.conf` and you did not pass `--config`, Warden loads `anope.conf` and warns you. Rename it to `warden.conf` once you are happy.
* **RPC clients.** The JSON-RPC interface still accepts the old `anope.*` method names alongside the new `warden.*` ones, so tools such as MagIRC keep working. The old names are deprecated and will go away in a future release.
* **XML-RPC is gone.** The `xmlrpc` module was removed; load `jsonrpc` instead (same methods, same tokens).

## What you need to change

* **The binary is now `warden`**, not `services` or `anope`. Update cron jobs, systemd units and scripts. A ready-made `warden.service` and `wardenrc` are installed next to the binary.
* **Protocol module `ratbox` is gone.** If you were using it for an ircd-ratbox network, there is no replacement; Solanum users should load `solanum`, which no longer needs it.
* **Third-party modules must be rebuilt**, and any that use the `Anope::` namespace need it renamed to `Warden::`. Most of the time that is a search-and-replace.
* **Lists stop at 50 entries.** `FORBID`, `AKILL`, `SNLINE` and `SQLINE` `LIST` show the first 50 unless you give a range such as `LIST 51-100`. Scripts that expect the whole list in one go should ask for a range, or you can set `listmax = 0` in that module's block to get the old behaviour back.
* **`NickServ RECOVER` can switch accounts.** With the nick's password (or a matching certificate), `RECOVER` now logs you out of your current account and into the nick's one, and moves you to the nick even when it is offline or held. The example config also adds `NickServ LOGIN <nick> <password>` as another name for it. Opers recovering a nick through the `nickserv/recover` privilege are not switched away from their own account.

## Suggested steps

1. Build and install Warden into a new directory ([[Installing]]). Don't install over Anope.
2. Copy your Anope `conf/` and `data/` into the new install.
3. Stop Anope.
4. Start Warden in the foreground (`./bin/warden --nofork`) and check that it links and your accounts are there.
5. Rename `anope.conf` to `warden.conf` and stop Warden from warning.
6. Start it normally.

If something does not carry over, please open an issue.
