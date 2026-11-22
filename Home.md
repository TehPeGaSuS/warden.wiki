# Warden wiki

Warden is IRC services (NickServ, ChanServ, OperServ, BotServ, HostServ, MemoServ and Global) for IRC networks. It is a fork of [Anope](https://github.com/anope/anope), with a focus on networks that carry large lists (forbids, users, akills) and on UnrealIRCd.

## Start here

* [[Installing]]: build and install Warden from source.
* [[Linking to your IRCd]]: the two halves of the link, the IRCd side and the Warden side.
* [[Coming from Anope]]: move an existing Anope install over.
* [[Supported IRCds]]: which IRCds are tested, and how much.
* [[Running Warden]]: start, stop, reload and keep it running.
* [[FAQ]]: common questions and problems.
* [[Getting help]]: where to ask, and what to include.

## What is different from Anope

* Large forbid files load in a fraction of a second instead of freezing services for many seconds, and `FORBID LIST` can be paged.
* `AKILL`, `SNLINE` and `SQLINE` lists stop at 50 entries unless you ask for a range, so a big list no longer floods you off the network.
* `BOT DEL` takes masks, so you can remove many BotServ bots at once.
* Solanum is supported directly, and AKILLs and SNLINEs actually reach it.
* ircd-ratbox support has been removed.

Warden is developed with AI assistance. Every change is reviewed and tested by a human before release.
