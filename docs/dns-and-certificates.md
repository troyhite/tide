# DNS names and certificates

Tide only works over HTTPS, at one exact name, for example `https://tide.home.arpa/app/`. This guide explains how to set up the name and the three certificate files Tide needs. It applies to both the [LXC](installation-lxc.md) and [Docker](installation-docker.md) installations.

Tide never creates, installs, or renews certificates for you. Everything here is done by hand, on purpose.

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

**Default Proxmox certificate (most people).** The certificate is signed by your cluster's own authority, whose public certificate is `/etc/pve/pve-root-ca.pem`. Use that file as `upstream-ca.pem`. The [LXC guide](installation-lxc.md#step-6-copy-the-certificate-files-into-the-container) copies it straight from the host with `pct push`.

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

You can also run these commands on the Proxmox host in a root-only folder. If you do, copy the authority files off the host afterwards and delete them there.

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

You can delete `tide.csr` and `tide.ext`. Copy `fullchain.pem` and `key.pem` to Tide as described in the [LXC](installation-lxc.md#step-6-copy-the-certificate-files-into-the-container) or [Docker](installation-docker.md#step-6-add-dns-and-certificate-files) guide. After copying, delete any extra copies of `key.pem`.

## Trust the authority on your devices

Install **`tide-home-ca.pem`** (the public certificate, never the `.key` file) on each allowed client device. Menu names vary between versions. These are the usual places:

- **Windows:** Double-click the file, choose **Install Certificate → Current User**, and place it in **Trusted Root Certification Authorities**.
- **macOS:** Open the file in **Keychain Access**, add it to the **login** keychain, open it, and set **Trust → When using this certificate** to **Always Trust**.
- **Linux (Debian/Ubuntu):** Copy it to `/usr/local/share/ca-certificates/tide-home-ca.crt` and run `update-ca-certificates`. Firefox may need the certificate imported separately under **Settings → Privacy & Security → Certificates**.
- **iPhone and iPad, Android:** See [Mobile setup](mobile-setup.md#step-2-trust-your-home-certificate-authority).

Then open `https://tide.home.arpa/app/`. There should be no warning. **Never click through a certificate warning to reach Tide.** A warning means the setup isn't finished, or something is wrong.

## Renewing certificates

Renewal is manual. `tide check` warns you when a certificate expires in less than 30 days. Put a reminder in your calendar.

To renew the Tide certificate, repeat steps 2 to 4 above (your authority stays the same), copy the new `fullchain.pem` and `key.pem` into `/etc/tide` with the same permissions, and then:

- **LXC (Tide container):** `tide check`, then `systemctl restart tide`
- **Docker (Docker host):** `docker compose run --rm --no-deps tide check`, then `docker compose restart tide`

If the Proxmox certificate or its authority changes, update `upstream-ca.pem` in the same way.

## Known limitations

- There's no automatic certificate renewal or ACME support in Tide.
- Tide accepts only one name. Visiting Tide by IP address, or by any other name, is refused.
- Private CAs must be trusted by hand on each device. Some apps on Android ignore user-installed authorities. Chrome normally accepts them.
