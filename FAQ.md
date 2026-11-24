# FAQ

### Warden starts but never links.

Run `bin/warden --nofork --debug` and watch the IRCd's server notices at the same time. The usual causes are:

* the password differs between the two sides;
* `serverinfo { name }` doesn't match the IRCd's link block;
* the IRCd isn't listening on that port for servers;
* the wrong protocol module is loaded;
* on Solanum and ircd-hybrid, `serverinfo { id }` is missing or clashes with another server.

See [[Linking to your IRCd]].

### Services link, but can't set modes or bans (UnrealIRCd).

The services server name is missing from `ulines {}` in `unrealircd.conf`, or the IRCd hasn't been rehashed since you added it.

### How do I make myself a services operator?

Register your nick with NickServ, then add it to an `oper` block in `warden.conf` (look for the commented examples), with the type you want, such as `Services Root`. `/msg OperServ RELOAD` or restart. Identify to NickServ, and `/msg OperServ OPER LIST` should list you.

### Where is my database, and how do I back it up?

By default it is `data/warden.json`. Warden also keeps rotating copies in `data/backups/`. To make your own copy, either stop Warden first, or run `/msg OperServ UPDATE` to write the database to disk and copy it right after.

### I forbid a whole list of email domains and RELOAD used to freeze services.

Not any more. File-based forbids load in well under a second, even with tens of thousands of lines. Use `FORBID LIST EMAIL 1-100` and so on to page through them.

### LIST only shows 50 entries.

That's on purpose: a list with thousands of entries can flood you off the network. Give a range, for example `AKILL LIST 51-100`, or set `listmax` in the module's configuration block. `0` means no limit.

### How do I remove lots of BotServ bots?

`/msg BotServ BOT DEL Spam*` removes every bot whose nick starts with `Spam`. Separate several masks with commas, and put `!` in front of a mask to keep the bots it matches, for example `BOT DEL *,!Chii,!Mahoro`. Bots defined in the configuration, such as the services themselves, are never removed.

### How do I add a certificate I'm not connected with right now?

`/msg NickServ CERT ADD <fingerprint>`. The fingerprint is stored as **pending** for an hour (set by `pendingexpiry` in the `ns_cert` block). To confirm it, connect using that certificate and identify with your password. Until then, it logs nobody in and doesn't stop anyone else from adding it. Fingerprints are public, so this stops someone from tying your certificate to their own account. `CERT LIST` shows pending entries, and `CERT DEL` removes them.

### We're moving from Atheme. Do users keep their passwords?

Usually, yes. Load `db_atheme` to import the Atheme database, and load the encryption modules matching the hashes Atheme used:

* `enc_pbkdf2` for `pbkdf2v2` (Atheme's default);
* `enc_bcrypt`, `enc_argon2` or `enc_posix` for the others.

Each password is re-hashed with your primary encryption module the first time its owner logs in.

A few Atheme formats can't be read: the old `pbkdf2` module, `pbkdf2v2` with MD5, `scrypt` and `crypt3-des`. Those accounts get a random password, and their owners need to reset it. SCRAM hashes with non-ASCII passwords may not verify either, because Warden doesn't apply SASLprep.

### Can I use Anope modules?

Third-party modules written for Anope 2.1 usually work after renaming `Anope::` to `Warden::` and rebuilding. Put them in `modules/third` and re-run `./Config` and `make -C build install`.

### Will Anope's documentation apply?

Mostly, yes. The commands and configuration are the same apart from the differences listed on [[Home]] and [[Coming from Anope]]. Please don't ask the Anope team for help with Warden, though; ask here.
