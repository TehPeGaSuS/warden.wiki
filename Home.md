# Warden wiki

Warden is IRC services (NickServ, ChanServ, OperServ, BotServ, HostServ, MemoServ, GroupServ and Global) for IRC networks. It is a fork of [Anope](https://github.com/anope/anope), with a focus on networks that carry large lists (forbids, users, akills) and on UnrealIRCd.

## Start here

* [[Installing]]: build and install Warden from source.
* [[Linking to your IRCd]]: the two halves of the link, the IRCd side and the Warden side.
* [[Coming from Anope]]: move an existing Anope install over.
* [[Supported IRCds]]: which IRCds are tested, and how much.
* [[Running Warden]]: start, stop, reload and keep it running.
* [[GroupServ]]: groups of accounts like `!staff`.
* [[ChanFix]]: gives ops back in unregistered channels.
* [[FAQ]]: common questions and problems.
* [[Getting help]]: where to ask, and what to include.

## What is different from Anope

* Large forbid files load in a fraction of a second instead of freezing services for many seconds, and `FORBID LIST` can be paged.
* `AKILL`, `SNLINE` and `SQLINE` lists stop at 50 entries unless you ask for a range, so a big list no longer floods you off the network.
* `BOT DEL` takes masks, so you can remove many BotServ bots at once.
* Solanum is supported directly, and AKILLs and SNLINEs actually reach it.
* `NickServ CERT ADD <fingerprint>` lets you add a certificate you aren't connected with. It stays pending until you confirm it by logging in with your password while using that certificate.
* A TLS link to the IRCd can be pinned to the IRCd's key with `uplink { spkifp }`, so nobody can intercept the link password.
* `enc_pbkdf2` hashes passwords with PBKDF2 and reads Atheme's `pbkdf2v2` hashes, so users keep their passwords when a network moves from Atheme.
* ircd-ratbox support has been removed.

Warden is developed with AI assistance. Every change is reviewed and tested by a human before release.
