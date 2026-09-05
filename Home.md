# Loca

Local HTTPS domains for macOS. The [README](https://github.com/jacksonmafra-umain/loca) covers getting started in a page; everything longer lives here.

## Pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | Requirements, building, signing, the three first-run steps |
| [Adding domains](Adding-domains) | What the detector reads, and what it does with it |
| [Public tunnels](Public-tunnels) | Sharing a domain or a port with cloudflared or ngrok |
| [Troubleshooting](Troubleshooting) | Every failure mode, with the symptom you would actually see |
| [Command line](Command-line) | Every flag on the app binary |
| [Architecture](Architecture) | How it works, and why it is built this way |
| [Distribution](Distribution) | Packaging the disk image, and what notarization would take |
| [Uninstalling](Uninstalling) | What gets removed, in what order, and what is deliberately left |

## In one paragraph

`.test` is reserved by RFC 6761 and can never resolve publicly. A resolver entry sends every `.test` lookup to a DNS responder on `127.0.0.1:53531` that answers everything with loopback — which is why subdomains work at any depth without
being registered.
A bundled Caddy holds ports 80 and 443, reverse-proxies each domain to its port, and issues certificates from a local authority. 
One `launchd` agent per project runs your dev server in your login session, so it gets your `PATH`, your nvm, and your Keychain.

Only one component runs as root: a helper daemon that binds the two privileged ports and owns the resolver file. 
The GUI, the port inspector, and your servers all run as you.

---

Built by [Jackson Mafra](https://github.com/jacksonmafra-umain). MIT licensed.
