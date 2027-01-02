# Release notes

## RC10 · guarded guest actions

- QEMU virtual machines and LXC containers: **start, shut down, reboot and force stop**.
- **Stopped guests only:** grow one existing disk by 1–16 GiB. No new disks, shrinking, moving or deleting.
- Stopped guests: **disconnect or reconnect an existing link only**. No adding, removing or re-addressing interfaces, and no bridge, VLAN, MAC or firewall changes.
- Every action asks you to type the guest's numeric ID before it is sent to Proxmox.
- The recommended account stays read-only (`PVEAuditor`). Actions work only if you deliberately grant a scoped role on specific disposable guests. See [Proxmox permissions](docs/proxmox-permissions.md#optional-guest-actions-rc10). Never use an administrator account.
- Anything outside this list remains a preview that saves nothing, or is unavailable.
- Download names follow the previous pattern: `Tide-RC10-amd64.zip`, `Tide-RC10-Handbook.pdf` and `Tide-RC10-verification.zip`.

**Validation limits:** RC10 was checked with offline automated tests only. Guest actions have **not** been exercised against a live Proxmox host, and no recipient installation has been verified. Try actions only on disposable guests, over private access, with direct Proxmox access available.

## RC9 · Smart HTTPS

- The offline setup guide now shows certificate instructions for one device at a time, including Galaxy and Pixel. The QR code opens the app; it does not install trust.

- Local LXC certificate creation, IP-only launch and verified default Proxmox certificate discovery.
- Optional guest renewal timer, certificate health in Updates & recovery and offline URL QR.
- Manual certificate import and a separate-host Certbot DNS-01 helper. No production DNS or ACME testing.
- New installs only; not a migration of existing trust. No physical-device trust or fresh remote host installation is claimed.

## RC8 · private evaluation

- The gateway listens on the configured private address at standard HTTPS port 443. Enter just your Tide hostname. Reserve port 443 before installing.
- The offline browser walkthrough prepares the settings file. The server console is a separate confirmation step, not a remote web installer.
- The LXC path creates an isolated, unprivileged Debian container. DNS, certificates, the network interface and firewall remain operator decisions.
- Docker is an alternative, not a second required service.

**Limits:** No second-factor challenge support or guest writes in the dashboard. No verified clean install on a recipient’s Proxmox host or Docker daemon yet. This release is for new, isolated evaluations, not an automatic migration from an older gateway. Keep the previous service available until the new one is verified.