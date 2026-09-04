# Architecture

```
LocaApp (SwiftUI, your session)         window + menu bar. Nothing privileged.
   | XPC, gated on a code-signing requirement
LocaHelper (launchd daemon, root)       the only privileged component
   |-- DNS responder on 127.0.0.1:53531 UDP and TCP, in-process
   |-- /etc/resolver/test               writes, backs up, removes
   \-- Caddy (bundled)                  supervised child, binds :80 and :443

launchd agents, one per project         not children of the app or the helper
   ~/Library/LaunchAgents/dev.loca.run.<slug>.plist   in gui/$UID
```

Three targets:

- **`LocaCore`** — a pure library holding every piece of logic worth testing:
  models, validation, Caddyfile and plist generation, the `lsof`, `launchctl`
  and Docker parsers, project detection, a DNS wire codec. It imports nothing
  but Foundation, which is what lets its 195 tests run anywhere without root, a
  Keychain prompt, or a Caddy binary.
- **`LocaHelper`** — the root daemon.
- **`LocaApp`** — the unsandboxed SwiftUI app.

There is no Xcode project. The bundle is assembled by the `Makefile`, which
keeps every step readable from a shell and leaves nothing in a binary project
file that cannot be reviewed in a diff.

## Why only one privileged component

Ports below 1024 need root on macOS, so Caddy runs under the helper. Everything
else — the GUI, the port inspector, your dev servers — runs as you. Killing your
own process needs no privilege, so the inspector does not escalate for it; a
process owned by another user is *reported* rather than escalated, because a
root daemon that will kill any pid on request is a worse thing to own than a
missing feature.

## The helper trusts nobody

Every connection is gated with `NSXPCConnection.setCodeSigningRequirement`,
public since macOS 13. That beats reading the audit token by hand: no private
API, and no window in which a pid could be reused between a check and the call
that trusts it.

The requirement is derived from the helper's **own** signature — "signed by
whoever signed me" — rather than hardcoded. That is the exact property wanted,
and the only form that lets a third party build this repository without editing
a team identifier into the source. It fails closed: an unsigned or ad-hoc build
establishes no team, so it refuses every client.

Two traps worth recording. The team identifier is the certificate's **OU**
field, *not* the value in parentheses in an `Apple Development: name (XXXXXXXXXX)`
common name — those differ, and the wrong one produces a requirement that
silently never matches. And because the setter reports nothing back, the
requirement string is compiled with `SecRequirementCreateWithString` at startup,
turning a typo into a log line rather than a daemon that refuses everyone for no
visible reason.

The helper also **never reads the user-writable `config.json`**. Configuration
arrives over XPC field by field and is validated — slug charset, port range,
absolute folder path with no traversal — before anything is generated. Nothing
in the XPC surface takes a path for root to read, and nothing takes a Caddyfile:
the helper generates its own. `Project.id` and the runner command never cross
the boundary at all, because the helper proxies domains and has no business
knowing either.

## DNS

`/etc/resolver/test` accepts a `port` directive, which is why the responder can
live on `127.0.0.1:53531` rather than binding 53. No privileged port, and no
second bundled binary.

The policy is four lines: `A` answers `127.0.0.1`, `AAAA` answers `::1`, and
anything else is an **empty `NOERROR`** — never `NXDOMAIN`, because a negative
answer would let the resolver fall through to the next nameserver and resolve
the name somewhere else entirely.

Any name under the TLD resolves. That is what makes wildcard subdomains free:
whether a domain is *served* is the proxy's business, not the resolver's.

Both UDP and TCP are served, because a resolver falls back to TCP whenever an
answer would be truncated or a query is retried — and a UDP-only responder fails
in exactly the cases that are hardest to diagnose.

A malformed packet is logged and dropped. This is a root daemon that any local
process can send bytes to, so a parse failure has to cost one datagram and
nothing more.

### Two mistakes that looked like success

Worth writing down, because both produced logs that read correctly:

1. **`requiredLocalEndpoint` does not bind an `NWListener`'s port.** Set on its
   own, the listener came up on an ephemeral port while every log line still
   printed 53531 — the port that had been *asked for*. The port goes to the
   initializer, and the log prints `listener.port`.
2. **A UDP reply must finish sending before the flow is cancelled.**
   `send(completion: .idempotent)` is asynchronous; cancelling straight after
   drops the datagram. The listener reported ready, `dig +tcp` answered
   perfectly, and plain UDP queries timed out.

## Proxy

Caddy 2.11.4, pinned by version and by SHA-256, downloaded by `make
vendor-caddy` and not committed. The tarball is checksummed on download and
deleted afterwards, so an unexpected binary is refused before it can be signed
into the bundle rather than after. Caddy arrives unsigned, and an unsigned
Mach-O inside a signed bundle invalidates the outer signature, so it is signed
during bundling.

One site block per enabled domain, addressed as `slug.test, *.slug.test` so the
apex and the wildcard share a certificate:

```
projeto1.test, *.projeto1.test {
	tls internal
	reverse_proxy 127.0.0.1:2020

	handle_errors {
		respond "Loca: projeto1.test is registered, but nothing is listening on 127.0.0.1:2020." {err.status_code}
	}
}
```

Generated output is deterministic — enabled projects only, in slug order —
because this string is diffed across reloads, and an unstable generator would
make every reload look like a change.

Domain changes are applied as a **config load on the admin API**, never a
restart, so open connections survive: enabling one domain must not interrupt a
download on another. A rejection carries Caddy's own error body, since a generic
"reload failed" leaves the user nowhere to look.

`start` probes 80 and 443 first and refuses with the name and pid of whoever
holds them, because Caddy's own bind error names nothing. An unexpected exit
restarts with exponential backoff capped at 30 seconds, and the backoff resets
only after a launch actually succeeds — resetting on the attempt would make a
permanently broken binary retry every second forever.

## Certificate trust

Trust goes in **your** keychain, not the System one. Two failures forced this,
in sequence, and it is the better design:

1. **The helper cannot install trust.** Writing System keychain trust settings
   calls `SecTrustSettingsSetTrustSettings`, which needs an authorization no
   daemon can obtain even as root — *"the authorization was denied since no user
   interaction was possible"*. Same reason `caddy trust` fails inside a
   LaunchDaemon: it shells out to `sudo` with no terminal.
2. **The app cannot write the System keychain.** That needs root —
   *"SecCertificateAddToKeychain: Write permissions error"*.

Your own login keychain is writable by you and its trust settings are honoured
for TLS. So the helper *exports* the root certificate — public by definition,
and its private key never leaves root-only storage — and the app installs and
evaluates the trust in your session, where macOS shows the prompt it always
shows for this.

It also scopes the decision correctly. A trusted root is real power: whoever
holds its private key can mint a certificate for any name a browser will accept.
Trusting it for one user is the smaller claim, and the right size for a
development tool.

Consequence: the helper can no more *observe* user-domain trust than set it, so
diagnostics report `caRootIssued` and leave the verdict to the app. And the app
*evaluates* the certificate rather than looking it up, which is the difference
between "installed once" and "trusted right now" — trust revoked by hand in
Keychain Access is noticed.

## Runners

One `launchd` agent per project in `gui/$UID` — not children of the app or the
helper. An agent there gets the graphical session, the login environment, and
your Keychain; a root daemon has none of the three. It is also what makes
`RunAtLoad` mean *your* login.

`ProgramArguments` is `/bin/zsh -lc "<command>"`, because a login shell is the
only thing that resolves nvm and `PATH`.

Stop is `bootout`, which tears down the whole process group. That is the
difference between stopping a server and leaving an orphan holding the port —
killing the parent alone routinely leaves a child listening, and the next start
then fails for a reason that looks unrelated.

### Crash-loop detection cannot watch the pid

The first version did, and it was wrong in a way only a real loop reveals: a
crash loop spends most of its time *between* relaunches, so a three-second poll
usually lands while there is no pid at all. A nil reading cleared the last-seen
pid, and the next relaunch then failed the "different from last time" test — the
loop would never have been detected.

It watches `launchctl`'s monotonic `runs` counter instead. The rules for
interpreting a change live in `RestartTracker` where they are tested: the first
observation infers nothing (a service that ran forty times before the app opened
is not evidence of a loop *now*), a jump larger than one records every relaunch
it implies, and a falling count is a deliberate restart rather than a crash.

## Port inspector

`lsof +c 0 -nP -iTCP -sTCP:LISTEN`, polled every 2 seconds **while the tab is
visible** and not at all otherwise. That is not an optimization — it is the
difference between an idle app and one that spawns `lsof` forever.

`+c 0` is not optional. Without it `lsof` truncates the COMMAND column to nine
characters, `com.docker.backend` arrives as `com.docke`, and every container row
goes unrecognized. Because that flag also makes the column width vary with the
longest process name on the machine, no parsing may depend on column positions.

Docker resolution goes through `GET /containers/json` on
`/var/run/docker.sock`, written by hand because Foundation has no unix-socket
transport. Every failure path returns an empty list: a machine without Docker is
the normal case, not an error worth showing.

Without it, every published container port reads as `com.docker.backend` against
one shared pid — which answers nothing. The question a user actually has is
*which* of their containers is holding 5432.

## Data model

```swift
struct Project: Codable, Identifiable {
  let id: UUID
  var slug: String        // "projeto1" -> projeto1.test
  var folder: URL
  var port: Int
  var enabled: Bool       // domain active in the proxy
  var runner: Runner?     // nil means you start the server yourself
}

struct Runner: Codable {
  var command: String     // "pnpm dev"
  var autoStart: Bool     // RunAtLoad
  var keepAlive: Bool     // restart on crash
}
```

Stored at `~/Library/Application Support/dev.loca/config.json`, written
atomically — temporary file plus rename — and carrying a `version` field. A file
written by a newer build is refused rather than misread, so a downgrade cannot
quietly drop fields it does not understand.

The folder is stored as a plain path rather than a `file://` URL so the config
stays readable for anyone who opens it.

Derived state — pid, port occupancy, run status, health — is **never
persisted**. It is recomputed by polling, so a stale file can never disagree with
reality.

## Mutations

Every change follows one order: validate, save, then push the enabled set to the
helper. A failed push rolls the in-memory change back *and* restores the file,
because a list that shows a domain as enabled when the proxy is not serving it
is worse than an error.

A config that cannot be read is reported and left strictly alone. Starting empty
and saving over it would destroy someone's registrations to work around a
problem they can probably fix themselves.

The saved list is pushed again on every launch, since the proxy holds no state
across a reboot.

## Theme

Five colours — `#2E2E40`, `#F2490C`, `#F2A488`, `#F21313`, `#F2F2F2` — with
semantic roles. Every surface, text level, and state colour is derived from them,
and views ask for a role rather than a hex value, so a palette change is one
edit.

Each role resolves per appearance through `NSColor`'s dynamic provider, so the
window follows the system. Two of the five swap jobs between schemes: `#2E2E40`
is the ground in dark and the text in light, `#F2F2F2` the reverse. The accent
is nudged darker in light mode — same hue, but `#F2490C` alone does not carry
enough contrast to read as text on a near-white card. Resolving through
`NSColor` is what lets the roles stay static constants; reading
`@Environment(\.colorScheme)` would push the choice into every view that draws.

`#F21313` is reserved for danger and never used as decoration. If it appears,
something is wrong or about to be destroyed.
