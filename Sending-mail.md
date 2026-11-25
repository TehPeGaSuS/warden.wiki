Warden sends mail for registration and email-change confirmations, password resets, memo notifications and expiry notices. It can hand mail to a local `sendmail` program, or connect to an SMTP server itself.

## Sending through an SMTP server

This is the easiest way to use a mail provider, or your own mail server, without installing anything on the services machine. In the `mail` block of `warden.conf`:

```
mail
{
	usemail = yes
	sendfrom = "MyNet <services@example.org>"

	smtpserver = "smtp.example.org"
	smtpusername = "services@example.org"
	smtppassword = "secret"
}
```

You also need `ssl_openssl` or `ssl_gnutls` loaded in `modules.conf`. Warden won't start with TLS on and neither of them loaded.

| Setting | Default | Meaning |
|---|---|---|
| `smtpserver` | not set (use sendmail) | The SMTP server's hostname |
| `smtptls` | `starttls` | `starttls`, `tls` (TLS from the start) or `none` |
| `smtpport` | 587 / 465 / 25 | Follows `smtptls` |
| `smtpusername`, `smtppassword` | not set | Log in with AUTH PLAIN or LOGIN |
| `smtpverify` | `yes` | Check the server's certificate |

### Which port?

* **587 with `starttls`** is what most providers expect, and it is the default.
* **465 with `tls`** works too. Some hosting providers block it, so if Warden logs `Connection refused` or a timeout on 465, use 587.
* **25 with `none`** is for a mail server on the same machine or network. Many hosting providers block outgoing port 25. Warden won't send a password over a connection without TLS unless `smtpserver` is `localhost`.

### Certificates

With `smtpverify = yes`, the default, Warden checks that the certificate is valid for `smtpserver` and signed by a certificate authority the system trusts. Use the name on the certificate (`smtp.example.org`), not an IP address.

If your server has a self-signed certificate, you can set `smtpverify = no` at your own risk. Anyone who can intercept the connection can then read the password and the mail. Warden logs a warning about it at startup and on every reload.

### When something goes wrong

The log (and the log channel) has one line per mail:

```
Successfully delivered mail for alice (alice@example.net)
Unable to deliver mail for bob (bob@example.net), retrying in 1 minute: unable to connect to smtp.example.org:587: Connection refused
Error delivering mail for carol (carol@nowhere.invalid): the server rejected the recipient: 550 5.1.1 user unknown
```

* If the server can't be reached, doesn't answer within a minute, or replies with a temporary error (4xx), Warden tries again after 1, 5 and 15 minutes.
* A permanent error (5xx), such as a wrong password or an unknown recipient, is logged straight away with the server's reply.
* Retries are kept in memory, so mail still waiting is lost if Warden restarts.
* "Successfully delivered" means your SMTP server accepted the mail. It then delivers it to the recipient's provider and retries for days if needed. If that provider rejects it later, for example because your server's IP is on a blocklist, Warden never sees it. Your server sends a bounce mail to the `sendfrom` address instead, so make sure someone reads that mailbox (or forward it). This works the same with sendmail.
* If you break the SMTP settings and `/os RELOAD`, Warden keeps running, logs a warning, and fails each mail with the same message until you fix them.

## Where replies go

Replies go to `sendfrom` unless you set `replyto` in the `mail` block, which adds a Reply-To header to every mail, over SMTP and sendmail alike:

```
replyto = "MyNet Support <support@mynet.org>"
```

Bounces still go to `sendfrom`.

Use an address on the **same domain** as `sendfrom`, e.g. `support@mynet.org` when sending as `services@mynet.org`. Spam filters treat a Reply-To on another domain as phishing: on Stalwart (and rspamd) `SPOOF_REPLYTO` adds about 6 points, enough for Junk on its own, and if the Reply-To is also the recipient's own address `REPLYTO_EQ_TO_ADDR` adds 5 more. A registration confirmation sent through Gmail with a Reply-To on another domain scored 13.1 in a test; without it, 2.6.

## Using Gmail

Nothing needs installing on the server.

1. **Create an app password.** Gmail doesn't accept your normal password over SMTP. Turn on 2-step verification for the Google account, then create an app password ([video walkthrough](https://gist.github.com/user-attachments/assets/e98d4972-3d96-4b1b-8c77-483559af583c)). Google shows it only once, in groups of four with spaces in between. Write it down **without** the spaces.
2. **Fill in the `mail` block:**
   ```
   mail
   {
   	usemail = yes
   	sendfrom = "MyNet Services <user@gmail.com>"

   	smtpserver = "smtp.gmail.com"
   	smtpusername = "user@gmail.com"
   	smtppassword = "abcdefghijklmnop"
   }
   ```
   The defaults (`starttls` on port 587, certificate checking on) are right for Gmail.
3. **Reload or restart Warden**, then register a test nick or use `NickServ RESETPASS` and check the log for `Successfully delivered mail`.

Things to know:
* The address in `sendfrom` must be the Gmail address itself or an alias added to that account. Otherwise Gmail rewrites the From line.
* To get replies at another address, set up forwarding in Gmail (Settings → Forwarding and POP/IMAP) rather than `replyto`. A Reply-To on another domain than the Gmail address is scored as spoofing (see [Where replies go](#where-replies-go)).
* Gmail allows about 500 recipients a day on a personal account and 2000 on Google Workspace. Larger networks should use a provider made for sending (Mailgun, Brevo, Amazon SES, Postmark, ...) or their own mail server. The settings are the same apart from the server name and login.

## Keeping mail for registrations only

By default users can ask MemoServ to mail them each new memo (`MemoServ SET NOTIFY MAIL`, or `memo_mail` in `nickserv:defaults`). Anyone can then make Warden send mail by sending memos, which uses up a relay's daily limit. To stop that and keep mail for registration, password resets and expiry warnings, set in `memoserv.conf`:

```
module
{
	name = "memoserv"
	mail = no
}
```

`SET NOTIFY MAIL` then tells users memo mail is disabled. Their settings are kept, so `mail = yes` brings them back. If `nickserv:defaults` still has `memo_mail`, Warden logs a warning on start and reload.

## Sending through sendmail

Without `smtpserver`, Warden runs `sendmailpath` (default `/usr/sbin/sendmail -it`) for each mail, as Anope does. Postfix, Exim, OpenSMTPD and msmtp all provide a compatible command. For example, [this guide](https://gist.github.com/TehPeGaSuS/62b608da29fa76c993a412fc5894ff3a) sets up msmtp with Gmail for Anope; with Warden, the `smtpserver` settings above do the same without msmtp.

## Avoiding the spam folder

Whichever way you send, use a `sendfrom` address on a domain whose SPF, DKIM and DMARC records allow the server that actually sends the mail. With a provider's SMTP server that is usually already set up for addresses at that provider. Do this before you send any mail, because some providers put new senders on blocklists quickly.
