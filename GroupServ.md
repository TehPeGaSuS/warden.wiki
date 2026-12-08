# GroupServ

GroupServ manages **groups of accounts** named like `!staff`, in the style of Atheme's GroupServ. Each group has a member list, and each member has flags that say what they can do in the group.

It is included by default through `groupserv.example.conf`. Remove that `include` block from `warden.conf` to turn it off.

## Flags

| Flag | Meaning |
|---|---|
| `F` | Founder: everything, including `SET OPEN`, `SET GROUPNAME` and `DROP` |
| `f` | Change members' flags |
| `A` | View the member list |
| `m` | Get memos sent to the group |
| `c` | Get the group's channel access |
| `v` | Take the group's vhost |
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
| `INVITE !group account` | Invite an account (needs `i`); they are told, or get a memo if offline. Invitations expire after `inviteexpire` (14 days by default) |
| `UNINVITE !group [account]` | Withdraw an account's invitation (needs `i`), or decline your own without an account |
| `INFO !group` | Show a group; founders and member count only for members, unless it is public |
| `LIST [pattern]` | List public groups (all groups for opers with `groupserv/auspex`) |
| `LISTCHANS !group` | Channel access lists the group is on (needs `c`) |
| `SET !group option [value]` | `DESCRIPTION`, `URL`, `EMAIL`, `CHANNEL`, `JOINFLAGS`, `PUBLIC`, `NEVEROP` (need `s`); `OPEN`, `GROUPNAME` (need `F`); `VHOST`, `ACSNOLIMIT`, `REGNOLIMIT` (opers with `groupserv/admin`) |
| `VHOST !group` | Take the group's vhost (needs `v`) |
| `FDROP !group`, `FFLAGS !group account changes` | Operator versions of `DROP` and `FLAGS`, with the `groupserv/fdrop` and `groupserv/fflags` permissions |

`SET !group OPEN ON` only works if `enable_open_groups = yes` in the `groupserv` module block.

## Accounts, not names

Members are stored by account, not by nick. So:

* If a member's account is dropped, they leave every group. Whoever registers that name later starts with no access.
* If a group's last founder is dropped, the longest-standing member who could change flags becomes founder (or else the longest-standing member). A group with no members left is dropped.
* Renaming an account (changing its display nick) keeps its memberships.

## Groups on channel access lists

A group can be put on any channel access list by name, with ACCESS, FLAGS or the XOP commands:

```
/CS FLAGS #chan !staff AOP
/CS ACCESS #chan ADD !staff 5
/CS SOP #chan ADD !staff
```

Members with the `c` flag (and not `b`) then get that access, exactly as if they were on the list themselves: auto-op, `WHY`, every privilege. `LISTCHANS !group` shows where a group is. Renaming a group with `SET GROUPNAME` updates these entries, and dropping it removes them. A group with `SET NEVEROP ON` can't be added.

## Members-only channels

`/CS SET GROUPONLY #chan !group` only lets members of the group join the channel; anyone else is banned and kicked. Users with access to the channel and services operators are always let in, and banned members (`b`) count as outsiders. `SET GROUPONLY #chan OFF` turns it off. `CS INFO` shows it as "Group only".

## Memos to a group

`/MS SEND !group text` sends a copy to every member with the `m` flag (except you), through MemoServ's normal checks, so each member's memo limit, ignore list and new-memo notice or email still apply. Anyone may send one, as in Atheme. The memo starts with `[!group]`, and the send delay counts once for the whole group.

## Group vhosts

A services operator with `groupserv/admin` sets a vhost on the group, which may use `{account}` and `{nick}`:

```
/GS SET !staff VHOST {account}.staff.example.net
```

Members with the `v` flag then take it with `/GS VHOST !staff`. It shows in HostServ with the creator `GroupServ (!staff)`, and it is taken back automatically if the member loses `v`, leaves the group, or the group is dropped. Renaming the group keeps it.
