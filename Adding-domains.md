# Adding domains

Drop a folder onto the Domains pane, or press **Add a domain**. Loca reads the
folder and proposes a slug, a port, and a start command, then lets you correct
any of them.

## What the detector reads

In this order. The first hit wins per field, and every file that contributed is
listed in the sheet.

| It reads | For |
| --- | --- |
| `.env`, `.env.local` | a `PORT=` line |
| `package.json` | `scripts.dev`, else `scripts.start` |
| the same script | a `--port`, `--port=`, or `-p` flag inside it |
| the lockfile | whether to say `pnpm`, `yarn`, `bun run`, or `npm run` |
| `vite.config.*` | `server.port`, else Vite's default of 5173 |
| `next.config.*` | Next's default of 3000 |
| `docker-compose.yml`, `compose.yml` | the first published port, and `docker compose up` |

The order encodes what is actually authoritative. A port in `.env` beats one
baked into a dev script, because `.env` is what the process reads at startup. A
port in a script beats a framework default, because someone wrote it on purpose.

A commented-out `PORT` is skipped — a port deliberately turned off is not the
one to propose. Quotes and spaces around the value are tolerated.

The JavaScript configs are scanned as text rather than parsed: the value can sit
behind a variable, a spread, or an environment lookup, and a text scan that is
sometimes wrong is better than a parser that is often wrong. Which is
acceptable precisely because of the next part.

## The cross-check

The sheet asks the machine whether anything is already listening on the proposed
port:

> Port 2020 is already in use by node (pid 4711), which matches this project.

or

> Nothing is listening on port 2020 yet.

A guess the machine agrees with is worth far more than a guess presented as
fact. Neither answer blocks you — a project whose server is not running yet is
perfectly normal.

## Slugs

The slug becomes the leftmost label of the domain, so it is held to what a
resolver accepts: lowercase, digits, and hyphens, at most 63 characters.

Loca derives one from the folder name — lowercased, diacritics folded, runs of
anything else collapsed to a single hyphen — and appends `-2`, `-3`, … if that
name is taken. `São Paulo` becomes `sao-paulo`. `My_App` becomes `my-app`.

Invalid input is refused with the reason rather than silently rewritten, so you
always know what you are getting.

## Subdomains

Registering `projeto1` gives you both:

```
https://projeto1.test
https://*.projeto1.test      any depth: api.staging.projeto1.test works
```

They share one certificate and one site block. Nothing extra to configure, and
nothing to register per subdomain — the resolver answers for the whole TLD, and
whether a domain is *served* is the proxy's business.

## The runner

Optional. Leave it off and you start the server yourself; Loca only proxies the
port.

Turned on, Loca writes a `launchd` agent and runs your command through a login
shell — `/bin/zsh -lc "<command>"` — which is what resolves nvm and your `PATH`.
A GUI-spawned process inherits neither.

Two switches:

- **Start at login** maps to `RunAtLoad`. It means *your* login, not the
  machine's boot, because the agent lives in `gui/$UID`.
- **Restart if it crashes** maps to `KeepAlive: {SuccessfulExit: false}` —
  relaunch on a failure, never on a clean exit. Otherwise launchd would fight
  you every time you stopped the server on purpose.

### One limitation worth knowing before you choose a folder

macOS guards `~/Downloads`, `~/Documents`, `~/Desktop`, and iCloud Drive. A
`launchd` agent has no window to show a consent prompt in, so it is never asked
and never granted — it cannot even resolve its own working directory there:

```
shell-init: error retrieving current directory: getcwd:
cannot access parent directories: Operation not permitted
```

Loca warns you when you add such a folder, and warns rather than refuses: if you
have granted the permission by hand, or your server never touches the
filesystem, you are entitled to carry on. But a project in `~/Downloads` is the
one case where the runner may simply not work.

## Two projects on one port

Allowed, and flagged. Only one process can actually be listening, so the others
show the no-upstream page. Loca does not refuse it because pointing two domains
at one port can be deliberate — a rename in progress, or an alias you are
testing.

## Enabling and disabling

The toggle on each row adds or removes that domain's site block and reloads
Caddy's configuration. It is a config load, not a restart, so open connections
survive: disabling one domain does not interrupt a download on another.

A disabled domain still resolves — DNS answers for the whole TLD — it just is
not served, so the connection is refused rather than proxied.
