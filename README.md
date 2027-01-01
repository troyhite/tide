<p align="center"><img src="docs/images/tide.png" width="84" alt="Tide"></p>

**New in RC9:** [Smart HTTPS](docs/dns-and-certificates.md) can create a unique local authority and certificate inside a new LXC. No domain or public port is required. Compare the public certificate fingerprint at the trusted console before granting device trust.

# Tide for Proxmox VE

[Download RC9](https://github.com/troyhite/tide/releases/tag/rc9) · [Android setup: Samsung Galaxy, Pixel and other phones](docs/mobile-setup.md#android)

**A private dashboard for your homelab, from desktop to phone.**

Check a node’s load, inspect a guest or review a proposed change without modifying Proxmox’s own interface. Tide runs on your network and talks to one Proxmox node over verified HTTPS.

[Start the walkthrough](docs/getting-started.md) · [LXC installation](docs/installation-lxc.md) · [Docker alternative](docs/installation-docker.md) · [Troubleshooting](docs/troubleshooting.md)

![Tide native sign-in on desktop and phone, shown with example settings](docs/images/overview.png)

## Is RC9 right for you?

This is a **private release candidate**. Use it for monitoring and previews, not as your only way to administer a server. Keep your normal Proxmox console available.

| You need | Check before installing |
|---|---|
| A place to run Tide | Proxmox VE 9 on amd64 with a Debian 13 template, or a dedicated Linux amd64 Docker host |
| Private HTTPS | Choose automatic local HTTPS in LXC with a fixed private IP, or supply your own certificates. DNS is optional for IP mode. |
| A safe sign-in | A dedicated read-only PAM or PVE account. Second-factor challenges are not supported. Never disable MFA to use Tide. |
| A management network | A fixed private IPv4 address for Tide and each approved device. No public tunnel, shared proxy or WAN forwarding. |

## Install in two stages

1. **On your computer**, verify the supplied `Tide-RC9-amd64.zip`, extract it, then open `setup.html`. The browser checks your entries and saves `config.json`. It never needs a password or a private key.
2. **On your server**, review the plan. Type the proposed container ID to authorize creation. The new guest starts isolated. Verify the local root on each device, configure the firewall and attach the network before starting Tide.

Use the packaged ZIP supplied by the maintainer, **not GitHub’s Code → Download ZIP**. A source archive is not an installer. [Follow the illustrated guide →](docs/getting-started.md)

## Field guide

- **Prepare:** [DNS and certificates](docs/dns-and-certificates.md) · [Account permissions](docs/proxmox-permissions.md)
- **Use:** [Phone setup](docs/mobile-setup.md) · [Common questions](docs/faq.md)
- **Maintain:** [Updates](docs/updating.md) · [Removal](docs/uninstalling.md) · [Support](SUPPORT.md)
- **Review:** [Changes and validation limits](CHANGELOG.md) · [Security](SECURITY.md)

Tide is an independent project, not affiliated with or endorsed by Proxmox Server Solutions GmbH. Proxmox is a trademark of its respective owner.
