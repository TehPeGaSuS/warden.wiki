# ChanFix

ChanFix remembers who usually has ops in **unregistered** channels, and can give them back when a channel loses all its ops or is taken over. It works like Atheme's chanfix. Registered channels are left to ChanServ.

It is optional: uncomment the `chanfix.example.conf` include in `warden.conf` to turn it on.

## How it works

* Every few minutes (`gatherinterval`, default 5m) every op in every unregistered channel gains a point. Identified users count 1.5 times as much. Scores slowly fade, and ops not seen for `retention` (28 days) are forgotten.
* People are recognised by their account, or else by `user@host` (with the displayed host), like Atheme.
* A **fix** ops the channel's highest scorers. It starts with people at 70% of the best score and lowers the bar to 30% over `fixtime` (1h), until the channel has ops again.
* `CHANFIX #channel` also lowers the channel's timestamp, which makes the IRCd remove *everyone's* ops and modes, so a takeover can't keep its ops.
* While a fix can't op anyone yet, `+i`, `+l`, `+k` and bans are removed so the usual ops can get back in (`clearmodes`). This only happens during a fix.
* With `autofix = yes` (off by default), opless channels are fixed without anyone asking.

## Commands

| Command | Permission | What it does |
|---|---|---|
| `CHANFIX #channel` | `chanfix/chanfix` | Fix a channel (needs a best score of at least `minfixscore`, default 12) |
| `SCORES #channel [count]` | `chanfix/auspex` | The highest scores in a channel |
| `INFO #channel` | `chanfix/auspex` | Best score, whether it needs or is getting a fix, MARK and NOFIX |
| `LIST [pattern]` | `chanfix/auspex` | Tracked channels |
| `MARK #channel ON note \| OFF` | `chanfix/mark` | A note for other staff |
| `NOFIX #channel ON reason \| OFF` | `chanfix/nofix` | Stop ChanFix from fixing the channel |

## Options worth knowing

* `minusers` only tracks channels with at least that many users, and `exclude` skips channels matching any of its masks (e.g. `"#services*, #opers"`), to keep the database small on big networks.
* `restrictregister = yes` stops people with a low score from registering a channel that others usually run (as in Atheme).
