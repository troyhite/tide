# Security and responsible disclosure

The signing key in `/var/lib/tide-ca` is secret. `tide-root.cer` is public, but verify its SHA-256 fingerprint independently before trusting it. Since RC9, the local root carries name constraints for the configured IP or DNS domain. Not all clients enforce constraints on trusted roots, so treat this as a broad trust decision. Remove trust immediately on suspected compromise. The QR only opens an address. Do not enter credentials until HTTPS validates.

Use the current private test build on a trusted management network. Do not expose Tide to the internet. Its gateway handles authentication and can see the credentials submitted to it. Treat the gateway as a management system, not a public website.

- Keep the original Proxmox console accessible. Use a separate account with read-only `PVEAuditor` privileges. For RC10 guest actions, add only `VM.PowerMgmt`, `VM.Config.Disk`, `VM.Config.Network` and, for disk growth, `Datastore.AllocateSpace`, scoped to disposable guests and their storage. Never use an administrator account. Do not bypass MFA or ignore certificate warnings.
- RC10 guest actions were validated offline only. Treat a Tide sign-in with action privileges as able to stop those guests.
- Keep the ZIP unchanged. Verify the full digest received independently before running any file. The one-time QA signature verifies integrity against a trusted key, not the publisher’s identity.
- Do not upload configurations, certificates, browser traces, backups, session cookies, tickets or raw logs. Even a configuration without secrets describes your private network.

**Suspect a vulnerability?** Stop using the affected build and contact the maintainer privately through the channel that provided your invitation. Send only the release identifier, affected feature, impact and a minimal description using invented names. Do not post details in public issues. If you suspect credential exposure, use independent direct access to follow your own incident-response process.
