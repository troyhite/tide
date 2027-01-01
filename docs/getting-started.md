# Set up Tide in your browser

**The browser prepares your settings. The server does the installation.** You can walk through the entire form on your own computer without connecting to Proxmox. If you stop at the review screen, nothing has been installed.

## Before opening the ZIP

Obtain `Tide-RC8-amd64.zip` and ask the maintainer for its SHA-256 digest through a separate trusted channel. Compare all 64 characters. On Windows, open PowerShell in the download folder:

```powershell
Get-FileHash .\Tide-RC8-amd64.zip -Algorithm SHA256
```

On Linux use `sha256sum Tide-RC8-amd64.zip`. On macOS use `shasum -a 256 Tide-RC8-amd64.zip`. Stop if the values differ or you cannot independently verify them. Do not run a script from an unverified archive.

Extract the entire ZIP into a new folder. Open `setup.html` in a normal browser on a trusted computer. Keep `START.md` nearby. Do not open the page inside the ZIP viewer.

## 1 · Choose one installation path

Choose **Proxmox VE 9 container** for a dedicated guest, or **Docker** if you already operate a dedicated Linux Docker host. Only confirm the prerequisites you can meet. If you need help, start with [DNS and certificates](dns-and-certificates.md).

![Prerequisite checks and installation choices](images/01-start.png)

## 2 · Name the gateway

Enter the private DNS name **without** `https://`, a port or a trailing slash. Use a reserved private address for the new LXC, not your Proxmox node’s address. For Docker, use an address already assigned to its dedicated host. The examples below are illustrative; use your own network values.

![Example gateway name and private address](images/02-gateway.png)

## 3 · Identify the Proxmox node

The **node certificate name** must appear in the certificate presented by Proxmox on port 8006. It is not the name you gave Tide. In Proxmox, select your node and open **System → Certificates**. Check the DNS names listed in the active certificate’s Subject Alternative Names. Enter the node’s management IP separately.

![Separate node certificate name and management IP](images/03-node.png)

## 4 · Include your own device

Enter the management computer first. Add your phone’s Wi-Fi IPv4 address if you want mobile access. Reserve both addresses so they do not move to a different device. Do not add a whole subnet. This list does not configure your router or replace your firewall.

![Two individual device addresses, not a network range](images/04-devices.png)

## 5 · Review and save

Check that the addresses for Tide and Proxmox are different. Confirm the device you are using is listed. Use **Edit** to correct a value before saving. The download is named `config.json`. It contains private network details; keep it out of Git and support requests.

![Review of the settings before saving](images/05-review.png)

## 6 · Move to the server

Check your Downloads folder. If the browser appended a number, keep the correct file and name it `config.json`. Do not combine two sets of settings. The wizard has not yet changed a server, issued a certificate or opened a port.

![Final checklist for the Proxmox path](images/06-finish.png)

**Continue with one guide:** [Install on Proxmox](installation-lxc.md) or [Install with Docker](installation-docker.md). Do not run the Proxmox installer on Docker.

## What success looks like

After completing the server guide, open your private HTTPS address from an approved device. With no active session you should see Tide’s sign-in form, not a browser certificate warning or the stock Proxmox interface. After signing in, confirm a known guest and its current state against Proxmox. Sign out before testing an unapproved device. See [Phone setup](mobile-setup.md) to save the app to your Home Screen.

![Tide sign-in at desktop and phone widths](images/overview.png)
