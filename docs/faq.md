# Frequently asked questions

## About Tide

### What is Tide?

Tide is a simpler web dashboard for a Proxmox VE server, with layouts for both desktop and phone. It runs as a small private gateway in front of your Proxmox host. You sign in with a Proxmox account, and Tide shows information from Proxmox in its own interface.

### Is this a finished product?

No. RC8 (`0.1.0~rc8`) is a private release candidate for friends who agreed to test it. It has automated tests, but it has **not** been tested end-to-end on every kind of hardware, network, browser, or phone. Expect rough edges, and keep your normal Proxmox access.

### Does Tide change my Proxmox server?

The installer creates one small container. Apart from that, Tide doesn't install or edit any files on Proxmox, doesn't change the Proxmox web interface, and doesn't change host security settings. You add the container's network card yourself. If you remove Tide, Proxmox is exactly as it was. See [Uninstalling](uninstalling.md).

### Can Tide change my virtual machines or containers?

The app doesn't offer changes. Screens such as "plan a restore" or "add a disk" are previews that save nothing. However, Tide is **not a server-side write blocker**. What actually protects your server is using a **read-only** Proxmox account. See [Proxmox permissions](proxmox-permissions.md).

### Does Tide send anything to the Internet?

No. There's no update check, no telemetry, and no external service. Tide only talks to your devices and your Proxmox host. The LXC setup in this guide doesn't even give the container a route to the Internet.

### Where are my passwords stored?

Tide doesn't store them. You sign in with your Proxmox account, and the browser keeps the Proxmox sign-in session. `config.json` contains names and addresses only.

## Access and security

### Can I use Tide away from home?

Not in this release. Tide works only for devices on your home network with fixed addresses on its `Allow` list. **Never** forward a port to Tide, put it on a public address, or put it behind a public tunnel or reverse proxy. Remote access through a VPN isn't supported either: it changes the addresses Tide sees, and it hasn't been tested.

### Why can't I sign in with two-factor authentication?

RC8 doesn't support two-factor authentication. Create a separate read-only account without it (for example `tide@pve`). **Don't** turn off two-factor authentication on your existing accounts. See [Proxmox permissions](proxmox-permissions.md#two-factor-authentication-mfa).

### Can I sign in as root?

Please don't. Use a dedicated account with the `PVEAuditor` role.

### Which accounts work?

Accounts in the **PVE** (Proxmox VE authentication server) and **PAM** (Linux) realms. LDAP, Active Directory, OpenID Connect, and API tokens don't work on Tide's sign-in page.

### How many devices can use Tide?

Up to 64 individual IP addresses can be on the `Allow` list. Address ranges (such as `192.168.1.0/24`) aren't accepted, on purpose.

### Why do I have to set up my own certificates?

So that your browser can check that it's really talking to your Tide, and so that no private key ever leaves your control. Tide never creates or installs certificates by itself. [DNS names and certificates](dns-and-certificates.md) shows a step-by-step way to do it.

### Why must I use an exact name like `tide.home.arpa`?

Tide only answers to the one name on its certificate. This protects against some browser-based attacks. Opening Tide by IP address shows a certificate warning and `Wrong host`.

## Installation

### Should I use the LXC container or Docker?

Use the [LXC container](installation-lxc.md) unless you have a good reason not to. It's the main supported method, and the installer does most of the work. [Docker](installation-docker.md) is an alternative for an existing Linux amd64 Docker host. Don't use both for the same setup.

### What do I need?

For the LXC container: Proxmox VE 9 on amd64, Python 3.12 or newer on the host (included with Proxmox VE 9), the Debian 13 standard template, and ZFS or standard `local-lvm` storage with some free space. For Docker: a Linux amd64 host with Docker Engine and Compose v2 (not Docker Desktop).

### Does Tide work on a Raspberry Pi or other ARM computer?

No. RC8 is built only for amd64 (64-bit Intel or AMD).

### Does it work with Proxmox VE 8?

The installer requires Proxmox VE 9. Other versions aren't supported or tested.

### Why doesn't the installer set up the network, certificates, and firewall for me?

These are the steps where a mistake could expose your server. Leaving them to you means you see and approve each one. The container is created with no network card, so it's isolated until you're ready.

### Why doesn't Tide start after a reboot?

That's intentional for this test release. You can turn on automatic start if you want it. See [step 11 of the LXC guide](installation-lxc.md#step-11-optional-start-automatically-after-a-reboot). For Docker, start it by hand when you need it.

### Why port 443 and not 8443?

From RC8, Tide uses the standard HTTPS port, so the address is simply `https://tide.home.arpa/app/`. Port 8443 is no longer used. Tide still connects to Proxmox on port 8006 as before. If you're coming from RC7, see [Updating](updating.md#what-changes-in-rc8).

### Can I run Tide on the Proxmox host directly?

No. Always run it in its own dedicated container or on a dedicated Docker host. Never run Tide commands such as `tide update` on the Proxmox host itself.

## Using Tide

### Some screens are empty. Is something broken?

Probably not. The read-only account can't see everything. Don't give it more permissions to fill the screens in.

### Can I open a shell or console from Tide?

Not in this release. Use the Proxmox web interface for consoles and shells.

### I have a cluster. Does Tide work?

Tide connects to one Proxmox node. It shows what that node reports, which normally includes the cluster. If that node is offline, Tide can't reach Proxmox. Multi-node setups haven't been tested widely.

### Can I use Tide on my phone?

Yes, on your home Wi-Fi. See [Mobile setup](mobile-setup.md).

## Maintenance

### How do I update?

See [Updating](updating.md). You'll need both the new package and the one you have installed now, each with a SHA-256 value you received separately.

### What do I back up?

Back up the whole `/etc/tide` folder, including `config.json`, `fullchain.pem`, `key.pem`, and `upstream-ca.pem`, and keep it somewhere private. `tide backup` saves settings only, not certificates or keys.

### How do I renew certificates?

By hand. `tide check` warns you 30 days before a certificate expires. See [Renewing certificates](dns-and-certificates.md#renewing-certificates).

### Something went wrong. What now?

Stop Tide and use Proxmox directly. Nothing in Proxmox depends on Tide. Then see [Troubleshooting](troubleshooting.md).
