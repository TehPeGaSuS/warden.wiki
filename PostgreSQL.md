Warden can keep its data in PostgreSQL through the `postgresql` extra module. It works with every module that uses SQL:

* `db_sql` and `db_sql_live` (the services database)
* chanstats (`ChanServ STATS`, `TOP` and friends)
* `sql_authentication`, `sql_oper` and `sql_log`

MySQL/MariaDB and SQLite are still supported. You don't have to switch.

## Building the module

Install the libpq development package, then enable the module like any other extra (see [[Installing]]):

| System | Package |
|---|---|
| Debian / Ubuntu | `libpq-dev` |
| Fedora / RHEL | `libpq-devel` |
| Alpine | `libpq-dev` |
| Arch | `postgresql-libs` |

```
./extras        # choose postgresql
make -C build install
```

The Windows installer does not include the module yet.

## Creating the database

As the `postgres` user:

```
createuser --pwprompt warden
createdb --owner=warden warden
```

Warden creates its own tables on first start. It does not need superuser rights.

## Configuration

In `modules.conf`, enable the `postgresql` block:

```
module
{
	name = "postgresql"

	postgresql
	{
		name = "postgresql/main"
		database = "warden"
		server = "127.0.0.1"
		username = "warden"
		password = "secret"
		port = 5432
	}
}
```

* To use a Unix socket, set `socket` to the directory that holds it (often `/run/postgresql`). `server` is then ignored, and with peer authentication you can leave `password` empty.
* `sslmode` takes the usual libpq values (`disable`, `prefer`, `require`, `verify-full`, ...). The default is `prefer`.

Then point the modules that should use it at `postgresql/main`. For example, in `warden.conf`:

```
module
{
	name = "db_sql"
	engine = "postgresql/main"
}
```

And in `chanstats.conf`:

```
engine = "postgresql/main"
```

## Live mode (`db_sql_live`)

`db_sql_live` lets other programs, such as a website, a webchat or a script, read and change Warden's data while it runs.

On MySQL and SQLite it polls: almost every lookup asks the database what changed. On PostgreSQL it uses notifications instead:

* Warden adds a trigger (`<table>_live`) to each of its tables and a function, `warden_live_notify()`. Any insert, update or delete, from Warden or anything else, sends a notification on the `warden21_live` channel (`<prefix>live` if you set a `prefix`).
* Warden listens on a second connection and reads only the rows that changed. Lookups never wait for the database, and changes from other programs show up within moments.
* If that connection drops, Warden reconnects every 5 seconds and then catches up on changes and deletions it missed.

Nothing needs configuring. Load `db_sql_live` with `engine = "postgresql/main"` and the log says `Using PostgreSQL notifications for live updates`. The database user needs to be allowed to create triggers and functions; the owner of the database is.

### Writing from other programs

* **Changing things:** update the row, e.g. `UPDATE "warden21_NickCore" SET email = 'new@example.com' WHERE display = 'alice';`. Warden doesn't need the `timestamp` column changed.
* **Deleting things:** `DELETE` the row. Setting `timestamp` to `NULL`, which is how deletions work with MySQL live mode, still works too.
* **Adding things:** leave `id` out; PostgreSQL assigns it. Objects point at each other by their unique ids, not by row ids. For example, a nick's `ncid` is its account's `uniqueid`. To register an account from a website, insert the `NickCore` row with a `display`, a `uniqueid` you choose (any unused number), a `pass` in a format an `enc_*` module you load understands, an `email` and `registered` (a Unix time), then the `NickAlias` row with `nick`, `ncid` = that `uniqueid`, `registered` and `last_seen`. Do it in one transaction.
* Warden table and column names have capitals, so quote them: `"warden21_NickCore"`, `"AUTOOP"`.

## Moving from MySQL/MariaDB

Stop Warden and make a backup of your MySQL database before you start.

### Services data (`db_sql` / `db_sql_live`)

Warden copies the data itself, going through a JSON file. Accounts, channels and everything else keep their ids.

1. Load `db_sql` on MySQL **first**, then `db_json`:
   ```
   module { name = "db_sql"; engine = "mysql/main" }
   module { name = "db_json" }
   ```
   Start Warden and stop it again. It reads MySQL and writes `data/warden.json`.
2. Swap them around: `db_json` first, then `db_sql` on PostgreSQL with `import = yes`:
   ```
   module { name = "db_json" }
   module { name = "db_sql"; engine = "postgresql/main"; import = yes }
   ```
   Start Warden and stop it again. It reads the JSON file and writes everything to PostgreSQL.
3. Keep only the PostgreSQL module and remove `import = yes`:
   ```
   module { name = "db_sql"; engine = "postgresql/main" }
   ```
   Move `warden.json` out of the way, or keep `db_json` loaded as a second copy if you like.

If you use `db_sql_live`, do steps 1 and 2 with `db_sql` and switch back to `db_sql_live` in step 3.

### Chanstats

Chanstats tables are not services data, so steps 1–3 don't carry them. Copy them by hand:

1. Start Warden once with chanstats on PostgreSQL, so that it creates the table, then stop it. Do this before anyone chats in a stats channel, or empty the table first with `TRUNCATE chanstats21_chanstats;`.
2. Export from MySQL. The column list must be the same in both commands:
   ```
   COLS="chan,nick,type,letters,words,line,actions,smileys_happy,smileys_sad,smileys_other,kicks,kicked,modes,topics,time0,time1,time2,time3,time4,time5,time6,time7,time8,time9,time10,time11,time12,time13,time14,time15,time16,time17,time18,time19,time20,time21,time22,time23"
   mysql -u warden -p warden -B -N -e "SELECT $COLS FROM chanstats21_chanstats" > chanstats.tsv
   ```
3. Import into PostgreSQL:
   ```
   psql -U warden warden -c "\copy chanstats21_chanstats ($COLS) FROM 'chanstats.tsv'"
   ```

If you set a chanstats `prefix`, use it in place of `chanstats21_`.

### sql_authentication and sql_oper queries

These run your own queries against your website's tables, so you may need to adjust them:

* Backticks around names are fine. Warden turns them into PostgreSQL's double quotes before sending the query.
* PostgreSQL names are case-sensitive when quoted: `` `UserName` `` only matches a column created as `"UserName"`.
* Replace MySQL-only functions: `IFNULL(a, b)` → `COALESCE(a, b)`, `UNIX_TIMESTAMP()` → `extract(epoch from now())`, `CONCAT()` works in both, `MD5()` works in both.

## Chanstats resets

Warden resets the daily, weekly (from Sunday) and monthly statistics itself at local midnight, on every database. A reset missed while Warden was down happens when it starts again. Anope used MySQL events for this. When Warden starts on MySQL, it removes those events and the old stored procedures, so the statistics are not reset twice.
