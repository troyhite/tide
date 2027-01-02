# Troubleshooting

**Android certificate warning?** Stop before signing in. Check the exact address, phone clock, and the root in **Trusted credentials → User** in the same profile as Chrome. Compare its SHA-256 fingerprint with the guest console. See [Android setup](mobile-setup.md#android). Never bypass a policy restriction or a TLS warning.

**Smart HTTPS:** automatic node detection is for the local Proxmox node with standard cluster certificates. On failure check the IP, system time and active certificate. For custom issuers, select explicit DNS identity and supply the verified public authority. For local renewal, compare the running HTTPS health card to `tide local-ca status`, `systemctl list-timers tide-renew.timer` and `journalctl -u tide-renew.service` in the guest. Do not rerun initialization over existing keys.

Start with the symptom you see, then follow the link to the right section. Many problems come from running a command in the wrong place, so check the labels: **Proxmox host**, **Tide container**, **Docker host**, or **Your computer**.

> **If you're stuck:** Stop Tide (`systemctl stop tide` in the Tide container, or `docker compose down` on the Docker host) and use Proxmox directly as usual. Nothing in Proxmox depends on Tide. When you ask the sender for help, share the **error message** and the **command** you ran, but never `config.json`, `key.pem`, passwords, or screenshots showing sign-in details.

## Quick symptom guide

| What you see | Where to look |
| --- | --- |
| The browser can't find `tide.home.arpa` | [The name doesn't resolve](#the-name-doesnt-resolve) |
| The page doesn't load, times out, or says "connection refused" | [Tide doesn't answer](#tide-doesnt-answer) |
| A certificate or "not private" warning | [Certificate warnings](#certificate-warnings-in-the-browser) |
| A plain page that says `Forbidden` | [Forbidden](#forbidden) |
| A plain page that says `Wrong origin` | [Forbidden](#forbidden) |
| A plain page that says `Wrong host` | [Wrong host](#wrong-host) |
| A plain page that says `Proxmox unavailable` | [Proxmox unavailable](#proxmox-unavailable) |
| Sign-in fails | [Sign-in problems](#sign-in-problems) |
| Some screens are empty or say permission denied | [Empty screens](#empty-screens-or-permission-messages) |
| An error from `python3 install.py` | [Installer messages](#installer-messages) |
| An error from `tide check` | [`tide check` messages](#tide-check-messages) |
| An error from `tide update`, `rollback`, `backup`, or `restore` | [Maintenance messages](#maintenance-messages) |
| A problem with Docker | [Docker messages](#docker-messages) |

## Useful commands

**Tide container (LXC):**

```sh
tide version
tide check
systemctl status tide --no-pager
journalctl -u tide -n 50 --no-pager
ip -4 addr
```

**Docker host:**

```sh
docker run --rm --pull=never --network=none tide:rc10 version
docker compose run --rm --no-deps tide check
docker compose ps
docker compose logs --tail 50 tide
```

**Your computer** (Windows: use `curl.exe`):

```sh
nslookup tide.home.arpa
curl -v -o /dev/null https://tide.home.arpa/app/
```

## Browser and connection problems

### The name doesn't resolve

- Check the A record `tide.home.arpa → 192.168.1.20` on your home DNS. See [DNS names and certificates](dns-and-certificates.md#part-1-the-dns-name).
- Check that the device uses your home DNS. Secure DNS in the browser, Android **Private DNS**, VPN apps, and iCloud Private Relay can bypass it. See [Mobile setup](mobile-setup.md#step-3-check-that-the-name-works).
- For a quick test on one computer, add a hosts-file entry.

### Tide doesn't answer

Check these in order:

1. **Is Tide running?** In the Tide container, `systemctl is-active tide` should print `active`. On the Docker host, `docker compose ps` should list the container as running. Tide doesn't start automatically after a reboot unless you enabled it.
2. **Is the address right?** Use the exact `Host` from the installed configuration with `https://` and `/app/`. No `:8443`. For IP mode skip DNS checks.
3. **Does the container have its network card?** (LXC) `ip -4 addr` in the Tide container should show `192.168.1.20`.
4. **Does the firewall allow this device?** TCP 443 must be allowed from this device's address to `192.168.1.20`. If you came from RC7, check that you added a 443 rule and didn't just keep the 8443 rule.
5. **Is the device on the home network?** Tide doesn't work over mobile data or through a remote VPN.

### Certificate warnings in the browser

**Don't click through the warning.** Instead, find out which of these applies:

- **Unknown issuer:** for local mode verify the public DER fingerprint against `tide local-ca status` on the guest console. Check that this exact root is trusted by your browser and OS. Never install a different root just to clear a warning.
- **"Name mismatch":** The address must match the certificate and configured `Host`. Check the IP or DNS name against the wizard review, then verify the certificate before signing in.
- **"Expired":** Renew the certificate. See [Renewing certificates](dns-and-certificates.md#renewing-certificates).

### Forbidden

Tide saw a connection from an address that isn't in `Allow`. This is Tide working as designed.

- Check the device's current IP address. Phones can change address or use a rotating private Wi-Fi address. See [Mobile setup](mobile-setup.md#step-1-give-your-phone-a-fixed-address).
- A VPN, proxy, or "relay" on the device can change the address Tide sees.
- To add a device, edit `Allow` in `/etc/tide/config.json` as root (LXC: in the Tide container; Docker: on the Docker host). Update the firewall to match, then run `tide check` and restart Tide in LXC. For Docker use `docker compose run --rm --no-deps tide check` and `docker compose restart tide` in the deployed project directory. Use individual addresses only, at most 64. Address ranges aren't accepted.

A page that says `Wrong origin` means a request came from a different site, for example a page or a browser extension. Open Tide directly in its own tab and try again without extensions.

### Wrong host

Use the exact `Host` from the wizard: `https://192.168.1.20/app/` in the default example or `https://tide.home.arpa/app/` for a named installation. Do not switch between them or add `:8443`.

### Proxmox unavailable

Tide can't reach Proxmox. Check these:

- Is the Proxmox host running, and does `https://pve.home.arpa:8006` work directly?
- Does the firewall allow TCP **8006** from `192.168.1.20` to `192.168.1.10`?
- Run `tide check`. It usually names the exact problem.

### Sign-in problems

- Use the user name `tide` with the realm **Proxmox VE authentication server**, or whatever account you created. See [Proxmox permissions](proxmox-permissions.md).
- **Accounts with two-factor authentication can't sign in.** This is a known limitation. Don't disable two-factor authentication. Use a dedicated read-only account without it.
- Only PAM and PVE realms work.
- Check that the account is enabled, the password is right, and the account hasn't expired (**Datacenter → Permissions → Users**).
- On a phone, the home-screen icon may need a separate sign-in from the browser.

### Empty screens or permission messages

The read-only `PVEAuditor` role can't read everything. Some panels may be empty. This is expected. **Don't** give the Tide account more permissions to fill them in.

### A guest action is refused

With the default `PVEAuditor` account, Proxmox refuses RC10 guest actions. That is the safe default. If you chose to allow actions on a disposable guest, check:

- The typed ID matches the guest exactly.
- The account has the needed privilege on that guest's `/vms/ID` path: `VM.PowerMgmt` for power, `VM.Config.Disk` for disk growth, `VM.Config.Network` for link changes. Disk growth also needs `Datastore.AllocateSpace` on the disk's storage. Check with `pveum user permissions tide@pve --path /vms/ID`.
- Disk growth needs a **stopped** guest, an existing disk and an increase of 1–16 GiB.
- Link changes apply only to an existing network interface.

Don't fix a refusal with an administrator role or a grant on `/`. See [Proxmox permissions](proxmox-permissions.md#optional-guest-actions-rc10).

The node shell and the guest consoles aren't included in this release.

## Installer messages

The installer runs on the **Proxmox host**, in the root-only folder.

| Message | What it means and what to do |
| --- | --- |
| `Tide installer needs Python 3.12 or newer; found ...` | Python is too old. Check with `python3 --version`. Run the installer with the `python3` included with Proxmox VE 9. |
| `Run as root on Proxmox VE 9 amd64: ...` | The text after the colon says what's wrong: not running as root, the wrong Proxmox version, or the wrong architecture. Run it on the Proxmox VE 9 host as root. |
| `Unsafe guided folder ...` / `Unsafe parent ...` / `Unsafe input ...` | The folder or a file can be changed by someone other than root. Use `/root/tide-rc10`, and run the `chown root:root ...` and `chmod ...` commands shown in the message. |
| `Configuration must be a regular file` / `Configuration too large` | `config.json` is a link, a folder, or not the file from `setup.html`. |
| `Expected exactly one package in this folder` / `...checksum file` | The folder has no package, or more than one. It must contain only the RC10 `.deb`, its `.sha256`, and `config.json`. |
| `Unexpected checksum file` / `Package checksum mismatch` | The `.deb` or `.sha256` is damaged or doesn't match. Download and verify the ZIP again. |
| `Invalid configuration: ...` | `config.json` doesn't pass checks, for example with public addresses, ranges, the same name for Tide and Proxmox, or more than 64 clients. Create it again with `setup.html`. |
| `Cancelled` / `Nothing was created.` | You didn't type the container ID exactly. Nothing was created. |
| `Stopped: independent ZIP verification was not acknowledged` | You didn't type `VERIFIED`. Verify the ZIP first, then run the installer again. |
| `Unexpected package` | The `.deb` isn't Tide RC10 for amd64. |
| `Need a ZFS rootdir pool ... and an official cached Debian 13 amd64 standard template` | Not enough free storage, or the Debian 13 template isn't downloaded. The lines printed above the message list every storage and template that was checked, and why each one wasn't suitable. See [Before you begin](installation-lxc.md#before-you-begin). |
| `Ineligible storage or template` | A `--storage` or `--template` value you gave isn't suitable. Run with `--plan` to see the plan. |
| `ID in use` / `Existing volume` / `Existing guest metadata` | Something already uses that container ID, or there are leftover files for it (for example an old firewall file in `/etc/pve/firewall/`). Choose another ID with `--id`, or remove the leftovers if you're sure they're unused. |
| `Guest failed boot health check` | The container didn't finish starting within about 45 seconds. The installer tries to remove it. Check the Proxmox task log. |
| `Transfer checksum mismatch` / `Settings checksum mismatch` / `Installation incomplete` | A copy or install step inside the container failed. The installer tries to remove the container. |
| `Not removing CT ... automatically: ...` | The installer couldn't confirm that the container is exactly the one it made, so it left it alone. It has no network card. Check it and remove it by hand (see [Uninstalling](uninstalling.md#lxc-container)). |
| `pct create failed (...)` or a similar `... failed` message | A Proxmox command failed. See **Datacenter → Tasks** or the node's task log for details. |

## `tide check` messages

Run `tide check` in the **Tide container** (LXC) or with `docker compose run --rm --no-deps tide check` on the **Docker host**.

| Message (or part of it) | What to do |
| --- | --- |
| `configured listener address not assigned; check the container NIC` | The address in `Listen` isn't on this machine. Add the network card with the right address (LXC), or use an address the Docker host actually has. |
| `open /etc/tide/...: no such file or directory` | A file is missing from `/etc/tide`. You need `config.json`, `fullchain.pem`, `key.pem`, and `upstream-ca.pem`. |
| `permission denied` when reading a file (Docker) | File group or mode is wrong. See [Docker step 5](installation-docker.md#step-5-create-the-settings-folder). |
| `tls: failed to find any PEM data` / `private key does not match public key` | `fullchain.pem` or `key.pem` is wrong, swapped, or from different certificates. Check them with the commands in [Check the files](dns-and-certificates.md#check-the-files). A key with a passphrase won't work. |
| `certificate is valid for ..., not tide.home.arpa` | The Tide certificate doesn't cover `Host`. Create a new certificate for the exact name. |
| `Tide certificate outside validity period` | The Tide certificate has expired or isn't valid yet. Check the date and time on the machine, then renew. |
| `missing upstream CA` | `upstream-ca.pem` is empty or isn't a certificate. |
| `x509: certificate signed by unknown authority` | `upstream-ca.pem` isn't the authority that signed your Proxmox certificate. See [Part 2](dns-and-certificates.md#part-2-the-proxmox-side-upstream-capem). |
| `certificate is valid for ..., not pve.home.arpa` | `NodeDNS` isn't one of the names on the Proxmox certificate. Use one of the names it lists. |
| `i/o timeout` / `connection refused` to `...:8006` | Tide can't reach Proxmox. Check `NodeIP` and the firewall rule for TCP 8006. |
| `unexpected upstream status ...` | Proxmox replied in an unexpected way. Check that `NodeIP` is really your Proxmox host. If it returned `200` for the inventory check, stop and ask for help, because anonymous visitors shouldn't be able to read your inventory. |
| `invalid configuration` or a message about addresses | `config.json` doesn't meet the address rules. See [Installer messages](#installer-messages). |

A passing check **doesn't** test the firewall, your devices' trust settings, or signing in. Test those separately.

## Service problems (LXC)

- **`systemctl start tide` fails:** Run `journalctl -u tide -n 50 --no-pager` and `tide check`.
- **`bind: permission denied` on port 443:** The service wasn't allowed to use port 443. The RC10 service file grants only the permission for low ports (`CAP_NET_BIND_SERVICE`). Check that `tide version` shows `0.1.0~rc10` and that you ran `systemctl daemon-reload` after installing. `systemctl cat tide` should show `AmbientCapabilities=CAP_NET_BIND_SERVICE`. Don't edit the service file or run Tide by hand as root to get around this. Report it to the sender.
- **`bind: address already in use`:** Something else in the container is using port 443. Find it with `ss -tlnp`.

## Maintenance messages

These come from `tide update`, `tide rollback`, `tide backup`, and `tide restore` in the **Tide container**.

| Message | What to do |
| --- | --- |
| `run from the dedicated Debian guest console as root` | Run it as root in the Tide container, not on the Proxmox host. |
| `maintenance locked or settings directory inaccessible` | Another maintenance command is running, or an earlier one was interrupted. If nothing is running, run `rmdir /etc/tide/.maintenance-lock`. |
| `installed version must match the recovery package and running CLI` | The **second** package must be exactly the version installed now. Check with `tide version`. |
| `wrong version direction` | `update` needs a newer target, and `rollback` needs an older one. Check the order of the packages. |
| `current gateway failed preflight` | The current installation fails `tide check`. Fix that first. |
| `cancelled` | You didn't type the exact target version. Nothing was changed. |
| `change failed (...); previous package restored` | The new version didn't work, so Tide put the previous package back. Check the reason, then see [Updating](updating.md). |
| `... recovery also failed ...` | Follow [Manual recovery](updating.md#manual-recovery-lxc). Use direct Proxmox access in the meantime. |
| `invalid settings` / `expected regular settings file` | The backup file is damaged, or isn't a Tide settings file. |

## Docker messages

| Symptom | What to do |
| --- | --- |
| `bind: permission denied` | The container didn't get the `NET_BIND_SERVICE` capability it needs for port 443. Check that you're using the **RC10** `compose.yaml`. Some Docker Engine versions don't pass this capability to non-root containers. This is a known limitation. Don't run the container as root, use `privileged`, or change system-wide port settings. Report it to the sender and use the [LXC installation](installation-lxc.md) in the meantime. |
| `bind: address already in use` | Another service on the host uses port 443. Find it with `ss -tlnp 'sport = :443'`. |
| `bind: cannot assign requested address` | `Listen` isn't an address on this host. |
| `pull access denied` / `No such image` | The image isn't loaded. Run `docker load -i tide-rc10-amd64.tar`. Tide is never pulled from a registry. |
| `exec format error` | The host isn't amd64. |
| Works on the host, but not from other devices | Check the host firewall, and that you're not using Docker Desktop. |

## Still stuck?

Stop Tide, keep using Proxmox directly, and contact the person who sent you Tide. Include the Tide version (`tide version`), your installation type (LXC or Docker), the exact error text, and the step you were on.