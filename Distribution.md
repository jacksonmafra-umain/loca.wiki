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

That is expected, and it is why the README tells people to build Loca
themselves rather than offering a download.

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

## Why Loca is not distributed as a download

Loca binds privileged ports, installs a resolver entry, and asks you to trust a
certificate authority. Those are reasonable things for a local development tool
to do, and they are also exactly the things you should want to read the source
of before running.

Notarization would make the download convenient. It would not make it more
inspectable, and the source being public is what actually makes this safe to
run. So the requirement to build it yourself is a feature for as long as the
project stays small.
