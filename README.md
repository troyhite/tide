<p align="center"><img src="docs/images/tide.png" width="84" alt="Tide"></p>

**New in RC10:** [guest actions](docs/proxmox-permissions.md#optional-guest-actions-rc10) for QEMU VMs and LXC containers. Start, shut down, reboot or force stop a guest. While it is **stopped**, grow an existing disk by 1–16 GiB or disconnect or reconnect an existing network link. Type the guest ID to confirm. The recommended account stays read-only until you grant specific permissions. Tested offline only. [Smart HTTPS](docs/dns-and-certificates.md) from RC9 is unchanged.

# Tide for Proxmox VE

[Download RC10](https://github.com/troyhite/tide/releases/tag/rc10) · [Android setup: Samsung Galaxy, Pixel and other phones](docs/mobile-setup.md#android)

**A private dashboard for your homelab, from desktop to phone.**

Check a node’s load, inspect a guest, review a proposed change or, with a deliberately scoped account, power-cycle a disposable guest, without modifying Proxmox’s own interface. Tide runs on your network and talks to one Proxmox node over verified HTTPS.

[Start the walkthrough](docs/getting-started.md) · [LXC installation](docs/installation-lxc.md) · [Docker alternative](docs/installation-docker.md) · [Troubleshooting](docs/troubleshooting.md)

![Tide native sign-in on desktop and phone, shown with example settings](docs/images/overview.png)

## Is RC10 right for you?

This is a **private release candidate**. Use it for monitoring, previews and, optionally, limited actions on disposable guests, not as your only way to administer a server. Keep your normal Proxmox console available.

| You need | Check before installing |
|---|---|
| A place to run Tide | Proxmox VE 9 on amd64 with a Debian 13 template, or a dedicated Linux amd64 Docker host |
| Private HTTPS | Choose automatic local HTTPS in LXC with a fixed private IP, or supply your own certificates. DNS is optional for IP mode. |
| A safe sign-in | A dedicated PAM or PVE account with `PVEAuditor`. For guest actions, add only the [scoped privileges](docs/proxmox-permissions.md#optional-guest-actions-rc10) on disposable guests, never an administrator role. Second-factor challenges are not supported. Never disable MFA to use Tide. |
| A management network | A fixed private IPv4 address for Tide and each approved device. No public tunnel, shared proxy or WAN forwarding. |

## Install in two stages

1. **On your computer**, verify the supplied `Tide-RC10-amd64.zip` (optionally with `Tide-RC10-verification.zip`), extract it, then open `setup.html`. `Tide-RC10-Handbook.pdf` is the printable installation and recovery handbook. The browser checks your entries and saves `config.json`. It never needs a password or a private key.
2. **On your server**, review the plan. Type the proposed container ID to authorize creation. The new guest starts isolated. Verify the local root on each device, configure the firewall and attach the network before starting Tide.

Use the packaged ZIP supplied by the maintainer, **not GitHub’s Code → Download ZIP**. A source archive is not an installer. [Follow the illustrated guide →](docs/getting-started.md)

## Field guide

- **Prepare:** [DNS and certificates](docs/dns-and-certificates.md) · [Account permissions](docs/proxmox-permissions.md)
- **Use:** [Phone setup](docs/mobile-setup.md) · [Common questions](docs/faq.md)
- **Maintain:** [Updates](docs/updating.md) · [Removal](docs/uninstalling.md) · [Support](SUPPORT.md)
- **Review:** [Changes and validation limits](CHANGELOG.md) · [Security](SECURITY.md)

Tide is an independent project, not affiliated with or endorsed by Proxmox Server Solutions GmbH. Proxmox is a trademark of its respective owner.
