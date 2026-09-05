# Installing

Two ways in: download the disk image, or build it. The download is quicker and
costs you one command that weakens a macOS check; building costs a toolchain
and nothing else.

## Downloading a release

The latest disk image is on the
[Releases page](https://github.com/jacksonmafra-umain/loca/releases/latest).
Open it and drag Loca to Applications — it has to end up there, because
`SMAppService` will not register a root daemon from a folder you can write to
without authenticating.

macOS will then refuse to open it, usually saying Loca "is damaged". It is not.
The build is signed with an Apple Development certificate, which is valid on
the machine that made it and meaningless everywhere else, and there is no
notarization ticket to make up the difference. Clear the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/Loca.app
```

Know what that costs: macOS stops checking that app's signature, so you are
trusting the download rather than Apple's chain. Check the image's SHA-256
against the one in the release notes before you do it, or build from source
instead.

The image is arm64 only. On an Intel Mac, build it.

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

## Why building is still the recommendation

Loca is **not notarized**. A tool that binds privileged ports and installs a
certificate authority is one you should be able to read before you run, and
building it is how the source stops being something you take on faith. It also
skips the quarantine step entirely, since a build signed on your own machine is
one macOS already trusts there.

## Build

```sh
make vendor-caddy     # downloads Caddy 2.11.4 and verifies its SHA-256
make test             # 261 tests, no root and no Caddy needed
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
