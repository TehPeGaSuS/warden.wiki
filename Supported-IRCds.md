# Supported IRCds

| Tier | IRCd | Protocol module | What it means |
|---|---|---|---|
| 1 | UnrealIRCd 6 | `unrealircd` | Tested for every release and run in production. |
| 2 | InspIRCd 4 | `inspircd` | Best effort: tested, fixed when it breaks. |
| 2 | Solanum | `solanum` | Best effort. |
| 2 | ircd-hybrid 8.2 | `hybrid` | Best effort. |
| 2 | ngIRCd | `ngircd` | Best effort. |
| Unsupported | plexus | `plexus` | Still in the tree but never tested. It may be removed. |
| Removed | ircd-ratbox | — | No release since 3.0.10 in January 2016. Use Solanum, which descends from it. |

"Tested" means that services are linked to that IRCd and checked against what the IRCd itself reports: logins, channel joins and modes, topics, bans, kills, nick changes, and akills, SNLINEs and SQLINEs.

## Windows

Windows build files are inherited from Anope. They may work, but nobody tests them, and Windows problems are not treated as bugs.

## An IRCd that isn't listed?

Open a discussion. Adding a protocol module means someone has to test it on an ongoing basis, so the answer depends on whether that someone exists.
