# Installing

## Requirements

- macOS 14 or later
- Xcode 26 or later, for the Swift 6 toolchain
- A code-signing identity

Any Apple Development certificate works. List what you have:

```sh
security find-identity -v -p codesigning
```

The build picks the first one it finds. To choose another:

```sh
make app SIGN_ID="Apple Development: you (XXXXXXXXXX)"
```

`make identity` prints the one that will be used.

## Why you build it yourself

Loca is **not notarized**. It is signed with a local development certificate and
the source is public, which means you build it. That is deliberate:
notarization is weeks of work that is not the product, and a tool that binds
privileged ports and installs a certificate authority is one you should be able
to read before you run.

## Build

```sh
make vendor-caddy     # downloads Caddy 2.11.4 and verifies its SHA-256
make test             # 195 tests, no root and no Caddy needed
make app              # assembles and signs build/Loca.app
make install          # copies it to /Applications and launches it
```

`vendor-caddy` pins both the version and the checksum, so your build is
byte-identical to anyone else's. A download whose hash does not match is refused
and deleted rather than used.

The app has to live in `/Applications`. `SMAppService` will not register a root
daemon from a folder you can write to without authenticating — which is the
right rule, since the alternative is a root daemon anyone can replace.

## First run

Three steps, once. Each is a button in the app's Setup pane and also a shell
command, whichever you prefer.

### 1. Install the privileged helper

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --register-helper
```

macOS records it, then asks you to enable it in **System Settings › General ›
Login Items**. It will not start until you do, and until then the status reads
`requires approval in Login Items`.

Worth knowing: `register()` reports an error on that normal not-yet-approved
path, because launchd refuses to bootstrap a job it is not allowed to run yet.
Loca checks the status afterwards rather than trusting the error, so a working
install does not look like a failure.

### 2. Point `.test` at Loca

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --install-resolver
```

This writes `/etc/resolver/test`:

```
# managed by Loca (dev.loca)
nameserver 127.0.0.1
port 53531
```

The `port` directive is why the DNS responder can live on an unprivileged port
instead of binding 53.

If you already have an `/etc/resolver/test` that Loca did not write, it is
copied to `test.loca-backup-<timestamp>` first and the path reported. Nothing is
overwritten — the marker comment in the first line is how Loca tells its own
file from yours.

Confirm macOS picked it up:

```sh
scutil --dns | grep -A3 'domain.*test'
dscacheutil -q host -a name anything.projeto1.test
```

### 3. Trust the certificate authority

```sh
/Applications/Loca.app/Contents/MacOS/LocaApp --trust-ca
```

macOS asks for your password. Add a domain **before** this step — the authority
does not exist until Caddy has issued its first certificate.

Trust goes in **your** keychain, not the System one, so it applies to your user
account rather than the whole machine. That is both the smaller claim and the
only one that works: a daemon cannot obtain the authorization to write System
keychain trust settings, and you cannot write that keychain without root. See
[Architecture](Architecture#certificate-trust) for the detail.

## Firefox needs one more setting

Firefox does not use the macOS keychain. Until you set this, `.test` sites show
a certificate warning in Firefox while working everywhere else:

1. Open `about:config`
2. Set `security.enterprise_roots.enabled` to `true`

## Updating

Rebuild, reinstall, and reload the helper:

```sh
make app
ditto build/Loca.app /Applications/Loca.app
/Applications/Loca.app/Contents/MacOS/LocaApp --unregister-helper
/Applications/Loca.app/Contents/MacOS/LocaApp --register-helper
```

launchd keeps the old helper binary alive under `KeepAlive`, so the unregister
and register pair is what actually loads the new one. The register can fail
transiently straight after the unregister; run it again.
