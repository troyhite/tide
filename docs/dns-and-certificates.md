# DNS names and certificates

Use HTTPS at exactly one private IP or DNS name. The Proxmox certificate protects a separate connection: it is never a substitute for the gateway certificate.

## Smart HTTPS · choose one route

| Route | Use it when | What you do |
| --- | --- | --- |
| Automatic local HTTPS · guided LXC | You have a fixed private IP, no domain and control your client devices | Verify and trust one public root per device. No internet or DNS required for issuance. |
| Let's Encrypt · Cloudflare | You own a registered domain and want normal browser trust | Use the separate certificate host below. Deploy each renewed pair privately. |
| Bring your own | You already have a certificate or private PKI | Supply the chain and matching unencrypted key yourself. |

**The browser never signs certificates or requests keys.** In the guided LXC flow the installer consumes `HTTPS` and resolves `NodeDNS: auto` before provisioning. The live gateway uses five settings, not the extra installer fields. Never copy an LXC planning file directly into a running gateway. Docker and the optional loopback wizard need an explicit node certificate name.

### Local HTTPS without DNS

Reserve the container address first, for example `192.168.1.20`. In IP mode `Host` must equal `Listen`. The exact address becomes `https://192.168.1.20/app/`. If you choose a private name instead, add a private A record and always use that name. Do not switch between the two. Changing the chosen identity requires a new matching certificate and configuration.

For a standard Proxmox installation choose automatic detection on the node being installed. The installer must authenticate the certificate on port 8006 against the local cluster authority and node identity. If it fails, stop. Check the node IP and certificate. For a custom Proxmox certificate use its explicit DNS name and supply its independently verified public CA when the installer requests it. Never copy the node signing key or turn off upstream verification.

After installation, **on the Proxmox host**, replace `CTID` with the actual number from the plan. Work in a private folder with no existing export:

```sh
pct exec CTID -- tide local-ca status
pct pull CTID /etc/tide/tide-root.cer tide-root.cer
sha256sum tide-root.cer
```

Only `tide-root.cer` is for clients. Transfer it over an already trusted channel, such as authenticated file transfer from your administrator workstation. Compare **all 64 hexadecimal digits** of its file SHA-256 with the fingerprint on the trusted guest console. Ignore letter case and separators. On Windows use `Get-FileHash .\tide-root.cer -Algorithm SHA256`; on macOS use `shasum -a 256 tide-root.cer`. For a phone, verify on your computer before a direct trusted transfer to the intended device. If you cannot verify the source, stop. The QR code contains only the app URL. It neither delivers nor authenticates a certificate.

> **Trust decision:** A trusted root can authorize other sites, not just Tide. Only use this route on devices you administer and if you trust the guest administrator. The unique signing key stays in `/var/lib/tide-ca` in the guest, outside the web service credentials. A guest root compromise or stolen backup can compromise that trust. Never share this directory, reuse the root elsewhere or send it for support. If compromised, remove trust on every client immediately and rebuild with a new authority.

- **Windows:** double-click the verified `.cer` → Install Certificate → Current User → Place all certificates in the following store → Trusted Root Certification Authorities. Review the prompt before accepting.
- **macOS:** import the verified file into your login keychain. In Keychain Access open the certificate, expand Trust and trust it for SSL. Authenticate the change.
- **iPhone or iPad:** open the verified file, install the downloaded profile under Settings → General → VPN & Device Management. Then enable the matching root under General → About → Certificate Trust Settings.
- **Android:** Samsung Galaxy: Settings → Security and privacy → More security settings → Install from device storage → CA certificate. Pixel: Settings → Security & privacy → More security & privacy → Encryption & credentials → Install a certificate → CA certificate. Labels vary; search Settings for **CA certificate**. Install only the verified public root on a personal device. Stop if policy blocks it or Chrome shows a TLS warning.
- **Debian or Ubuntu:** convert the verified DER file with `openssl x509 -inform DER -in tide-root.cer -out tide-root.crt`, then as root `install -m 0644 tide-root.crt /usr/local/share/ca-certificates/tide-root.crt` and `update-ca-certificates`. Check browser-specific trust stores separately.

### Local renewal and recovery

After a successful first start, open **Updates & recovery** for the running gateway expiry. In the **guest** run `tide check` for gateway and upstream TLS and `tide local-ca status` for local identity. The gateway leaf lasts 90 days. In the final 30 days `tide local-ca renew` rotates the leaf; if it prints `RENEWED`, run `tide check`, then `systemctl restart tide` and verify the new expiry. `UNCHANGED` needs no restart.

Optional unattended leaf renewal is **off by default**. If you accept a short interruption on rotation, in the guest run `systemctl enable --now tide-renew.timer`, then `systemctl list-timers tide-renew.timer`. It checks daily and only restarts a running Tide after rotation. Inspect `journalctl -u tide-renew.service` for errors. Stop it with `systemctl disable --now tide-renew.timer`. It never renews the root, Proxmox or external certificates. A failed restart requires manual inspection; compare the served expiry with the on-disk certificate.

Before recovery, disable the timer. Protect `/etc/tide` and `/var/lib/tide-ca` together in an encrypted offline backup; `tide backup` saves settings only. Restore only to the same trusted identity, verify the fingerprint and run `tide check` before restart. For lost or expiring roots, plan a fresh installation and verified re-enrollment before expiry. Retire the old trust on all clients. Never overwrite an existing CA to clear an error.

### Optional Let's Encrypt via Cloudflare DNS-01

On a **separate trusted Debian certificate host**, not the hypervisor or isolated Tide guest, install `certbot` and `python3-certbot-dns-cloudflare` via your OS package manager. Check its renewal timer policy first. Use one new subdomain you control, with private DNS mapping it to Tide. No public A record or inbound port is needed. Public TXT challenges and public certificate transparency records disclose the name. The host needs DNS and outbound HTTPS.

As root, prepare `/root/tide-cloudflare.ini` with mode 0600 in a private editor. Use the plugin's `dns_cloudflare_api_token` setting with a Cloudflare token restricted to DNS editing for that zone only. Never place it in the wizard, command line, container, ZIP or chat. Copy `acme_dns.py` from the [independently verified RC10 ZIP](getting-started.md#before-opening-the-zip) to the certificate host and run it from that folder. It uses the fixed file path above. Replace the example domain. The first command is a staging test that creates temporary public DNS records. Only after it succeeds, run the second command with `--issue` for a real certificate.

```sh
python3 acme_dns.py tide.example.org
python3 acme_dns.py tide.example.org --issue
```

Confirm the test first. Only issue after it succeeds. Follow Certbot's account prompts. Confirm the resulting paths with `certbot certificates`. Transfer the contents of `fullchain.pem` and `privkey.pem` securely as `fullchain.pem` and `key.pem` to the manual certificate installation step. Do not copy the Cloudflare credential. Use `certbot renew --cert-name tide.example.org --dry-run` to test renewal and check the host's own Certbot timer. Renewal on that host does **not** deploy to Tide. Repeat the secure transfer, check and restart after every renewal. No live issuance or DNS provider access was used to test this release.

## Manual certificate reference

The OpenSSL example below uses a DNS name. For a private IP instead, use your fixed IP in the server certificate request and replace the DNS extension with `subjectAltName = IP:192.168.1.20` using your actual address. Use `openssl verify -CAfile tide-home-ca.pem -verify_ip 192.168.1.20 fullchain.pem` to check it. This is not a Let's Encrypt option.

The following steps are for custom installations. Skip Part 1 for IP mode. Skip Part 2 when the installer has verified and transferred the upstream CA. Skip Part 3 if you already have a certificate, use local HTTPS or chose Certbot. For IP mode, apply the substitution above.

## The three files Tide needs

| File | What it is | Secret? |
| --- | --- | --- |
| `fullchain.pem` | Tide's certificate for `tide.home.arpa`, followed by any intermediate certificates. | No |
| `key.pem` | The private key that matches `fullchain.pem`. It must not have a passphrase. | **Yes** |
| `upstream-ca.pem` | The **public** certificate of the authority that signed your **Proxmox** certificate. Tide uses it to check that it's really talking to your Proxmox host. | No |

All three go in `/etc/tide`, next to `config.json`. Never share `key.pem`, and never copy any private key from Proxmox.

## Part 1: The DNS name

### Choose a name

Use a name under **`home.arpa`**. This suffix is reserved for home networks, so it will never clash with a real Internet domain. This guide uses:

- `tide.home.arpa` for Tide
- `pve.home.arpa` for the Proxmox host

Rules for the Tide name:

- Use lowercase letters, numbers, and hyphens, with at least one dot.
- Use a **new name just for Tide**. Don't reuse the Proxmox host's name, and don't share the name with another service.
- The name must match `Host` in `config.json` and the certificate exactly.

### Add the DNS record

Add an **A record** on your home DNS, usually in your router or a local DNS server (menu names vary):

```text
tide.home.arpa   A   192.168.1.20
```

Don't add this name to any public DNS provider.

**Your computer:** Check that the name resolves:

```sh
nslookup tide.home.arpa
```

It should return `192.168.1.20`. If your computer or phone uses a "secure DNS" or "private DNS" service, it might bypass your home DNS and fail to find the name. See [Troubleshooting](troubleshooting.md#the-name-doesnt-resolve).

> **Quick test without DNS (one computer only).** You can add `192.168.1.20 tide.home.arpa` to the hosts file of one computer (`/etc/hosts` on Linux and macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows). This doesn't help phones. A real DNS record is better.

## Part 2: The Proxmox side (`upstream-ca.pem`)

Tide connects to your Proxmox host by IP address (`NodeIP`, for example `192.168.1.10`, port 8006). It then checks that the Proxmox certificate is valid for the name in `NodeDNS` (for example `pve.home.arpa`) and that the certificate is signed by the authority in `upstream-ca.pem`.

### Find out which name your Proxmox certificate covers

**Proxmox host:**

```sh
openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -issuer -ext subjectAltName
```

The `DNS:` entries list the names the certificate covers. `NodeDNS` in `config.json` must be one of them. It doesn't have to resolve in DNS, because Tide connects by IP address. It only has to appear on the certificate.

If you uploaded a custom certificate or use ACME (Let's Encrypt), the active certificate may be `/etc/pve/local/pveproxy-ssl.pem` instead. Run the same command on that file.

### Get the right authority certificate

**Default Proxmox certificate (most people).** The certificate is signed by your cluster's own authority, whose public certificate is `/etc/pve/pve-root-ca.pem`. Use that file as `upstream-ca.pem`. The [LXC guide](installation-lxc.md#step-6-supply-only-missing-files) copies it straight from the host with `pct push`.

For Docker, copy it to your computer first. It's public, so this is safe:

```sh
scp root@pve.home.arpa:/etc/pve/pve-root-ca.pem upstream-ca.pem
```

**Custom or ACME certificate.** Use the public **root** certificate of the authority that issued it. Ask whoever set up that certificate if you're not sure.

### Check that you have the right file

**Proxmox host:** Show the authority's fingerprint:

```sh
openssl x509 -in /etc/pve/pve-root-ca.pem -noout -subject -fingerprint -sha256
```

Compare this value with the fingerprint of the copy you made. Run the same command on your copy.

> **Never copy these files:** `pve-root-ca.key`, `pve-ssl.key`, `pveproxy-ssl.key`, or anything else ending in `.key` under `/etc/pve`. Tide never needs a Proxmox private key.

## Part 3: The Tide side (`fullchain.pem` and `key.pem`)

Your browser and phone must trust Tide's certificate without any warning. The usual way to do this at home is a small **private certificate authority** (CA) that you create once and trust on each of your devices.

If you already run a home CA (for example step-ca, or the one built into your firewall), use it to issue a server certificate for `tide.home.arpa` and skip to [Check the files](#check-the-files).

### Create a private CA and a Tide certificate with OpenSSL

**Your computer:** Use a trusted computer with **OpenSSL 3**. Check with `openssl version`. Work in a folder that only you can open, and keep it offline if you can.

- **Linux:** OpenSSL 3 is usually already installed.
- **macOS:** The built-in `openssl` is LibreSSL, which doesn't accept all the options below. Install OpenSSL 3 (for example with Homebrew) and use that.
- **Windows:** Git Bash includes OpenSSL. Before running the commands, run `export MSYS_NO_PATHCONV=1` in the same window. Otherwise Git Bash rewrites the `-subj "/CN=..."` values into file paths.

Keep the authority key on a protected offline workstation, not on the Proxmox host. Never copy it into the gateway.

**1. Create the authority** (do this once). It's valid for 5 years:

```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout tide-home-ca.key -out tide-home-ca.pem -days 1825 \
  -subj "/CN=Tide Home CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

- `tide-home-ca.pem` is the public certificate. You will install it on your devices.
- `tide-home-ca.key` is the authority's **private key**. Anyone who has it can create certificates that your devices will trust. Keep it private and offline, and never copy it to Tide, Proxmox, or a phone.

**2. Create the Tide key and certificate request:**

```sh
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout key.pem -out tide.csr -subj "/CN=tide.home.arpa"
```

**3. Describe the certificate.** Create a text file called `tide.ext` containing:

```ini
basicConstraints = critical, CA:FALSE
keyUsage = critical, digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = DNS:tide.home.arpa
```

**4. Sign it.** It's valid for 397 days, which is short enough for Apple and Google devices to accept:

```sh
openssl x509 -req -in tide.csr -CA tide-home-ca.pem -CAkey tide-home-ca.key \
  -CAcreateserial -days 397 -extfile tide.ext -out fullchain.pem
```

There's no intermediate certificate here, so `fullchain.pem` holds just the Tide certificate. That's fine. If your CA uses intermediates, add them after the Tide certificate in the same file.

### Check the files

**Your computer:**

```sh
openssl x509 -in fullchain.pem -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile tide-home-ca.pem fullchain.pem
openssl pkey -in key.pem -pubout | openssl sha256
openssl x509 -in fullchain.pem -pubkey -noout | openssl sha256
```

- The name should be `DNS:tide.home.arpa`.
- `verify` should print `fullchain.pem: OK`.
- The last two lines should print the **same** value, which shows that the key matches the certificate.

You can delete `tide.csr` and `tide.ext`. Copy `fullchain.pem` and `key.pem` to Tide as described in the [LXC](installation-lxc.md#step-6-supply-only-missing-files) or [Docker](installation-docker.md#step-6-add-dns-and-certificate-files) guide. After copying, delete any extra copies of `key.pem`.

## Trust the authority on your devices

Install **`tide-home-ca.pem`** (the public certificate, never the `.key` file) on each allowed client device. Menu names vary between versions. These are the usual places:

- **Windows:** Double-click the file, choose **Install Certificate → Current User**, and place it in **Trusted Root Certification Authorities**.
- **macOS:** Open the file in **Keychain Access**, add it to the **login** keychain, open it, and set **Trust → When using this certificate** to **Always Trust**.
- **Linux (Debian/Ubuntu):** Copy it to `/usr/local/share/ca-certificates/tide-home-ca.crt` and run `update-ca-certificates`. Firefox may need the certificate imported separately under **Settings → Privacy & Security → Certificates**.
- **iPhone and iPad, Android:** See [Mobile setup](mobile-setup.md#step-2-trust-your-home-certificate-authority).

Then open `https://tide.home.arpa/app/`. There should be no warning. **Never click through a certificate warning to reach Tide.** A warning means the setup isn't finished, or something is wrong.

## Renewing certificates

For automatic local HTTPS, see [local renewal and recovery](#local-renewal-and-recovery). For Certbot, follow the external host instructions above. For manual certificates, `tide check` warns when fewer than 30 days remain.

To renew the Tide certificate, repeat steps 2 to 4 above (your authority stays the same), copy the new `fullchain.pem` and `key.pem` into `/etc/tide` with the same permissions, and then:

- **LXC (Tide container):** `tide check`, then `systemctl restart tide`
- **Docker (Docker host):** `docker compose run --rm --no-deps tide check`, then `docker compose restart tide`

If the Proxmox certificate or its authority changes, update `upstream-ca.pem` in the same way.

## Known limitations

- Local automation renews only the gateway leaf. External deployment is manual.
- Use the exact configured name or IP, never an alias.
- Private CAs must be trusted by hand on each device. Some apps on Android ignore user-installed authorities. Chrome normally accepts them.
