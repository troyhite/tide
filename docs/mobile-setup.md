# Set up Tide on your phone

Tide has a touch-friendly layout for phones and smaller tablets. This guide gets your phone to open Tide safely and add it to your home screen.

This guide assumes Tide is already installed and working on a computer. If it isn't, start with the [LXC](installation-lxc.md) or [Docker](installation-docker.md) installation.

> **Release candidate.** Phone use has been checked in automated browser tests, not on every real phone, browser, and operating system version. Menu names below vary between versions.

## What has to be true for your phone

| Requirement | Why |
| --- | --- |
| The phone is on your **home Wi-Fi** | Tide is only for your private network. It doesn't work over mobile data. |
| The phone always has the **same IP address**, for example `192.168.1.32` | Tide only lets in addresses on its `Allow` list. |
| The phone can reach the configured address | IP mode needs no DNS. Named mode needs a private DNS record. |
| The phone trusts the HTTPS issuer | Use a verified local root or a certificate already trusted by the device. |

## Step 1: Give your phone a fixed address

1. On your **router**, create a DHCP reservation (sometimes called a *static lease*) that always gives your phone `192.168.1.32`. Menu names vary by router.
2. On the **phone**, make sure it keeps the same private Wi-Fi address on your home network:
   - **iPhone/iPad:** **Settings → Wi-Fi → (i) next to your network → Private Wi-Fi Address.** Choose **Fixed** (not **Rotating**). You can also turn it off for this network only.
   - **Android:** **Settings → Network & internet → Internet → gear icon next to your network → Privacy.** Choose the per-network randomized MAC (not a non-persistent or per-connection option), or use the device MAC.
3. Turn Wi-Fi off and on, then check the phone's IP address in the same Wi-Fi details screen. It must be `192.168.1.32`.
4. Make sure `192.168.1.32` is in `Allow` in `config.json` and in your firewall rules.

If the phone's address ever changes, Tide shows `Forbidden` or doesn't load at all. That's Tide working as designed.

## Step 2: Trust your home certificate authority

If using local HTTPS, verify `tide-root.cer` against `tide local-ca status` on the guest console. See [device trust](dns-and-certificates.md#local-https-without-dns). Transfer only the verified public file directly. For manual private PKI, use your own verified public root instead. Skip this step for an already trusted issuer. Never install a profile from a warning page or an unexpected sender.

### Android

Use a personal phone on the allowed Wi-Fi network. For Local HTTPS, compare all 64 SHA-256 digits on a trusted computer with the container console, then transfer the verified public file directly by USB. Do not install a root if you cannot verify the file or do not accept the trust risk. A compromised signing key could let someone impersonate sites.

1. Select your phone in the wizard. Common paths (names vary by version):
   - **Samsung Galaxy:** Settings → Security and privacy → More security settings → Install from device storage → CA certificate.
   - **Pixel / stock Android:** Settings → Security & privacy → More security & privacy → Encryption & credentials → Install a certificate → CA certificate.
   - **Other Android:** search Settings for **CA certificate** or **Install a certificate**.
2. Choose **CA certificate**, not Wi-Fi or VPN. Read the system trust warning. Confirm your screen lock only if you accept the risk and select the verified public certificate. If a managed device blocks installation, stop.
3. Look under **Trusted credentials → User** in the same profile as Chrome. Some apps ignore user roots. Open the exact `/app/` address in Chrome and stop if it warns. Only then use **⋮ → Add to Home screen**. The QR code carries the address only.

![Pixel instructions in the offline wizard](images/08-pixel.png)

### iPhone and iPad

1. Open the file. iOS says **Profile Downloaded**.
2. Go to **Settings → General → VPN & Device Management**, tap the downloaded profile, and tap **Install**.
3. Go to **Settings → General → About → Certificate Trust Settings** and turn on full trust for the verified root you just installed.

Step 3 is easy to miss. Without it, Safari still shows a warning.

## Step 3: Check that the name works

Open the phone's browser and go to:

```text
https://192.168.1.20/app/
```

For a DNS-based installation use your configured name instead. You can scan the QR on the final wizard screen after trust is established. Check the destination before opening. For named mode only, if the page does not load:

- **Android "Private DNS":** If this is set to a provider hostname, the phone may skip your home DNS and fail to find `tide.home.arpa`. Set it to **Automatic** or **Off** while you're on your home Wi-Fi, or add the name to a DNS server that the phone does use.
- **iCloud Private Relay, VPN apps, and ad-blocking DNS apps** can also bypass your home DNS or hide the phone's real address. Pause them for your home network if Tide doesn't load.

See [Troubleshooting](troubleshooting.md) for specific messages.

## Step 4: Sign in

Sign in with the read-only account (`tide`, realm **Proxmox VE authentication server**). See [Proxmox permissions](proxmox-permissions.md). Accounts with two-factor authentication can't sign in.

Don't let the phone's password manager save the Tide password on a shared or family device.

## Step 5: Add Tide to your home screen

- **iPhone/iPad (Safari):** Tap **Share**, then **Add to Home Screen**, then **Add**.
- **Android (Chrome):** Tap **⋮**, then **Add to Home screen** or **Install app**.

The icon opens Tide full screen, like an app. It's still the same private web page. It works only on your home Wi-Fi and stores no data for offline use.

**You may have to sign in again from the home-screen icon.** On some phones a home-screen web app keeps its own separate sign-in, apart from the browser.

## Moving from RC7

Remove any stale bookmark and reopen the exact HTTPS address without `:8443` before adding the new icon.

1. Delete the old Tide icon from your home screen.
2. Open the new address in the browser, sign in, and add it to the home screen again.
3. Delete any old bookmarks that contain `:8443`.

## Good habits

- Lock your phone with a passcode. Anyone holding your unlocked, signed-in phone can see your Proxmox information.
- Sign out in Tide when you lend the phone to someone.
- If you lose the phone, change the dedicated Proxmox account password (see [Proxmox permissions](proxmox-permissions.md#changing-the-password-or-removing-the-account)), remove the phone's address from `Allow` and the firewall, and release its DHCP reservation.

## Known limitations

- Tide works only on your home network, with a fixed phone address. It doesn't work over mobile data, and using a VPN for remote access isn't supported in this release.
- Phone layouts have been checked in automated tests on common screen sizes only. Sign-in and zoom haven't been confirmed on every real iPhone or Android device.
- The node shell and the guest consoles aren't available.
- The app clears what's on screen when you switch away from it, so finish reading before changing apps.