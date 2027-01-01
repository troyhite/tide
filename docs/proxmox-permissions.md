# Proxmox permissions for Tide

Tide doesn't have its own user accounts. You sign in with a normal Proxmox account, and Tide can see and do exactly what that account is allowed to. This makes the account the most important safety setting in your whole Tide setup.

This guide creates a dedicated **read-only** account called `tide@pve` with the built-in **`PVEAuditor`** role.

## Why a read-only account matters

- The Tide app doesn't offer changes to your guests. Its edit screens are previews that don't save anything.
- However, Tide is **not a server-side write blocker**. Don't rely on the app to protect your server.
- The real protection is Proxmox itself. An account with the `PVEAuditor` role can look, but Proxmox refuses any changes it tries to make.

Rules:

- **Never** sign in to Tide as `root@pam`, or with any account that can change things.
- Use a **separate** account just for Tide, not your everyday admin account.
- Don't reuse a password you use anywhere else.

## Two-factor authentication (MFA)

Tide RC8 **doesn't support two-factor authentication**. Accounts that ask for a second factor (TOTP, WebAuthn, recovery keys, or Yubico) can't sign in to Tide.

- **Don't** turn off two-factor authentication on an existing account to make Tide work. Create the separate `tide@pve` account below instead.
- If your Proxmox realm *requires* two-factor authentication for everyone (a realm-wide setting), the `tide@pve` account won't be able to sign in. Don't change the realm setting for Tide. Ask the sender for advice.

Because the Tide account has no second factor, it's even more important that it stays read-only and that Tide is reachable only from your own devices.

## Which realm?

Tide supports two types of sign-in (Proxmox calls them *realms*):

| Realm | Example | Recommended? |
| --- | --- | --- |
| **Proxmox VE authentication server** (`pve`) | `tide@pve` | **Yes.** The account exists only inside Proxmox. |
| **Linux PAM** (`pam`) | `tide@pam` | Works, but it needs a real Linux user on the host. Not recommended just for Tide. |

Other realms, such as LDAP, Active Directory, and OpenID Connect, aren't supported.

## Create the account (command line)

**Proxmox host** (root shell):

```sh
pveum user add tide@pve --comment "Tide read-only"
pveum passwd tide@pve
pveum acl modify / --users tide@pve --roles PVEAuditor --propagate 1
```

- The second command asks you to type a new password twice. Choose a long, unique one.
- The third command gives the account the `PVEAuditor` role on the whole server (`/`), including everything below it.

## Or create the account in the web interface

1. Go to **Datacenter → Permissions → Users → Add**.
2. Enter the user name `tide`, choose the realm **Proxmox VE authentication server**, set a password, and add a comment such as "Tide read-only". Leave **Enabled** ticked and leave the expiry empty (or set one if you prefer).
3. Go to **Datacenter → Permissions → Add → User Permission**.
4. Set **Path** to `/`, **User** to `tide@pve`, and **Role** to `PVEAuditor`, and leave **Propagate** ticked.

Don't add TFA for this user.

## Check the account

**Proxmox host:**

```sh
pveum user list
pveum acl list
pveum user permissions tide@pve --path /
```

- `tide@pve` should appear as enabled.
- The ACL list should show `tide@pve` with `PVEAuditor` on `/`, and no other roles.
- The permissions list should contain only `.Audit` privileges (for example `Sys.Audit`, `VM.Audit`, and `Datastore.Audit`). If you see anything like `VM.PowerMgmt`, `VM.Config.*`, `Datastore.Allocate`, or `Sys.Modify`, the account can make changes. Fix this before using Tide.

If `tide@pve` is in a group (**Datacenter → Permissions → Groups**), check that the group doesn't grant extra roles either.

## Signing in to Tide

On Tide's sign-in page, enter:

- **User name:** `tide`
- **Realm:** Proxmox VE authentication server
- **Password:** the password you set

[Getting started](getting-started.md#what-success-looks-like) describes what a successful first sign-in looks like.

## What a read-only account can and can't see

`PVEAuditor` can read most of the information Tide shows, such as nodes, guests, storage, tasks, and configuration. Be aware of the following:

- It can read guest configurations, task logs, and other details. Treat the Tide account password as sensitive, even though it can't make changes.
- Some screens may be empty or show a permission message, because some Proxmox information needs more than read access. This is expected. Don't give the account more rights to "fix" it.
- Preview screens (such as planning a restore or adding a disk) never save anything, whatever the account can do.

## Limiting the account further (optional)

You can give `PVEAuditor` on a smaller path instead of `/`, such as `/vms/...` or `/storage/...`. Tide will then show less. This hasn't been tested with every Tide screen.

## Changing the password or removing the account

**Proxmox host:**

```sh
# Change the password
pveum passwd tide@pve

# Turn the account off without deleting it
pveum user modify tide@pve --enable 0

# Remove the account completely (see Uninstalling)
pveum user delete tide@pve
```

An existing Tide sign-in may keep working until its Proxmox ticket expires (normally about two hours). To cut off access straight away, disable the account **and** stop Tide.

## Known limitations

- There's no two-factor authentication.
- Only the PAM and PVE realms work. API tokens can't be used on Tide's sign-in page.
- Tide isn't a server-side write blocker. The account's Proxmox permissions are the real limit.
