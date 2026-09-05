# Public tunnels

A switch that gives one domain — or one listening port — an address anyone on
the internet can reach. Loca does not run the tunnel itself; it drives
**cloudflared** or **ngrok**, whichever you have.

## Before you turn it on

The address reaches `http://127.0.0.1:<port>` on this machine. Everything that
port serves is public for as long as the switch is on: routes with no
authentication, debug endpoints, an admin panel that trusts localhost, the
directory listing of whatever you pointed it at.

Loca asks before opening one, and the wording says which port it is about to
publish. There is no way to turn it on by accident.

## Installing a provider

Neither program is bundled. ngrok's licence does not allow redistributing it,
and cloudflared would add about fifty megabytes to a nineteen megabyte disk
image for something most projects never turn on.

```sh
brew install cloudflared     # no account needed
brew install ngrok           # needs a free account
```

Loca looks on your `PATH` and then in `/opt/homebrew/bin` and
`/usr/local/bin` — an app launched from Finder inherits launchd's `PATH`, which
contains none of the places a developer installs things.

| | cloudflared | ngrok |
| --- | --- | --- |
| Account | none | required |
| Address | random `*.trycloudflare.com`, new each time | random `*.ngrok-free.app`, or a reserved one on a paid plan |
| Extras | — | request inspector on `127.0.0.1:4040` |

ngrok refuses to start until an authtoken is stored:

```sh
ngrok config add-authtoken <token>
```

The token is on [dashboard.ngrok.com](https://dashboard.ngrok.com). Loca shows
this line in the card when ngrok is the selected provider, and shows ngrok's
own refusal verbatim if you try without one.

## Opening one

**From a domain.** Select it, find the TUNNEL card under the mapping, pick a
provider if both are installed, and flip the switch. The address appears in the
card, with buttons to copy it or open it.

**From a port.** In the Port Inspector, right-click any listening port and
choose *Share port N publicly…*. If that port belongs to a registered domain,
the tunnel uses that domain's chosen provider, so the two views never disagree.

Either way the menu bar item shows a `◉` next to the domain, and can copy the
address or close the tunnel.

## The Host header

The tunnel points at the port, not at Caddy, so requests arrive with the
provider's hostname — `something.trycloudflare.com` — in `Host`, not
`projeto1.test`.

Most servers do not care. The ones that do:

- Django's `ALLOWED_HOSTS`
- Rails' `config.hosts`
- Vite's `server.allowedHosts`
- anything routing by vhost, including a second Caddy or nginx

Add the address the card shows, or allow the provider's whole domain while you
are testing.

Going through Caddy instead would fix the header and break something worse: the
provider would have to accept a certificate issued by a local authority it has
never heard of, and the flag for that is the flag that stops it checking
certificates at all.

## What is not remembered

Whether a tunnel is open is never written down. `config.json` records only
which provider a project prefers.

That is deliberate. A tunnel is a hole between your machine and the internet,
and the one property worth guaranteeing is that it closes: quitting Loca sends
each provider `SIGTERM`, waits, and kills anything still running. Nothing
reopens a tunnel on the next launch, and nothing opens one at login.

## When it fails

The card shows the provider's own message rather than a summary of it. Common
ones:

| Message | Meaning |
| --- | --- |
| `authentication failed: … ERR_NGROK_4018` | ngrok has no authtoken yet. |
| `cloudflared did not produce a URL within 45 seconds` | Usually no route to the internet, or a proxy in the way. |
| `cloudflared exited and the tunnel is closed` | The provider stopped on its own; the address is dead. |

A tunnel that ends by itself is reported as failed, whatever its exit status —
the address it handed out no longer reaches anything, and a row still showing it
would be a lie.

## Uninstalling

Nothing to undo. Loca stores no tunnel state, and the providers are yours:

```sh
brew uninstall cloudflared ngrok
```
