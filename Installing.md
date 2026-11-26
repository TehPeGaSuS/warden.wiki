# Installing

Warden is built from source. These steps are for Linux and the BSDs; Windows builds are inherited from Anope and are not supported.

## What you need

* A C++ compiler with C++17 support (GCC or Clang).
* CMake 3.20 or newer. Check with `cmake --version`.
* `make` (or Ninja).
* Optional, for extra modules: the development packages for the libraries they use (MariaDB/MySQL, PostgreSQL (libpq), SQLite, OpenSSL or GnuTLS, LDAP, PCRE2, Argon2).

Do **not** build or run Warden as root. Use the same account as your IRCd, or a dedicated one.

## Get the source

```
git clone https://github.com/TehPeGaSuS/warden.git repo-warden
cd repo-warden
```

The source goes in its own folder, `repo-warden`, because Warden installs to `~/warden` by default.

## Optional: enable extra modules

Some modules are disabled because they need an extra library: the MySQL, PostgreSQL and SQLite backends ([[PostgreSQL]] has its own page), LDAP, the TLS modules (needed to link over TLS), regex engines, and Argon2 password hashing. To turn them on:

```
./extras
```

Pick the ones you want. You can come back and do this later: run `./extras`, then `./Config -quick` (it reuses your earlier answers) and `make -C build install`.

## Configure, build and install

```
./Config
make -C build install
```

`./Config` asks a few questions, such as where to install. If you are unsure, take the default; it installs to `~/warden`.

After installing, make sure the `data` directory is readable only by you. It holds your databases.

## Create the configuration

```
cd ~/warden/conf
cp warden.example.conf warden.conf
```

Open `warden.conf` and work through it. At minimum, you must set:

* the `uplink` block: where your IRCd is, the port, and the link password;
* the `serverinfo` block: the name Warden uses on the network;
* the protocol module (`module { name = "unrealircd" }`, for example);
* the `networkinfo` block: your network name and length limits.

The defaults will **not** work as they are.

`warden.conf` includes the other `*.example.conf` files (one per service). To change one of them, copy it (for example `nickserv.example.conf` to `nickserv.conf`), edit the copy, and change the matching `include` in `warden.conf` to point at it. That way, updates to the example files never overwrite your changes.

Next: [[Linking to your IRCd]].
