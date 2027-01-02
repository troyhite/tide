# Set up Tide in your browser

**The browser prepares your settings. The server does the installation.** You can walk through the entire form on your own computer without connecting to Proxmox. If you stop at the review screen, nothing has been installed.

## Before opening the ZIP

Obtain `Tide-RC10-amd64.zip` and ask the maintainer for its SHA-256 digest through a separate trusted channel. Compare all 64 characters. On Windows, open PowerShell in the download folder:

```powershell
Get-FileHash .\Tide-RC10-amd64.zip -Algorithm SHA256
```

On Linux use `sha256sum Tide-RC10-amd64.zip`. On macOS use `shasum -a 256 Tide-RC10-amd64.zip`. Stop if the values differ or you cannot independently verify them. Do not run a script from an unverified archive.

The release may also include `Tide-RC10-verification.zip` (a one-time QA key and signature for the optional check in `START.md`) and `Tide-RC10-Handbook.pdf` (these guides for printing). The signature proves only that the ZIP is unchanged, not who made it. The independently received digest is still required.

Extract the entire ZIP into a new folder. Open `setup.html` in a normal browser on a trusted computer. Keep `START.md` nearby. Do not open the page inside the ZIP viewer.

## 1 · Choose one installation path

Choose **Proxmox VE 9 container** for a dedicated guest, or **Docker** if you already operate a dedicated Linux Docker host. Only confirm the prerequisites you can meet. If you need help, start with [DNS and certificates](dns-and-certificates.md).

![Prerequisite checks and installation choices](images/01-start.png)

## 2 · Name the gateway

For the simplest LXC setup select **automatic local HTTPS** and **private IP**. Reserve a fixed address for Tide. It must differ from the Proxmox node and client addresses. No DNS entry is required for this option. For named HTTPS, enter the private name without a scheme or port. Docker requires an existing address on its dedicated host and externally supplied certificates.

![Example gateway name and private address](images/02-gateway.png)

## 3 · Identify the Proxmox node

For the default Proxmox certificate on the same node, leave automatic detection on and enter its management IP. For Docker or custom certificates, enter the explicit DNS name from **Node → System → Certificates → Subject Alternative Names**. This identity is for TLS verification, not your Tide address.

![Separate node certificate name and management IP](images/03-node.png)

## 4 · Include your own device

Enter the management computer first. Add your phone’s Wi-Fi IPv4 address if you want mobile access. Reserve both addresses so they do not move to a different device. Do not add a whole subnet. This list does not configure your router or replace your firewall.

![Two individual device addresses, not a network range](images/04-devices.png)

## 5 · Review and save

Check that the addresses for Tide and Proxmox are different. Confirm the device you are using is listed. Use **Edit** to correct a value before saving. The download is named `config.json`. It contains private network details; keep it out of Git and support requests.

![Review of the settings before saving](images/05-review.png)

## 6 · Move to the server

Keep one download named `config.json` beside the verified installer. The browser has not changed a server. Follow the checklist for your chosen method; use the actual proposed container ID, never the example. Before opening Tide by QR, [verify the public root](dns-and-certificates.md#local-https-without-dns) on each device if using local HTTPS.

![Final checklist for the Proxmox path](images/06-finish.png)

### Trust your gateway once per device

For local HTTPS, compare all 64 SHA-256 digits of `tide-root.cer` with `tide local-ca status` in the container console. Trust only the matching public certificate. A trusted root can affect other connections on your device. Never transfer the signing key. The QR code opens the address only; it cannot install trust.

![Verifying the certificate and installing trust on your devices](images/07-trust.png)

Choose your device in the checklist. See [Android setup](mobile-setup.md#android) for Samsung and Pixel menus. The selection changes instructions only, not your configuration.

**Continue with one guide:** [Install on Proxmox](installation-lxc.md) or [Install with Docker](installation-docker.md). Do not run the Proxmox installer on Docker.

## What success looks like

After completing the server guide, open your private HTTPS address from an approved device. With no active session you should see Tide’s sign-in form, not a browser certificate warning or the stock Proxmox interface. After signing in, confirm a known guest and its current state against Proxmox. With the default read-only account, RC10's [guest actions](proxmox-permissions.md#optional-guest-actions-rc10) are refused by Proxmox; that is expected. Sign out before testing an unapproved device. See [Phone setup](mobile-setup.md) to save the app to your Home Screen.

![Tide sign-in at desktop and phone widths](images/overview.png)
