# GroupServ

GroupServ manages **groups of accounts** named like `!staff`, in the style of Atheme's GroupServ. Each group has a member list, and each member has flags that say what they can do in the group.

It is included by default through `groupserv.example.conf`. Remove that `include` block from `warden.conf` to turn it off.

## Flags

| Flag | Meaning |
|---|---|
| `F` | Founder: everything, including `SET OPEN`, `SET GROUPNAME` and `DROP` |
| `f` | Change members' flags |
| `A` | View the member list |
| `m` | Read memos sent to the group (coming soon) |
| `c` | Get the group's channel access (coming soon) |
| `v` | Take vhosts offered to the group (coming soon) |
| `s` | Use `SET` on the group |
| `i` | Invite accounts to the group |
| `b` | Banned: can't `JOIN` the group |

`*` means all of them except `F` and `b`. Only a founder can give or take `F`, and the last founder can't be removed.

## Commands

| Command | What it does |
|---|---|
| `REGISTER !group` | Register a group, with you as founder (up to `maxgroups`, default 5) |
| `DROP !group [key]` | Drop a group you founded; the first call gives you the key |
| `FLAGS !group [account [changes]]` | List members (needs `A`), or change someone's flags (needs `f`), e.g. `FLAGS !staff alice +Ac`. Anyone can leave with `FLAGS !group yourname -*` |
| `JOIN !group` | Join an open group, or one you were invited to; you get its join flags |
| `INVITE !group account` | Invite an account (needs `i`); they are told, or get a memo if offline |
| `INFO !group` | Show a group; founders and member count only for members, unless it is public |
| `LIST [pattern]` | List public groups (all groups for opers with `groupserv/auspex`) |
| `LISTCHANS !group` | Channel access lists the group is on (needs `c`) |
| `SET !group option [value]` | `DESCRIPTION`, `URL`, `EMAIL`, `CHANNEL`, `JOINFLAGS`, `PUBLIC` (need `s`); `OPEN`, `GROUPNAME` (need `F`); `ACSNOLIMIT`, `REGNOLIMIT` (opers with `groupserv/admin`) |
| `FDROP !group`, `FFLAGS !group account changes` | Operator versions of `DROP` and `FLAGS`, with the `groupserv/fdrop` and `groupserv/fflags` permissions |

`SET !group OPEN ON` only works if `enable_open_groups = yes` in the `groupserv` module block.

## Accounts, not names

Members are stored by account, not by nick. So:

* If a member's account is dropped, they leave every group. Whoever registers that name later starts with no access.
* If a group's last founder is dropped, the longest-standing member who could change flags becomes founder (or else the longest-standing member). A group with no members left is dropped.
* Renaming an account (changing its display nick) keeps its memberships.

## Not done yet

Groups in ChanServ access lists (`c`), memos to groups (`m`), group vhosts (`v`) and `SET NEVEROP` are planned next.
