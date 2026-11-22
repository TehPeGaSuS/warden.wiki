# Linking to your IRCd

Warden is an IRC server with its service bots on it. The IRCd needs to accept it as a linked server and trust it as services; Warden needs to know where to connect and which protocol to speak.

Both sides must agree on three things:

* **The server name**: `serverinfo { name }` in Warden must match the IRCd's link block name.
* **The password**: `uplink { password }` in Warden must match the IRCd's link password.
* **The port**: `uplink { port }` in Warden must be a port the IRCd listens on for servers.

## The Warden side

In `warden.conf`:

```
uplink
{
	host = "127.0.0.1"
	port = 6900
	password = "change-me"
}

serverinfo
{
	name = "services.example.net"
	description = "Warden IRC Services"
	#id = "00A"    # needed for Solanum and ircd-hybrid; see below
}

module { name = "unrealircd" }
```

Use the protocol module for your IRCd: `unrealircd`, `inspircd`, `solanum`, `hybrid` or `ngircd`. See [[Supported IRCds]].

## UnrealIRCd 6

In `unrealircd.conf`:

```
listen {
	ip 127.0.0.1;
	port 6900;
	options { serversonly; }
}

link services.example.net {
	incoming { mask 127.0.0.1; }
	password "change-me";
	class servers;
}

ulines { services.example.net; }
```

The `ulines` entry is required; without it, services cannot change modes or set bans properly. Then run `/rehash` on the IRCd.

## InspIRCd 4

In `inspircd.conf`:

```
<module name="account">
<module name="hidechans">
<module name="services">
<module name="spanningtree">

<bind address="127.0.0.1" port="6900" type="servers">

<link name="services.example.net"
      ipaddr="127.0.0.1"
      port="6900"
      sendpass="change-me"
      recvpass="change-me">

<services server="services.example.net" silent="yes">
```

## Solanum

Solanum needs a server ID. Set `id` in Warden's `serverinfo` (three characters: a digit, then two digits or capital letters, e.g. `00A`) and make sure no other server uses it.

In `ircd.conf`:

```
connect "services.example.net" {
	host = "127.0.0.1";
	send_password = "change-me";
	accept_password = "change-me";
	port = 6900;
	class = "server";
	flags = topicburst;
};

service {
	name = "services.example.net";
};
```

Solanum has no `shared {}` block for services; the `service {}` block is what grants them their powers.

## Checking the link

Start Warden in the foreground with debugging on, so you can see what happens:

```
~/warden/bin/warden --nofork --debug
```

A good link logs `Successfully connected to uplink`. If it doesn't, the IRCd's server notices usually say why: wrong password, unknown server name, or no link block for that address.
