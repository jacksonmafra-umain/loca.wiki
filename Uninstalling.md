# Uninstalling

```sh
make uninstall
```

Or directly:

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --uninstall
```

```
removed runner agent dev.loca.run.projeto1
removed runner agent dev.loca.run.projeto2
removed certificate trust
removed the resolver entry and the helper's state
unregistered dev.loca.helper

Left in place, deliberately:
  ~/Library/Application Support/dev.loca/config.json  (your domains)
  ~/Library/Logs/dev.loca  (runner logs)
  your project folders, untouched
```

Then drag `/Applications/Loca.app` to the Trash.

## The order is not arbitrary

1. **Runner agents first.** One left loaded keeps a server running with nothing
   remaining to stop it.
2. **Certificate trust next, from the app's own session.** It lives in your
   keychain, and only you can remove it — the same reason the helper could not
   install it.
3. **The helper's state** — the resolver entry and
   `/Library/Application Support/dev.loca`, which is where Caddy's internal
   authority and certificates live.
4. **The daemon last**, because every step above needs it alive.

Every step is attempted even after an earlier one fails, and each is reported. A
half-removed install is worse than a fully removed one with a complaint
attached.

## What survives, and why

| Kept | Why |
| --- | --- |
| `config.json` | Somebody uninstalling to fix a problem should not lose the record of what they had registered |
| `~/Library/Logs/dev.loca/` | The logs are usually the reason for uninstalling |
| Your project folders | Never touched, at any point, by anything |
| A pre-existing `/etc/resolver/test` | Restored from the backup Loca made when it first ran |
| Your hand-written `/etc/hosts` entries | Loca warns about them once and never writes to that file |

To start completely clean, remove the two Loca-owned paths yourself:

```sh
rm -rf ~/Library/Application\ Support/dev.loca
rm -rf ~/Library/Logs/dev.loca
```

## Verifying

```sh
ls /etc/resolver/                          # no "test" file
scutil --dns | grep 'domain   : test'      # no matches
security dump-trust-settings               # no "Caddy Local Authority"
ls "/Library/Application Support/dev.loca" # No such file or directory
ls ~/Library/LaunchAgents/dev.loca.run.*   # no matches
LocaApp --helper-status                    # not registered
```

`security dump-trust-settings` should still list anything unrelated you had
trusted — the uninstall removes Loca's authority and nothing else.

## Reinstalling afterwards

Follow [Installing](Installing#first-run) again. The certificate step asks for
your password once more: the old authority was deleted along with Caddy's
storage, so a new one is generated and needs trusting on its own terms.
