# Troubleshooting

Start here:

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --diagnostics
```

```
caRootIssued: 1
caddyRunning: 1
dnsListening: 1
dnsPort: 53531
helperBuild: LocaHelper core 1
helperVersion: 2
port443Owner: caddy (pid 81898)
port80Owner: caddy (pid 81898)
resolverExists: 1
resolverManagedByLoca: 1
```

`port80Owner` and `port443Owner` appear only when something holds those ports.
If they name anything other than `caddy`, that is your problem — see below.

---

## "registered, but nothing is listening"

```
Loca: projeto1.test is registered, but nothing is listening on 127.0.0.1:2020.
```

Not an error. The domain resolves, the certificate is trusted, and the proxy is
working — there is just no server on the port yet. Start the project's server,
or press **Start** if it has a runner.

This page exists because a bare 502 tells you nothing about which of the three
layers failed.

## Something else is on port 80 or 443

Another Caddy, nginx, Herd, Valet, or a container publishing 443. The helper
refuses to start Caddy and names the process and pid rather than failing with a
bind error that explains nothing.

```sh
sudo lsof -nP -iTCP:443 -sTCP:LISTEN
```

Stop the other process, then reapply your domains — reopening the app is enough.

The design document is blunt about why this is called out so loudly: a silent
failure here costs an afternoon.

## Certificate warnings in the browser

**Firefox always, until configured.** Firefox keeps its own trust store and
ignores the macOS keychain. Set `security.enterprise_roots.enabled` to `true` in
`about:config`.

**Everywhere else** means trust is missing or was revoked. The Setup pane
*evaluates* the certificate rather than just checking whether it is installed,
so it will say so honestly — press **Trust** or **Re-trust** there.

Trust can go missing after `make uninstall` and reinstall, because the old
authority is deleted with Caddy's storage and a new one is generated. That is
expected; re-trust once.

## The runner will not start

**A project in `~/Downloads`, `~/Documents`, `~/Desktop`, or iCloud Drive.**
macOS guards those, and a `launchd` agent has nowhere to show a consent prompt,
so it never gets access. Look for this in the log:

```
shell-init: error retrieving current directory: getcwd:
cannot access parent directories: Operation not permitted
```

Move the project somewhere else, or grant the permission by hand. Loca warns
about this when you add such a folder.

**A command that needs something a login shell does not provide.** The command
runs as `/bin/zsh -lc "<command>"`, so anything your `.zshrc`/`.zprofile` sets up
is available — but a tool installed only in an interactive session's `PATH`, or
a `.env` your shell does not source, is not. The log says what failed.

## A command that keeps crashing

launchd relaunches a failing command about every ten seconds, indefinitely — its
throttle is pacing, not protection. Loca marks the project **unstable** after
three relaunches inside a minute and offers the one action that ends it: stop it
and turn restarting off.

The log below the banner says why it is failing. Fix the command, then press
**Start**, which clears the unstable flag.

## The helper says "version mismatch"

An app update changed the XPC protocol and the previous daemon is still loaded.
launchd keeps it alive under `KeepAlive`, so it has to be booted out explicitly:

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --unregister-helper
/Applications/Loca.app/Contents/MacOS/LocaApp --register-helper
```

The handshake exists so that this reads as "reinstall the helper" rather than as
an inexplicable XPC failure.

## The helper says "requires approval"

macOS recorded it but you have not enabled it yet. **System Settings › General ›
Login Items**, then press **Check again**.

## The helper says "unreachable" or "not registered"

Check what `SMAppService` is actually looking at:

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --bundle-info
```

```
bundlePath: /Applications/Loca.app
bundleIdentifier: dev.loca
LaunchDaemons: ["dev.loca.helper.plist"]
status: enabled
```

If `LaunchDaemons` is empty the bundle was assembled wrong — rebuild with
`make app`. If the app is not in `/Applications`, move it there:
`SMAppService` will not register a root daemon from a user-writable folder.

On macOS 26, `notFound` covers three different conditions — plist missing, plist
invalid, and item not yet registered — which is exactly why this flag prints the
directory listing.

## `.test` names do not resolve

```sh
scutil --dns | grep -A3 'domain.*test'      # should show 127.0.0.1 and port 53531
dig @127.0.0.1 -p 53531 anything.test       # should answer 127.0.0.1
```

If `scutil` shows nothing, the resolver file is missing: `--install-resolver`.

If `scutil` looks right but `dig` times out, the responder is not running — check
`dnsListening` in `--diagnostics`, and `/var/log/dev.loca.helper.log` for the
listener's own report of which port it bound.

## Your existing `/etc/hosts` entries

Loca detects `.local` entries during setup, lists them, and then leaves them
completely alone. `/etc/hosts` is shared with everything else on the machine,
and silently rewriting it is not something this app should do.

Worth knowing why `.test` is used instead: `.local` collides with mDNS and
Bonjour, and gives you no HTTPS. `.dev` is a real gTLD with preloaded HSTS, so
browsers refuse plain HTTP on it. `.test` is reserved by RFC 6761 and can never
resolve publicly.

## Reading the logs

| Log | What is in it |
| --- | --- |
| `/var/log/dev.loca.helper.log` | the helper: XPC, the DNS listener, Caddy's output |
| `~/Library/Logs/dev.loca/<slug>.log` | one project's server, stdout and stderr |

The helper log is also where Caddy's own certificate and reload messages land,
which is the place to look when a domain will not serve.
