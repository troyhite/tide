# Release notes

## RC8 · private evaluation

- The gateway listens on the configured private address at standard HTTPS port 443. Enter just your Tide hostname. Reserve port 443 before installing.
- The offline browser walkthrough prepares the settings file. The server console is a separate confirmation step, not a remote web installer.
- The LXC path creates an isolated, unprivileged Debian container. DNS, certificates, the network interface and firewall remain operator decisions.
- Docker is an alternative, not a second required service.

**Limits:** No second-factor challenge support or guest writes in the dashboard. No verified clean install on a recipient’s Proxmox host or Docker daemon yet. This release is for new, isolated evaluations, not an automatic migration from an older gateway. Keep the previous service available until the new one is verified.
