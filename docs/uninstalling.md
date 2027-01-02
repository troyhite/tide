# Uninstalling Tide

**Android:** Search Settings for **Trusted credentials → User**. Remove only the Tide root that matches the saved fingerprint, not all credentials. Removing a Home screen icon does not remove trust.

**Local HTTPS:** before retiring the guest, record the verified fingerprint, disable `tide-renew.timer` if enabled and remove that exact root from every client trust store. Protect or securely retire `/var/lib/tide-ca` and any copies in backups, not just `/etc/tide`. Retire a dedicated DNS credential and Certbot lineage separately only if not used elsewhere. Removing a guest does not remove trust on phones or computers.

Tide doesn't change Proxmox itself, so removing it is straightforward. This guide removes Tide, together with the account, DNS name, firewall rules, and certificates you set up for it. Use the [LXC](#lxc-container) or [Docker](#docker) section, then work through [Clean up the rest](#clean-up-the-rest).

> **Before you start:** If you might want Tide again, keep a private copy of your settings and certificate files first. See [Updating](updating.md#before-changing-versions). Removing the container or the files can't be undone.

## LXC container

### Option A: Remove the whole container (recommended)

**Proxmox host:** First make **sure** you have the right container. The installer gave it a name starting with `tide-` and the features shown below:

```sh
pct list
pct config CTID
```

Check for:

- `hostname: tide-` followed by random letters and numbers
- `memory: 512`, `cores: 1`, `unprivileged: 1`
- a single 4 GiB `rootfs`
- the one network card you added (`net0`)

If anything is different (for example, there are extra disks or mount points), **stop**. The container may have been changed or reused. Check it carefully in the web interface before removing anything.

When you're certain, run:

```sh
pct stop CTID
pct destroy CTID
```

`pct destroy` deletes the container and its disk permanently. If you added the container to backup jobs, replication, or HA, either remove it there first or use `pct destroy CTID --purge`, which also removes it from those.

If you used the Proxmox firewall, delete the container's firewall file if it's still there:

```sh
ls /etc/pve/firewall/CTID.fw && rm /etc/pve/firewall/CTID.fw
```

Finally, delete the installation folder on the host, including any packages and settings you copied there:

```sh
rm -r /root/tide-rc10
```

### Option B: Remove only the Tide package from the container

Use this if you want to keep the container for some reason.

**Tide container** (`pct enter CTID`):

```sh
systemctl disable --now tide
apt remove tide-pve
systemctl daemon-reload
```

This leaves `/etc/tide` in place, including your settings, certificates, and private key. Those files are yours to manage. When you no longer need them, delete them:

```sh
rm -r /etc/tide
```

## Docker

**Docker host:**

```sh
cd /root/tide-rc10
docker compose down
docker image rm tide:rc10
docker image ls 'tide'
```

Also remove any older images listed (for example, `docker image rm tide:rc7`).

Your settings, certificates, and private key are still in `/etc/tide` on the host. When you no longer need them, remove them, along with the installation folder and any backups:

```sh
rm -r /etc/tide /root/tide-rc10
rm -f /root/tide-etc-backup.tar
```

If you created the `tide` group (GID 65532) only for Tide, remove it:

```sh
getent group 65532
groupdel tide
```

Then remove the host firewall rules you added for TCP 443. For example, with ufw, run `ufw status numbered` and then `ufw delete NUMBER` for each Tide rule.

## Clean up the rest

Work through this list whichever installation you used.

- [ ] **Proxmox account.** On the Proxmox host, run `pveum user delete tide@pve` (deleting the account also removes its permissions). Check with `pveum acl list`. If you created the RC10 action roles, remove them with `pveum role delete TideGuestActions` and `pveum role delete TideDiskSpace`.
- [ ] **Firewall.** Remove rules for Tide on your router or firewall: TCP 443 (and 8443 if you came from RC7) to `192.168.1.20`, and TCP 8006 from `192.168.1.20` to `192.168.1.10`.
- [ ] **DNS.** Delete the `tide.home.arpa` record, and any hosts-file entries you added.
- [ ] **DHCP.** If you reserved addresses just for Tide (for example for `192.168.1.32`), you can release them.
- [ ] **Devices.** Delete Tide home-screen icons and bookmarks. Find **Tide local root** followed by a unique suffix (or **Tide Home CA** for the manual example). Match the recorded SHA-256 fingerprint before removing trust. Never remove a shared authority. See [device trust](dns-and-certificates.md#trust-the-authority-on-your-devices).
- [ ] **Certificate authority.** After removing client trust, retire any dedicated signing keys, including encrypted copies of `/var/lib/tide-ca`. Never delete a shared authority.
- [ ] **Downloads.** Delete the ZIP, packages, and `config.json` from your computer, unless you're keeping them to reinstall.

Nothing needs to be undone on the Proxmox host's own settings or web interface. Tide never installed or edited files there.