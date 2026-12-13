The web portal lets people manage their services account from a browser instead of IRC commands. It replaces webcpanel, which is deprecated and will be removed in a future release.

It lives in `webportal/` in the Warden source. It is a small PHP site served by your own web server (Apache or nginx), and it talks to Warden over JSON-RPC, so it can run on the services machine or anywhere that can reach Warden's RPC port.

## What it does

* **Account:** account details and settings, certificate fingerprints, memos (read, send, delete), vhost requests, dropping the account.
* **Channels:** access list, akick list, settings, modes and dropping, for every channel the account has access on.
* **Opers:** AKILLs.
* **Email links:** the confirmation links in registration, email change and password reset emails open portal pages.

Every change asks for confirmation: email links open a page with a **Confirm** button (mail scanners open every link in an email and must not confirm anything), and removing entries or dropping opens a confirmation popup. It has a light and a dark theme, and needs no JavaScript.

The portal can't register new accounts; people register on IRC as usual.

## Setting it up

1. In `modules.conf`, load `httpd`, `jsonrpc` and `rpc_user` (it is commented out in the example), and add a `token` block to the `jsonrpc` module. Keep the RPC port reachable only from the machine running the portal: the token can do anything.
2. Copy `webportal/` to the web server, copy `lib/config.example.php` to `lib/config.php`, and fill in the RPC address and token. `PORTAL_TITLE` sets the network name shown next to the logo.
3. Point the web server at `webportal/public` only. `lib/` holds the token and must never be reachable from the web. Example Apache and nginx configs are in `webportal/deploy/`.
4. Serve it over HTTPS.
5. In `warden.conf`, set `weburl` in the `mail` block to the portal's address, for example `weburl = "https://services.example.org"`, and don't load webcpanel. Emails then carry a link to the portal next to the IRC command.

```
mail
{
	weburl = "https://services.example.org"
}
```

If your email templates are older than Warden 1.0.2, add a line such as `{?link}Or click here to confirm: {link}{/link}` to them.

More details, including the Cloudflare setup, are in `webportal/README.md`.
