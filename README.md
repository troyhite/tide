<p align="center"><img src="docs/images/tide.png" width="84" alt="Tide"></p>

# Tide for Proxmox VE

**A private dashboard for your homelab, from desktop to phone.**

Check a node’s load, inspect a guest or review a proposed change without modifying Proxmox’s own interface. Tide runs on your network and talks to one Proxmox node over verified HTTPS.

[Start the walkthrough](docs/getting-started.md) · [LXC installation](docs/installation-lxc.md) · [Docker alternative](docs/installation-docker.md) · [Troubleshooting](docs/troubleshooting.md)

![Tide native sign-in on desktop and phone, shown with example settings](docs/images/overview.png)

## Is RC8 right for you?

This is a **private release candidate**. Use it for monitoring and previews, not as your only way to administer a server. Keep your normal Proxmox console available.

| You need | Check before installing |
|---|---|
| A place to run Tide | Proxmox VE 9 on amd64 with a Debian 13 template, or a dedicated Linux amd64 Docker host |
| Private HTTPS | A private DNS record, a trusted certificate for Tide, and the public CA certificate for your node |
| A safe sign-in | A dedicated read-only PAM or PVE account. Second-factor challenges are not supported. Never disable MFA to use Tide. |
| A management network | A fixed private IPv4 address for Tide and each approved device. No public tunnel, shared proxy or WAN forwarding. |

## Install in two stages

1. **On your computer**, verify the supplied `Tide-RC8-amd64.zip`, extract it, then open `setup.html`. The browser checks your entries and saves `config.json`. It never needs a password or a private key.
2. **On your server**, review the installation plan. For LXC, only typing the proposed container ID authorizes creation. The new container starts isolated. Finish TLS, networking and the firewall before starting Tide.

Use the packaged ZIP supplied by the maintainer, **not GitHub’s Code → Download ZIP**. A source archive is not an installer. [Follow the illustrated guide →](docs/getting-started.md)

## Field guide

- **Prepare:** [DNS and certificates](docs/dns-and-certificates.md) · [Account permissions](docs/proxmox-permissions.md)
- **Use:** [Phone setup](docs/mobile-setup.md) · [Common questions](docs/faq.md)
- **Maintain:** [Updates](docs/updating.md) · [Removal](docs/uninstalling.md) · [Support](SUPPORT.md)
- **Review:** [Changes and validation limits](CHANGELOG.md) · [Security](SECURITY.md)

Tide is an independent project, not affiliated with or endorsed by Proxmox Server Solutions GmbH. Proxmox is a trademark of its respective owner.
