# Install Tide in a Proxmox container (LXC)

This guide installs Tide 0.1.0~rc10 in its own small container on your Proxmox server. It is the recommended way to run Tide. If you would rather use an existing Linux machine with Docker, read [Install Tide with Docker](installation-docker.md) instead. Use one method, not both.

> **Release candidate.** Tide RC10 is a private test build for friends who agreed to try it. It has not been tested end-to-end on every kind of setup, and parts of it have only been checked in automated tests. Keep your normal, direct Proxmox access open the whole time. You will need it if something goes wrong.

## What you end up with

- One **unprivileged** Debian 13 container with 1 CPU, 512 MiB memory, and a 4 GiB disk.
- The Tide service inside it. It serves HTTPS on **port 443** of the container's own private address.
- Tide connects to your Proxmox host on its normal port, **8006**. Proxmox itself is not changed.
- Only the client devices you list (for example, your laptop and your phone) can open Tide.

The installer deliberately leaves out some steps. It does **not** add a network card, create DNS records, change your firewall, or start Tide. You do those by hand so that you can see and control each one. This guide takes you through all of them.

## Where each command runs

Every command block in this guide is labelled with the place you run it:

| Label | Meaning |
| --- | --- |
| **Your computer** | A trusted laptop or desktop on your home network. |
| **Proxmox host** | A root shell on the Proxmox server itself. Use **Node → Shell** in the Proxmox web interface, or SSH if you already use it. |
| **Tide container** | A root shell *inside* the new container. From the Proxmox host, run `pct enter CTID`, or use **Container → Console** in the Proxmox web interface. |

Running a command in the wrong place is the most common mistake. If a label says **Tide container**, do not run that command on the Proxmox host.

## The example network in this guide

All names and addresses below are examples. Replace them with your own.

| Role | Example name | Example address |
| --- | --- | --- |
| Tide container | `tide.home.arpa` | `192.168.1.20` |
| Proxmox host | `pve.home.arpa` | `192.168.1.10` |
| Allowed client 1 (laptop) | – | `192.168.1.31` |
| Allowed client 2 (phone) | – | `192.168.1.32` |

`CTID` stands for the container ID that the installer shows you, such as a three-digit number. Replace it everywhere you see it.

## Before you begin

Check all of these before you start. If one doesn't apply to you, stop and ask the person who sent you Tide.

- [ ] **Proxmox VE 9** on an **amd64** machine (a 64-bit Intel or AMD processor). ARM machines such as a Raspberry Pi are not supported.
- [ ] **Python 3.12 or newer** on the Proxmox host. Proxmox VE 9 already includes it. You will check this in step 2.
- [ ] A root shell on the Proxmox host.
- [ ] Container storage on **ZFS** with at least 5 GiB available, **or** the standard **`local-lvm`** thin pool with at least 4 GiB free plus the larger of 1 GiB or 10% of the pool, and metadata less than half full.
- [ ] The official **Debian 13 standard** container template, already downloaded. In the Proxmox web interface, go to **your node → local → CT Templates → Templates**.
- [ ] A free private IPv4 address for Tide, outside your router's automatic (DHCP) range or reserved on the router.
- [ ] For DNS mode only: a way to add a DNS name on your home network (usually your router or a local DNS server). See [DNS names and certificates](dns-and-certificates.md).
- [ ] A read-only Proxmox account for Tide (`PVEAuditor`). Optional RC10 guest actions need extra scoped privileges on disposable guests only. See [Proxmox permissions](proxmox-permissions.md).
- [ ] A verified copy of `Tide-RC10-amd64.zip` and a `config.json` made with `setup.html`. Both are covered in [Getting started](getting-started.md).

> **Scope warning.** Tide is for a private home network only. Never forward port 443 (or any other port) to Tide from the Internet. Do not put Tide behind a public tunnel, a reverse proxy, or a shared hostname. It checks each visitor's real IP address, so it must be reached directly.

## Step 1: Verify the download

**Your computer:** Ask the sender for the ZIP's SHA-256 value over a separate channel, such as a phone call or a different messaging app. Then compare it with your copy:

```sh
# Linux
sha256sum Tide-RC10-amd64.zip
# macOS
shasum -a 256 Tide-RC10-amd64.zip
```

```powershell
# Windows PowerShell
Get-FileHash .\Tide-RC10-amd64.zip -Algorithm SHA256
```

If the values are different, **stop**. Do not extract the file. A checksum file that came *inside* the download only detects corruption. It cannot prove who made the download. `START.md` inside the ZIP describes an optional extra signature check.

After exporting settings from the extracted wizard, gather four files:

- `install.py`
- `tide-pve_0.1.0~rc10_amd64.deb`
- `tide-pve_0.1.0~rc10_amd64.deb.sha256`
- `config.json` (you made this with `setup.html`)

## Step 2: Copy the files to a root-only folder on the Proxmox host

**Proxmox host:** Create a folder that only root can open, and confirm your Python version:

```sh
install -d -m 0700 /root/tide-rc10
python3 --version
```

The version must be **3.12 or newer**. If it is older, stop. Your host is probably not running Proxmox VE 9.

**Your computer:** Copy the four files into that folder. This example uses `scp`, which is included with Linux, macOS, and Windows 10 or later:

```sh
scp install.py tide-pve_0.1.0~rc10_amd64.deb tide-pve_0.1.0~rc10_amd64.deb.sha256 config.json root@pve.home.arpa:/root/tide-rc10/
```

If you don't use SSH to reach your host, a file-transfer tool such as WinSCP works too. Whatever you use, put the files in `/root/tide-rc10`.

**Proxmox host:** Lock the files down and check the package:

```sh
cd /root/tide-rc10
chmod 0600 ./*
ls -l
sha256sum -c tide-pve_0.1.0~rc10_amd64.deb.sha256
```

You should see `tide-pve_0.1.0~rc10_amd64.deb: OK`.

> The guided installer expects **exactly one** `.deb` file, its matching `.sha256` file, and one `config.json` in the folder. Don't put an older Tide package or a second config file (such as `config (1).json`) in the same folder.

## Step 3: Run the guided installer

**Proxmox host:**

```sh
cd /root/tide-rc10
python3 install.py
```

The installer first checks that it's running as root with Python 3.12 or newer, on Proxmox VE 9, on amd64. It also checks that the folder and files belong to root and that nobody else can change them. Each check prints a `Preflight: ... ok` line. If one fails, it stops before asking anything. See [Installer messages](troubleshooting.md#installer-messages).

It then takes you through three checkpoints:

1. It shows the package name, its SHA-256 value, and the settings from `config.json`. Check that the names and addresses are the ones you chose.
2. It asks you to type `VERIFIED`. Type it **only** if you checked the ZIP in step 1 using a value you received separately.
3. It shows a plan. The plan includes the container ID, the eligible storage and templates (marking which ones it selected), and the network bridges it found. (It lists the bridges for information only and won't attach any of them.) To create the container, type the displayed container ID. To stop without creating anything, press **Enter** (or **Ctrl+C**).

The installer then does the following:

- Creates the container with no network card and no automatic start at boot.
- Enables *nesting* inside this one container only, which modern systemd needs. It doesn't change any host security settings.
- Starts the container, copies the package in, checks the package again, and installs it.
- Resolves the node identity when requested and verifies the five runtime settings transferred to `/etc/tide/config.json` (0600). In local mode it creates the gateway certificate while the guest is isolated.

When it finishes, it prints `Installed. CT CTID has no listener enabled, no NIC and no autostart.`, followed by a short list of manual next steps. The rest of this guide covers those steps in detail. **Write down the container ID.**

If the installer fails partway through, it tries to remove the container it created. It does this only after checking that the container is still exactly the one it made. If it can't be sure, it leaves the container in place and tells you so. The container has no network card, so it can't be reached in the meantime. Check it in the Proxmox web interface and remove it by hand if needed. For error messages, see [Troubleshooting](troubleshooting.md#installer-messages).

### Advanced: choosing the ID, template, or storage

Most people can skip this. To choose values yourself, first preview the plan with `--plan` (nothing is created):

```sh
# First export settings with an explicit node certificate name. Auto requires guided mode.
python3 install.py ./tide-pve_0.1.0~rc10_amd64.deb --sha256 PASTE_VERIFIED_DIGEST --config config.json --storage local-lvm --plan
```

You can also use `--id` and `--template`. Replace `PASTE_VERIFIED_DIGEST` with the package SHA-256 you verified. Remove `--plan` to continue for real.

## Step 4: Prepare the container before it gets a network

The container has no network yet. Keep it that way until this step is finished.

**Proxmox host:** Open a shell inside the container:

```sh
pct enter CTID
```

**Tide container:** The Debian template runs an SSH server by default. Tide doesn't need it, so turn it off, then review anything else that listens on the network:

```sh
systemctl disable --now ssh.socket || true
systemctl disable --now ssh.service || true
ss -tlnp
tide version
exit
```

`tide version` must print `0.1.0~rc10`. In the `ss` output, only services listening on `127.0.0.1` or `::1` (local only) should remain. Type `exit` to go back to the Proxmox host.

## Step 5: Verify your HTTPS choice

**Automatic local HTTPS:** do not replace the generated key or certificate. On the Proxmox host, follow [export and device trust](dns-and-certificates.md#local-https-without-dns). Record the fingerprint in a trusted location. For a name, add its private A record. If the installer transferred the Proxmox public CA, skip step 6 for both IP and named setups.

**External or manual HTTPS:** configure private DNS for a name or supply a matching IP SAN for IP mode. Prepare your Tide chain and key using [DNS and certificates](dns-and-certificates.md). Certbot requires a registered name.

## Step 6: Supply only missing files

For **manual or external certificates only**, use trusted transfer to place `fullchain.pem` and `key.pem` in your private host staging folder. Verify that no gateway certificate exists inside the new guest before copying. On the **Proxmox host**:

```sh
cd /root/tide-rc10
pct push CTID fullchain.pem /etc/tide/fullchain.pem --perms 0600
pct push CTID key.pem /etc/tide/key.pem --perms 0600
```

After both pushes succeed, verify the copies on the **Proxmox host**. Replace CTID in every command. These comparisons print no file contents. Only when both exit successfully does the last line remove the temporary host key. Keep your original secure backup.

```sh
pct exec CTID -- cmp - /etc/tide/key.pem < /root/tide-rc10/key.pem &&
pct exec CTID -- cmp - /etc/tide/fullchain.pem < /root/tide-rc10/fullchain.pem &&
rm -- /root/tide-rc10/key.pem
```

If verification fails, stop and check the destination. Do not leave a temporary key behind if you abandon the installation.

**Any mode, only if the installer did not transfer the upstream CA:** independently verify the [authority for your active Proxmox certificate](dns-and-certificates.md#part-2-the-proxmox-side-upstream-capem). On the **Proxmox host**, choose exactly one command. For the standard cluster certificate:

```sh
pct push CTID /etc/pve/pve-root-ca.pem /etc/tide/upstream-ca.pem --perms 0600
```

For a custom issuer, transfer its verified public CA to `/root/tide-rc10/upstream-ca.pem` first:

```sh
pct push CTID /root/tide-rc10/upstream-ca.pem /etc/tide/upstream-ca.pem --perms 0600
```

Never copy a Proxmox private key.

## Step 7: Plan the firewall

**All modes, on the Proxmox host:** check `pct exec CTID -- ls -l /etc/tide`. Expect root-owned settings, chain, key and upstream CA, plus `tide-root.cer` for local mode. Stop if any are missing.

Set up the firewall rules **before** you add the network card. (Don't create a Proxmox firewall file for the container *before* running the installer, or the installer will refuse that container ID with `Existing guest metadata`.) The rules should allow only this traffic:

| Direction | From | To | Port |
| --- | --- | --- | --- |
| In | `192.168.1.31`, `192.168.1.32` | Tide `192.168.1.20` | TCP 443 |
| Out | Tide `192.168.1.20` | Proxmox `192.168.1.10` | TCP 8006 |

Everything else to and from the container should be blocked. Use the firewall you already manage, such as your router, a separate firewall, or the Proxmox firewall.

If you already use the **Proxmox firewall**, this example shows a file for the container, `/etc/pve/firewall/CTID.fw`, on the **Proxmox host**:

```ini
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: DROP

[RULES]
IN ACCEPT -source 192.168.1.31 -p tcp -dport 443
IN ACCEPT -source 192.168.1.32 -p tcp -dport 443
OUT ACCEPT -dest 192.168.1.10 -p tcp -dport 8006
```

> **Be careful with the Proxmox firewall.** Container rules work only when the firewall is also enabled at **Datacenter → Firewall → Options**. Turning it on there affects every node and guest in the cluster and can cut off access if you haven't planned for it. If the datacenter firewall is currently off, don't turn it on just for Tide. Use your router or existing firewall instead, or ask for help first. This example has not been tested on every Proxmox configuration. After setting it up, check that it actually blocks traffic (step 10).

Tide also checks each visitor's address itself, as a second line of defence. Don't rely on that check alone.

## Step 8: Add the network card

**Proxmox host:** Attach one network card with a fixed address. Use the bridge for your home network (often `vmbr0`) and the correct prefix length for your network (often `/24`):

```sh
pct set CTID --net0 name=eth0,bridge=vmbr0,ip=192.168.1.20/24,firewall=1
```

Notes:

- Don't use DHCP. Tide needs its address to stay the same.
- You don't need a gateway (`gw=`) if Tide, Proxmox, and your clients are all on the same local network. Leaving it out means the container has no route to the Internet, which is safer. Add `gw=` only if your clients are on a different subnet.
- If you use VLANs, add `tag=` with your management VLAN number. Check that you chose the right bridge and VLAN yourself. The installer doesn't check this for you.
- Keep `firewall=1` if you use the Proxmox firewall from step 7.

You can also do this in the Proxmox web interface: **Container → Network → Add**.

## Step 9: Check and start Tide

**Tide container** (`pct enter CTID`):

```sh
systemctl daemon-reload
tide check
```

A successful check ends with:

```text
Valid configuration, local certificate name and dates, verified upstream TLS, protected inventory. Check client trust and firewall separately.
```

`tide check` confirms that the configured address is on the container, the certificate matches the configured IP or name and is in date, the Proxmox certificate is trusted, and anonymous visitors can't read your inventory. It also warns you when a certificate expires in less than 30 days. It does **not** test your firewall, your client devices, or signing in.

If the check passes, start Tide:

```sh
systemctl start tide
systemctl is-active tide
```

The second command should print `active`. If `tide check` fails, don't start the service. Fix the problem first using [Troubleshooting](troubleshooting.md#tide-check-messages).

## Step 10: Test from your client devices

On an **allowed** client (for example, `192.168.1.31`), open:

```text
https://192.168.1.20/app/
```

Check these four things:

1. **The browser shows a secure connection with no warning.** If it shows a certificate warning, fix the client's trust settings (see [DNS names and certificates](dns-and-certificates.md#trust-the-authority-on-your-devices)). Don't click through the warning.
2. **You can sign in** with the read-only account from [Proxmox permissions](proxmox-permissions.md).
3. **Anonymous visitors can't read your inventory.** From an allowed client, run the following. You should see `401`.

   ```sh
   curl -sS -o /dev/null -w '%{http_code}\n' https://192.168.1.20/api2/json/cluster/resources
   ```

   On Windows, use `curl.exe`. If curl does not use the same trust store as your browser, convert the verified local root with `openssl x509 -inform DER -in tide-root.cer -out tide-root.pem` and add `--cacert tide-root.pem`. OpenSSL is available in Git Bash, not standard Windows.

4. **A device that isn't on the list can't connect.** On a device with any other address, the connection should be refused or time out (because of the firewall), or show `Forbidden` (Tide's own check).

There is no port number in the address because Tide uses the standard HTTPS port, 443 (since RC8). Earlier builds used `:8443`. That port is no longer used.

## Step 11 (optional): Start automatically after a reboot

By design, Tide doesn't start on its own. To make it start automatically:

**Tide container:**

```sh
systemctl enable tide
```

**Proxmox host:**

```sh
pct set CTID --onboot 1
```

Leave both off if you only want Tide running when you choose to start it.

## Step 12: Clean up

**Proxmox host:** Keep the `.deb` and its `.sha256` file. You need the current package for future updates and rollbacks (see [Updating](updating.md)). You can remove the rest:

```sh
cd /root/tide-rc10 && rm -f -- key.pem fullchain.pem config.json && ls -l
```

For local HTTPS include `/var/lib/tide-ca` in an encrypted offline backup. Keep a private backup of your settings and certificate files somewhere safe that isn't on the Tide container. Never share `config.json`, `key.pem`, or your sign-in details.

## Known limitations

- Tested only in the configurations its automated checks cover. It hasn't been tested end-to-end on every Proxmox, storage, network, or browser combination.
- It works only on amd64 with Proxmox VE 9 and Debian 13.
- It supports only PAM and Proxmox VE (PVE) accounts. Accounts that need two-factor authentication can't sign in.
- Guest changes are limited to RC10's [guest actions](proxmox-permissions.md#optional-guest-actions-rc10): power controls, growing an existing disk of a stopped guest by 1–16 GiB, and disconnecting or reconnecting an existing network link while stopped. Each needs the typed guest ID. They were validated offline only. The gateway doesn't block writes on the server side. What protects your Proxmox host is the read-only account, with extra privileges only on disposable guests.
- For local HTTPS you can [enable daily renewal checks](dns-and-certificates.md#local-renewal-and-recovery) after successful startup. Manual and external certificates need separate deployment.
- The node shell and the guest consoles aren't included.
- Tide talks to one Proxmox node. If that node is down, Tide is down.

## Next steps

- [Set up your phone](mobile-setup.md)
- [Updating Tide](updating.md)
- [Uninstalling Tide](uninstalling.md)
- [Troubleshooting](troubleshooting.md)
- [FAQ](faq.md)