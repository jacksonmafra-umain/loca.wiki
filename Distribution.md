# Distribution

Loca is built from source and signed with whatever certificate the building
machine has. What that certificate is decides who can run the result.

## Two kinds of certificate

| Certificate | Runs on | Needs |
| --- | --- | --- |
| **Apple Development** | only Macs that trust it — in practice, the one that built it | a free Apple ID |
| **Developer ID Application** | any Mac, once notarized | a paid Apple Developer Program membership |

Check which you have:

```sh
make signing-report
```

```
identity:      Apple Development: Jackson Mafra (…)
distribution:  NOT possible — no 'Developer ID Application' certificate.
```

A Development-signed build is not broken; it is simply not for handing out.
Gatekeeper says so plainly:

```sh
spctl --assess --type exec --verbose=2 build/Loca.app
# build/Loca.app: rejected
```

That is expected. A disk image is published anyway, because a tester who
cannot build Swift still deserves a way to try it — the section below says
exactly what they will hit and what it costs them to get past it.

## Packaging

Works with either certificate:

```sh
make dmg        # build/Loca-<version>.dmg
make release    # vendor-caddy, check, then dmg
```

The DMG carries the app beside a shortcut to `/Applications`, the conventional
drag-to-install layout. Here it is not decoration: `SMAppService` refuses to
register a root daemon from a folder you can write to without authenticating,
so Loca genuinely has to end up in `/Applications`.

A DMG built with a Development certificate is fine for moving between your own
Macs. Anyone else gets a Gatekeeper refusal.

## Notarizing

Notarization is Apple checking a signed build and issuing a ticket, so a Mac
that has never seen it opens it without a warning. It needs three things:

1. A **Developer ID Application** certificate.
2. `notarytool` credentials stored once in the keychain:

   ```sh
   xcrun notarytool store-credentials loca-notary \
     --apple-id you@example.com \
     --team-id TEAMID \
     --password <app-specific-password>
   ```

   The password is an [app-specific password](https://support.apple.com/en-us/102654),
   not your Apple ID password.

3. Then:

   ```sh
   make notarize
   ```

   which submits, waits, staples the ticket to the DMG, and validates it.

`make notarize` checks both prerequisites first and refuses with the reason
rather than submitting something Apple would reject:

```
error: notarization needs a 'Developer ID Application' certificate.
       This machine has none, so Apple would reject the submission.
```

Override the profile name with `NOTARY_PROFILE=…` if you store credentials
under a different one.

## What is deliberately missing

**Auto-update.** Sparkle is the usual answer, and it is not here on purpose.

An updater is a channel that replaces the binary on someone's machine, which
makes its feed signing key roughly as sensitive as the code-signing certificate
itself. It only earns that risk once there is notarized distribution to update
*from* — until then it would be an unused dependency with a security surface
attached, shipped on the chance it might matter later.

The moment a Developer ID certificate exists and `make notarize` produces
something worth handing out, that trade changes and Sparkle becomes worth
adding. Not before.

## Handing the DMG to a tester

Each release attaches `Loca-<version>.dmg` to the
[Releases page](https://github.com/jacksonmafra-umain/loca/releases). It is
signed, not notarized, so this is what a tester actually goes through:

1. They download the image, open it, and drag Loca to Applications.
2. macOS refuses to open it — usually with "Loca is damaged and can't be
   opened", which is Gatekeeper's wording for *this signature means nothing to
   me*, not a corrupted download.
3. They clear the quarantine flag:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Loca.app
   ```

Step 3 is the whole cost of not being notarized, and it is not a small ask: it
tells macOS to stop checking that app's signature, so the tester is trusting
the download instead of Apple's chain. Publish the image's SHA-256 next to it
so that trust has something to rest on:

```sh
shasum -a 256 build/Loca-<version>.dmg
```

Say all of this in the release notes rather than letting someone meet it cold.
A build that opens with no ceremony needs a Developer ID certificate and
`make notarize`, and until then honesty is the substitute.

The image is arm64 only, because `swift build` targets the host architecture.
An Intel Mac has to build from source.

## Why building from source stays the recommendation

Loca binds privileged ports, installs a resolver entry, and asks you to trust a
certificate authority. Those are reasonable things for a local development tool
to do, and they are also exactly the things you should want to read the source
of before running.

Notarization would make the download convenient. It would not make it more
inspectable, and the source being public is what actually makes this safe to
run. The download is there for people evaluating Loca; building it is still the
right way to run it.
