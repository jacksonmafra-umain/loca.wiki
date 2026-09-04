# Command line

Every setup and troubleshooting step is available without the UI. The flags live
on the app binary because `SMAppService` only registers a daemon when called
from inside the signed bundle — so registration has to go through this
executable anyway, and once it does, making the rest scriptable is free.

```sh
LOCA=/Applications/Loca.app/Contents/MacOS/LocaApp
```

## Helper

| Flag | Does |
| --- | --- |
| `--register-helper` | registers the privileged helper, and opens Login Items if approval is needed |
| `--unregister-helper` | removes it |
| `--helper-status` | `not registered` / `requires approval in Login Items` / `enabled` |
| `--bundle-info` | which bundle `SMAppService` is looking at, and what is in its `LaunchDaemons` |
| `--diagnostics` | helper version and build, DNS state, resolver state, who holds 80 and 443, Caddy state |

## Resolver

| Flag | Does |
| --- | --- |
| `--install-resolver` | writes `/etc/resolver/test`, reporting any backup it had to make |
| `--remove-resolver` | removes it, and restores the most recent backup if there is one |

## Certificates

| Flag | Does |
| --- | --- |
| `--trust-ca` | trusts Caddy's local authority in your keychain; no-op if already trusted |

## Domains

| Flag | Does |
| --- | --- |
| `--apply-domains slug:port[,slug:port…]` | pushes a domain set to the proxy directly |

`--apply-domains` bypasses the saved config, so it is a way to test the proxy
without touching your project list — and a way to accidentally drop domains
that *are* in your list, since it replaces the whole set rather than adding to
it. Pass every domain you want served.

```sh
$LOCA --apply-domains projeto1:2020,projeto2:2021
serving https://projeto1.test -> 127.0.0.1:2020
serving https://projeto2.test -> 127.0.0.1:2021
```

## Runners

These look the project up in the saved config, so a runner started from a shell
uses exactly the command and folder the UI would.

| Flag | Does |
| --- | --- |
| `--start-runner <slug>` | writes the agent plist and bootstraps it |
| `--stop-runner <slug>` | `bootout`, which tears down the whole process group |
| `--runner-status <slug>` | run state, pid, last exit status, and launch count |

```sh
$LOCA --runner-status projeto1
running, pid 33019
runs: 1
```

## Inspector

| Flag | Does |
| --- | --- |
| `--inspect` | the port table, with Docker containers resolved to their names |

```sh
$LOCA --inspect
docker socket: available
published container ports: 7

PORT   OWNER                          DETAIL                    DOMAIN
2020   Python                         —                         projeto1.test
3000   atalaia-atalaia-1              atalaia-atalaia → 3000    —
54622  supabase_db_atalaia            public.ecr.aws/supabase/p —
```

## Uninstall

| Flag | Does |
| --- | --- |
| `--uninstall` | reverses everything Loca installed — see [Uninstalling](Uninstalling) |

`make uninstall` calls this, preferring the copy in `/Applications`.

## Notes

- These run before the window opens and exit without showing it, so they are
  safe in scripts and safe to run while the app is already open.
- Anything that talks to the helper needs the helper registered and approved
  first. The error says so rather than hanging.
- There is deliberately **no** flag that signals an arbitrary pid. The
  inspector can stop a process, but a command-line switch that kills any pid on
  request is not something worth shipping to make testing convenient.
