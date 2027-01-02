# Updating Tide

**RC10 is for a new, isolated evaluation.** Do not run the guest creation script inside a working gateway. Upgrading a binary alone does not create a local authority or change certificate trust. Older configurations may require DNS, a different listener port or different validation. Keep independent Proxmox access and plan an interruption before switching. RC10 adds optional [guest actions](proxmox-permissions.md#optional-guest-actions-rc10); updating does not grant any privileges, so the `PVEAuditor` account stays read-only until you deliberately add scoped privileges on disposable guests.

## Before changing versions

1. Record the current URL, active version, service state, port, client restrictions and recovery path. Preserve the exact working package or image and configuration. Check the [new ZIP independently](getting-started.md#before-opening-the-zip); a QA signature on the ZIP is not a publisher signature on the package or image.
2. Protect `/etc/tide` and, for local issuance, `/var/lib/tide-ca` together in encrypted offline storage. Verify you can recover the files. Never post backups. Settings-only backup omits keys, trusted authorities and the renewal timer state.
3. Prefer a [fresh LXC](installation-lxc.md) on a different reserved IP. Use a new root-only staging directory with exactly one Debian package. Do not put rollback packages in that installer directory. Keep the original guest intact. Do not reuse an active IP or DNS record.
4. Verify the new HTTPS identity and fingerprint separately. Confirm anonymous denial, allowed login, inventory, sign-out and refusal of a disallowed client. Verify the old endpoint remains available for rollback. Never run two installations with the same identity.

## LXC container

**In the guest, not the Proxmox shell:** check `tide version`, `tide check` and `systemctl is-active tide`. Record `systemctl is-enabled tide-renew.timer` and `systemctl is-active tide-renew.timer` separately. If active, run `systemctl stop tide-renew.timer` and confirm the renewal service has finished. Back up settings with `tide backup /root/tide-settings-$(date +%Y%m%d-%H%M%S).json`.

**Updates & recovery** displays the expiry of the certificate loaded by the running gateway. The package comparison prepares console commands only. For compatible same-configuration releases, follow `INSTALL.md` inside the verified ZIP using both verified packages in a separate maintenance folder. Do not use an in-place downgrade with IP-only settings on a DNS-only release. For certificate rotation alone use [renewal](dns-and-certificates.md#renewing-certificates), not a package change.

### Manual recovery (LXC)

For a separate evaluation, disconnect the new guest and return clients to the original verified address. Remove the new root from client trust stores if retiring that authority. For a failed maintenance operation, use the guest console. Inspect `systemctl status tide` and `journalctl -u tide.service` privately. Never delete a lock while an operation might still be active.

Stop Tide before restoring a matching package, settings and protected certificate files. Check root-only permissions, run `systemctl daemon-reload`, then `tide check`. Only after success run `systemctl start tide`. Confirm the expected fingerprint and expiry, login and access restrictions before restoring any previously approved timer state. If trust is uncertain, stop and provision a new identity instead.

## Docker

**On the Docker host:** record the actual current Compose project directory, project name, image tag and digest. Use `docker compose ls` to find them. Save the current Compose file from that directory and retain the original image and protected settings. Use the same explicit project name or options as the original deployment. Do not assume the new download directory is the old project.

Load and verify the new image per [Docker installation](installation-docker.md). In the new directory run `docker compose config --quiet`. From the original directory, after approving downtime, run `docker compose down` for **that Tide project only**. Confirm the address and port are free. In the new directory run `docker compose run --rm --no-deps tide check` and, only on success, `docker compose up -d --pull never`. Repeat the browser and firewall checks. Do not weaken host port policy if the non-root process cannot bind 443.

### Rolling back (Docker)

Stop the new project from its own directory. Restore the original settings, matching certificates and permissions. In the original project directory check the saved configuration and image, run the original check, then start that project with `docker compose up -d --pull never`. Recheck browser trust and access. Keep recovery files until the owner accepts the result.
