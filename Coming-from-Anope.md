# Coming from Anope

Warden starts from Anope 2.1, so an existing Anope 2.x install can move over without starting again.

## Before anything else

**Back up your Anope `conf` and `data` directories.** Warden leaves the original files alone, but a backup costs nothing.

## What carries over

* **The database.** If Warden finds no `warden.json` but does find `anope.json`, it copies it to `warden.json` and loads that. The original stays where it was. The same applies to the old flatfile database (`anope.db`).
* **SQL databases (`db_sql`, `db_sql_live`).** If you never set `prefix`, Anope's tables are called `anope21_*` and Warden's default is `warden21_*`. On its first start Warden renames the `anope21_*` tables to `warden21_*` and logs how many it renamed. It leaves them alone if you set `prefix` yourself or if `warden21_*` tables already exist. **Stop Anope first**: an Anope still running against that database would lose its tables. To go back to Anope, rename them back, for example on MySQL/MariaDB `RENAME TABLE warden21_NickCore TO anope21_NickCore;` for each table (SQLite: `ALTER TABLE warden21_NickCore RENAME TO anope21_NickCore;`). Chanstats tables (`chanstats21_*`) are unchanged.
* **Atheme import settings.** `db_atheme`'s `cs_set_misc` / `ns_set_misc` blocks still accept the old `anope = "..."` key alongside `warden = "..."`.
* **The configuration.** If there is no `warden.conf` and you did not pass `--config`, Warden loads `anope.conf` and warns you. Rename it to `warden.conf` once you are happy.
* **RPC clients.** The JSON-RPC interface still accepts the old `anope.*` method names alongside the new `warden.*` ones, so tools such as MagIRC keep working. The old names are deprecated and will go away in a future release.
* **XML-RPC is gone.** The `xmlrpc` module was removed; load `jsonrpc` instead (same methods, same tokens).
* **`warden.command` accepts unregistered nicks.** A valid nick that isn't registered runs the command as that nick without an account, so `NickServ REGISTER` works over RPC again (as it did with Anope 2.0's XML-RPC). Refusals such as "You must be logged into an account" now come back as the result instead of a misleading "No such command" error, and replies no longer contain stray `\u001B` characters.

## What you need to change

* **The binary is now `warden`**, not `services` or `anope`. Update cron jobs, systemd units and scripts. A ready-made `warden.service` and `wardenrc` are installed next to the binary.
* **Protocol module `ratbox` is gone.** If you were using it for an ircd-ratbox network, there is no replacement; Solanum users should load `solanum`, which no longer needs it.
* **Third-party modules must be rebuilt**, and any that use the `Anope::` namespace need it renamed to `Warden::`. Most of the time that is a search-and-replace.
* **Forbidden channels are only kicked.** A user joining a channel that matches a `FORBID CHAN` entry is kicked, and the empty channel goes away. Anope also added a 1-minute Q-line (or had ChanServ hold the channel) for every channel name tried, which a script could use to flood the Q-line list. Set `chanaction = "hold"` in the `os_forbid` block to get the old behaviour back.
* **Lists stop at 50 entries.** `FORBID`, `AKILL`, `SNLINE` and `SQLINE` `LIST`, `CHANLIST` / `USERLIST` and HostServ `LIST`, show the first 50 unless you give a range such as `LIST 51-100`. NickServ, ChanServ and HostServ `LIST` ranges are written `51-100` too; the old `#51-100` form is gone, and ChanServ `LIST` takes channel patterns with or without their `#`. Scripts that expect the whole list in one go should ask for a range, or you can set `listmax = 0` in that module's block to get the old behaviour back.
* **`NickServ MSET` and `ChanServ MSET` are new** (`ns_mset`, `cs_mset`). They run a SASET (NickServ) or SET (ChanServ) option for every registered account or channel, e.g. `/msg NickServ MSET PRIVATE ON` after changing a default. Each change goes through the normal command and its checks, and a value the command rejects as a syntax error is caught on the first target before anything else is changed; you get one summary instead of a reply per target, and one log line. PASSWORD, EMAIL, DISPLAY, FOUNDER, SUCCESSOR, DESCRIPTION and free-text options are refused. Only Services Root has the `nickserv/mset` / `chanserv/mset` permission by default. If you used the third-party `ns_massset`, drop it.
* **Users are told when they get channel access.** `cs_accessnotify` sends a notice (or a memo, if they are offline) when someone else adds them to or removes them from a channel's access list (ACCESS, XOP or FLAGS), or makes them (or stops them being) its founder or successor, so nobody ends up with access they don't know about. Remove its `module` block from `chanserv.conf` to turn it off, or set `memo = no` for notices only.
* **Opers are told why their services oper access is off.** If an oper block's `certfp` or `host` doesn't match, the user gets a notice saying so (no fingerprints or masks are shown) and the details go to the log. This only happens once `require_oper` is met and, for blocks with a password, after `OperServ LOGIN`, so other users learn nothing about oper blocks.
* **`ChanServ FLAGS` has ADD and DEL.** `FLAGS #chan ADD mask +flags [description]` only adds a mask that isn't on the list yet, and `FLAGS #chan DEL mask` removes one (like `-*`). The Atheme-style `FLAGS #chan mask changes` still works. A description of `-` in `FLAGS`, `ACCESS ADD` or `XOP ADD` removes the entry's description (Anope had no way to clear it).
* **`ChanServ FLAGS` has templates.** `FLAGS #chan nick AOP` replaces the entry's flags with a named set, like Atheme. VOP, HOP, AOP, SOP and QOP are built from the privilege blocks' `xop` setting; add or redefine templates with `template { name = "MEMBER"; flags = "+Vi" }` in the `cs_flags` module block. `FLAGS #chan TEMPLATES` lists them, and `FLAGS LIST` shows an entry's template when its flags match one. A bare word that is neither a template nor a privilege name is now refused instead of being read as flag letters.
* **Negative access levels block status.** A user whose highest access entry is a negative ACCESS level (e.g. `/msg ChanServ ACCESS #chan ADD BadUser -1`) can't hold any status in that channel: voice, op and the like are removed as soon as anyone gives them. A positive ACCESS, XOP or FLAGS entry for the same user still wins.
* **AKICKs are re-checked.** Users already in a channel are checked against its AKICK list again when they change nick, log in or out, group a nick or change their displayed host, and everyone is checked once when services connect, so joining first and then switching to an autokicked nick no longer works. Set `recheck = no` in the `cs_akick` block to turn it off. If you used the third-party `cs_akick_check`, drop it.
* **ChanServ KEEPMODES can skip modes.** Like NickServ's, `cs_set` now has `norestore` (e.g. `norestore = "m"`): those channel modes are never restored by `SET KEEPMODES`. Use it for modes your IRCd has disabled, which Warden can't learn from the IRCd.
* **Logging out drops the HostServ vhost.** `NickServ LOGOUT` (and an account being dropped or switched) now removes the vhost HostServ applied, so the user's cloak shows again. A vhost set by anything else since (an oper block, the IRCd) is left alone.
* **SNLINE handles spaces.** `SNLINE ADD` keeps the whole reason (Anope cut it after the second word), and `SNLINE DEL`, `LIST` and `VIEW` accept masks with spaces such as `*john doe*`.
* **Opers keep their oper vhost.** An IRC operator who already has a different vhost (usually from their oper block) is no longer switched to their HostServ vhost when they identify or when services restart; they get it back when they deoper, and opers without a HostServ vhost get their cloak back instead of keeping the oper vhost. Set `keep_oper_vhost = no` in the `hostserv` block for the old behaviour.
* **Topic setters keep their full mask.** When the IRCd sends the setter as `nick!user@host` (UnrealIRCd's default `set::topic-setter nick-user-host`), Warden stores it that way and restores topics (KEEPTOPIC, TOPICLOCK) with it, instead of only the nick. Networks set to nick-only setters see no change. Topics stored before upgrading keep their nick until someone sets a new one.
* **Expiry warnings are built in.** `ns_expirenotice` and `cs_expirenotice` (loaded in `nickserv.conf` and `chanserv.conf`) warn owners by email and/or memo before a nick or channel expires (`warn`, default 7 days for nicks and 3 days for channels) and tell them when it has. Each warning is sent once per period of inactivity, even across restarts, and no direct email is sent when MemoServ already mails the memo. If you used the third-party `m_expirenotice`, drop it; the emails are now the `nick_expiring`, `nick_expired`, `chan_expiring` and `chan_expired` templates in the `mail` block.
* **`NickServ LOGIN <nick> <password>` is new.** It logs you out of your current account, logs you in to the nick's account and moves you to the nick, whether it is in use, held or free. `RECOVER` works exactly as in Anope. To disable `LOGIN`, remove its `command` line from `nickserv.conf`. Opers using the `nickserv/recover` privilege without a password are not switched away from their own account.

## Suggested steps

1. Build and install Warden into a new directory ([[Installing]]). Don't install over Anope.
2. Copy your Anope `conf/` and `data/` into the new install.
3. Stop Anope.
4. Rename `anope.conf` to `warden.conf` so Warden does not warn about it.
5. Start Warden in the foreground (`./bin/warden --nofork`) and check that it links and your accounts are there.
6. Start it normally.

If something does not carry over, please open an issue.
