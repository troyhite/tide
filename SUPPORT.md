# Getting help

For HTTPS issues, include the selected mode, whether the error mentions gateway or upstream TLS, and whether it occurred before or after trust installation. Never send your certificate authority folder or DNS credentials.

Start with [Troubleshooting](docs/troubleshooting.md). If a step still fails, send this information privately to the person who provided the release:

- Tide version, installation method, CPU architecture and Proxmox VE or Docker version.
- The guide heading, what you expected and what happened instead.
- Whether direct Proxmox access still works, and whether the failure occurs before or after sign-in.
- A short, sanitized error message. Replace real hostnames and addresses with examples.

Do **not** send your settings, credentials, keys, session information, complete logs or unredacted screenshots. For security concerns, follow [Security](SECURITY.md).
