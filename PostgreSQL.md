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
./Config -quick # reuses your earlier answers
make -C build install
```

The Windows installer includes the module.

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
* `sslmode` takes the usual libpq values (`disable`, `prefer`, `require`, `verify-full`, ...). The default is `prefer`, which uses TLS if the server offers it but falls back to plain text and doesn't check the certificate. For a database on another machine, use `verify-full`, so the password and data can't be read or redirected on the way. libpq then needs the CA that signed the server's certificate: put it in `~/.postgresql/root.crt` of the user Warden runs as, or point the `PGSSLROOTCERT` environment variable at it (with libpq 16 or later, `PGSSLROOTCERT=system` uses the system's trusted CAs).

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

Stop Warden and make a backup of your MySQL database before you start. Warden copies everything in one start: accounts, channels and everything else keep their ids, and chanstats keeps its statistics and reset dates.

1. Create the PostgreSQL database (see above) and leave it empty.
2. In `modules.conf`, load **both** the `mysql` and the `postgresql` modules.
3. Point `db_sql` at PostgreSQL and tell it where to copy from:
   ```
   module { name = "db_sql"; engine = "postgresql/main"; convert_from = "mysql/main" }
   ```
   And in `chanstats.conf`:
   ```
   engine = "postgresql/main"
   convert_from = "mysql/main"
   ```
4. Start Warden. The log says `db_sql: Copied N objects` and `Copied N statistics rows`.
5. Remove `convert_from` and the `mysql` module when you're happy.

The copy only happens while the PostgreSQL database has no Warden tables, so a second start never copies again. If `mysql/main` can't be reached on that first start, Warden stops rather than starting with an empty database.

If you use `db_sql_live`, do the copy with `db_sql` and switch to `db_sql_live` afterwards.

`convert_from` works between any of the engines, e.g. SQLite to PostgreSQL. To move from a file database (`db_json`, `db_flatfile`) to SQL, use `import = yes` instead (see the `db_sql` block in `warden.example.conf`).

### sql_authentication and sql_oper queries

These run your own queries against your website's tables, so you may need to adjust them:

* Backticks around names are fine. Warden turns them into PostgreSQL's double quotes before sending the query.
* PostgreSQL names are case-sensitive when quoted: `` `UserName` `` only matches a column created as `"UserName"`.
* Replace MySQL-only functions: `IFNULL(a, b)` → `COALESCE(a, b)`, `UNIX_TIMESTAMP()` → `extract(epoch from now())`, `CONCAT()` works in both, `MD5()` works in both.

## Chanstats resets

Warden resets the daily, weekly (from Sunday) and monthly statistics itself at local midnight, on every database. A reset missed while Warden was down happens when it starts again. Anope used MySQL events for this. When Warden starts on MySQL, it removes those events and the old stored procedures, so the statistics are not reset twice.
