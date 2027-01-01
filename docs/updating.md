# Updating Tide

This guide covers moving to Tide 0.1.0~rc8, as well as going back (rolling back). There are separate instructions for the [LXC](#lxc-container) and [Docker](#docker) installations.

> **Before any update:** Keep your direct Proxmox access, the package or image you're using now, and a private backup of your settings **and** certificate files. Updates are unsigned. Check every new file with a SHA-256 value you received over a separate channel. Tide never checks the Internet for updates and never updates itself.

## What changes in RC8

| | RC7 | RC8 |
| --- | --- | --- |
| Tide address | `https://tide.home.arpa:8443/app/` | `https://tide.home.arpa/app/` |
| Tide port | TCP 8443 | **TCP 443** |
| Package | `tide-pve_0.1.0~rc7_amd64.deb` | `tide-pve_0.1.0~rc8_amd64.deb` |
| Docker image | `tide:rc7` from `tide-rc7-amd64.tar` | `tide:rc8` from `tide-rc8-amd64.tar` |
| Release ZIP | `Tide-RC7-amd64.zip` | `Tide-RC8-amd64.zip` |

The connection from Tide to Proxmox doesn't change. It still uses port **8006**. `config.json` has no port in it and doesn't need editing.

Because the port changes, you need to:

1. **Add a firewall rule for TCP 443** from your allowed clients to Tide **before** the update.
2. After the update, **remove the old 8443 rule**.
3. Update bookmarks and home-screen icons on your devices (see [Mobile setup](mobile-setup.md#moving-from-rc7)).

## LXC container

### What you need

In the **Tide container**, in a root-only folder, you need:

- the **new** package and its independently trusted SHA-256, for example `tide-pve_0.1.0~rc8_amd64.deb`
- the **currently installed** package and its SHA-256, for example `tide-pve_0.1.0~rc7_amd64.deb`. If something fails, Tide uses this file to put things back.

If you no longer have the package you installed, get it from the sender and verify it before you start.

### Step 1: Check what's running now

**Tide container** (`pct enter CTID` from the Proxmox host):

```sh
tide version
systemctl is-active tide
tide check
```

- Both update and rollback need the service to be **running** and `tide check` to pass.
- If Tide is stopped (for example after a reboot), run `tide check`. Start it with `systemctl start tide` only if the check passes. If it won't start, stop here and fix that first (see [Troubleshooting](troubleshooting.md)). Don't try to replace the package on a broken installation.

### Step 2: Back up

**Tide container:** Save a copy of the settings:

```sh
tide backup /root/tide-settings-before-rc8.json
```

This file contains **settings only**, not your certificates or key. Separately, keep a private copy of `/etc/tide` (including `fullchain.pem`, `key.pem`, and `upstream-ca.pem`) somewhere safe outside the container. A Proxmox backup or snapshot of the container taken with Tide stopped is another good safety net.

### Step 3: Open port 443 in the firewall

Add rules allowing TCP **443** from `192.168.1.31` and `192.168.1.32` to `192.168.1.20`. Leave the 8443 rules in place for now. If you use the Proxmox firewall example from the [LXC guide](installation-lxc.md#step-7-plan-the-firewall), add the two `-dport 443` lines to `/etc/pve/firewall/CTID.fw` on the **Proxmox host**.

### Step 4: Copy the packages into the container

**Proxmox host:** Put both packages in the host's root-only folder (`/root/tide-rc8`), check them, then push them into the container:

```sh
cd /root/tide-rc8
sha256sum tide-pve_0.1.0~rc8_amd64.deb tide-pve_0.1.0~rc7_amd64.deb
pct exec CTID -- install -d -m 0700 /root/tide-packages
pct push CTID tide-pve_0.1.0~rc8_amd64.deb /root/tide-packages/tide-pve_0.1.0~rc8_amd64.deb --perms 0600
pct push CTID tide-pve_0.1.0~rc7_amd64.deb /root/tide-packages/tide-pve_0.1.0~rc7_amd64.deb --perms 0600
```

Compare both values with the ones you received separately.

### Step 5: Run the update

**Tide container:** Replace `RC8_SHA256` and `RC7_SHA256` with the trusted values. The order is **new package first, current package second**:

```sh
cd /root/tide-packages
tide update tide-pve_0.1.0~rc8_amd64.deb RC8_SHA256 tide-pve_0.1.0~rc7_amd64.deb RC7_SHA256
```

Tide will:

1. Check both files and their hashes, and check that the second one matches what's installed.
2. Check that the service is running and that `tide check` passes.
3. Ask you to **type the target version** (`0.1.0~rc8`). Anything else cancels.
4. Save a settings backup in `/etc/tide` and print where it put it.
5. Stop Tide, install the new package, run `tide check`, and start Tide again.

If a step fails, Tide tries to reinstall the previous package. It doesn't restore settings. Read the message carefully. If it says recovery also failed, use your direct Proxmox access and the [manual recovery](#manual-recovery-lxc) steps below.

### Step 6: Confirm

**Tide container:**

```sh
tide version
systemctl is-active tide
tide check
```

`tide version` should print `0.1.0~rc8`. Then, on an allowed client:

1. Open `https://tide.home.arpa/app/`. There should be no port number in the address and no certificate warning.
2. Sign in with the read-only account.
3. Check that a device that isn't on the list still can't connect.

### Step 7: Tidy up

- Remove the **8443** firewall rules.
- Replace old bookmarks and home-screen icons (see [Mobile setup](mobile-setup.md#moving-from-rc7)).
- Keep both packages until you're happy with RC8. You need the RC8 package for the next update and the RC7 package to roll back.

### Rolling back (LXC)

`tide rollback` works the same way as `tide update`, but the **older** package goes first and the current package second:

```sh
cd /root/tide-packages
tide rollback tide-pve_0.1.0~rc7_amd64.deb RC7_SHA256 tide-pve_0.1.0~rc8_amd64.deb RC8_SHA256
```

Type `0.1.0~rc7` when asked. RC7 listens on port **8443** again, so put the 8443 firewall rules back first and use `https://tide.home.arpa:8443/app/` afterwards.

### Restoring settings (LXC)

If settings need to be put back:

```sh
tide restore /root/tide-settings-before-rc8.json
tide check
systemctl restart tide
```

`tide restore` shows the addresses and names from the backup and asks you to type the Tide DNS name to confirm. It keeps the previous settings file in `/etc/tide`. It doesn't restore certificates or keys.

### Manual recovery (LXC)

Use this only if the automatic recovery failed, for example after a power cut in the middle of an update.

**Tide container:**

```sh
systemctl stop tide
dpkg -i /root/tide-packages/tide-pve_0.1.0~rc7_amd64.deb
systemctl daemon-reload
tide version
tide check
systemctl start tide
```

If needed, restore the matching settings first with `tide restore`. If `dpkg` reports an interrupted installation, run `dpkg --configure -a` and try again.

If a maintenance command reports `maintenance locked`, first make sure no other `tide` maintenance command is running. If none is, remove the leftover lock:

```sh
rmdir /etc/tide/.maintenance-lock
```

`rmdir` only removes an **empty** folder. Don't use `rm -r` here.

If the container itself is in a bad state, you can always restore it from your Proxmox backup, or [uninstall](uninstalling.md) and reinstall.

## Docker

The Debian commands (`tide update`, `tide rollback`, `tide backup`, `tide restore`) **don't apply** to Docker. You replace the image instead.

### Step 1: Back up

**Docker host:**

```sh
cd /root/tide-rc8
cp compose.yaml compose.rc7.yaml
tar -C /etc -cpf /root/tide-etc-backup.tar tide
chmod 0600 /root/tide-etc-backup.tar
```

The backup contains your private key, so keep it private. Don't delete the `tide:rc7` image yet.

### Step 2: Load and check the new image

```sh
sha256sum -c tide-rc8-amd64.tar.sha256
docker load -i tide-rc8-amd64.tar
docker run --rm --pull=never --network=none tide:rc8 version
```

The last command must print `0.1.0~rc8`.

### Step 3: Use the RC8 compose file

Replace `compose.yaml` with the one from the RC8 ZIP. **Don't** just change the image tag in your old file. RC8's file also adds the `NET_BIND_SERVICE` capability that port 443 needs. Check it as described in [Install Tide with Docker](installation-docker.md#step-4-check-the-compose-file).

### Step 4: Open port 443 in the host firewall

Allow TCP 443 from `192.168.1.31` and `192.168.1.32` to `192.168.1.20`, as described in [Install Tide with Docker](installation-docker.md#step-7-set-up-the-firewall). Make sure nothing else on the host uses port 443 on that address:

```sh
ss -tlnp 'sport = :443'
```

### Step 5: Check, then switch

```sh
docker compose config --quiet
docker compose run --rm --no-deps tide check
docker compose up -d --no-deps --force-recreate --pull never tide
docker compose logs --tail 30 tide
```

Then repeat the client checks: the new address (no port number), no certificate warning, sign-in, and a device that isn't on the list being refused. Remove the 8443 firewall rules afterwards.

### Rolling back (Docker)

```sh
cd /root/tide-rc8
cp compose.rc7.yaml compose.yaml
docker compose run --rm --no-deps tide check
docker compose up -d --no-deps --force-recreate --pull never tide
```

RC7 uses port 8443 again, so restore those firewall rules. If you changed settings or certificates, restore them from `/root/tide-etc-backup.tar` first.

When you no longer need the old image, remove it with `docker image rm tide:rc7`.

## Known limitations

- Packages and images are unsigned. A checksum in the same download only detects corruption. Always get the SHA-256 values separately.
- Updates cause a short outage of Tide (not of Proxmox).
- Automatic recovery reinstalls the previous package but doesn't restore settings. A power cut or an interrupted `dpkg` may need manual repair.
- Settings backups don't include certificates or keys.
- The **Updates & recovery** screen in Tide and the offline `updates.html` page only help you prepare these commands. They don't run anything on the server.
