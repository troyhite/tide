# Proxmox permissions for Tide

Tide doesn't have its own user accounts. You sign in with a normal Proxmox account, and Tide can see and do exactly what that account is allowed to. This makes the account the most important safety setting in your whole Tide setup.

This guide creates a dedicated **read-only** account called `tide@pve` with the built-in **`PVEAuditor`** role. This is the default and recommended setup for RC10.

RC10 adds a few [guest actions](#optional-guest-actions-rc10). They are **optional**, and they only work if you deliberately grant extra, narrowly scoped privileges on specific disposable guests. With `PVEAuditor` alone, Proxmox refuses every action.

## Why a read-only account matters

- With the default account, Tide can only look. RC10's guest actions are refused by Proxmox unless you grant the scoped privileges below. Edit screens outside those actions are previews that don't save anything.
- However, Tide is **not a server-side write blocker**. Don't rely on the app to protect your server.
- The real protection is Proxmox itself. An account with the `PVEAuditor` role can look, but Proxmox refuses any changes it tries to make.

Rules:

- **Never** sign in to Tide as `root@pam`, or with an administrator account or role (`Administrator`, `PVEAdmin`, `PVEVMAdmin` or similar).
- Only grant change privileges on guests you can afford to lose, and only the ones listed in [Optional guest actions](#optional-guest-actions-rc10).
- Use a **separate** account just for Tide, not your everyday admin account.
- Don't reuse a password you use anywhere else.

## Two-factor authentication (MFA)

Tide RC10 **doesn't support two-factor authentication**. Accounts that ask for a second factor (TOTP, WebAuthn, recovery keys, or Yubico) can't sign in to Tide.

- **Don't** turn off two-factor authentication on an existing account to make Tide work. Create the separate `tide@pve` account below instead.
- If your Proxmox realm *requires* two-factor authentication for everyone (a realm-wide setting), the `tide@pve` account won't be able to sign in. Don't change the realm setting for Tide. Ask the sender for advice.

Because the Tide account has no second factor, it's even more important that it stays read-only by default, that any extra privileges stay limited to disposable guests, and that Tide is reachable only from your own devices on your private network.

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
- The ACL list should show `tide@pve` with `PVEAuditor` on `/`. If you use [guest actions](#optional-guest-actions-rc10), the only other entries should be on the individual `/vms/ID` and `/storage/STORAGE` paths you chose.
- On `/`, the permissions list should contain only `.Audit` privileges (for example `Sys.Audit`, `VM.Audit`, and `Datastore.Audit`). If you see `VM.PowerMgmt`, `VM.Config.*`, `Datastore.Allocate`, `Datastore.AllocateSpace`, `Permissions.Modify`, or `Sys.Modify` at `/`, the account can change things everywhere. Fix this before using Tide.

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
- Preview screens (such as planning a restore or adding a new disk) never save anything, whatever the account can do. Only the [RC10 guest actions](#optional-guest-actions-rc10) send changes, and only when Proxmox allows them.

## Optional guest actions (RC10)

RC10 can send these requests to Proxmox for QEMU virtual machines and LXC containers:

| Action | Applies to | Proxmox privilege needed |
| --- | --- | --- |
| Start, shut down, reboot, force stop | Running or stopped guests, as appropriate | `VM.PowerMgmt` on `/vms/ID` |
| Grow an existing disk by 1–16 GiB | **Stopped** guests only | `VM.Config.Disk` on `/vms/ID`, plus `Datastore.AllocateSpace` on the disk's `/storage/STORAGE` |
| Disconnect or reconnect an existing network interface's link | **Stopped** guests only | `VM.Config.Network` on `/vms/ID` |

On desktop or phone, open the guest's tools and choose **Power**, **Grow disk** or **Network link**. If the page was reloaded, sign out and back in first. Review the target, type its ID and confirm once. If the outcome is unknown, check recent tasks and the guest directly before doing anything else. Disk growth may require a separate filesystem expansion inside the guest. A successful link change verifies configuration, not connectivity.

Nothing else changes. Tide can't create, delete, shrink, move or add disks, add or remove network interfaces, or change bridges, VLANs, MAC addresses or firewall rules. Before each action, Tide asks you to **type the guest's numeric ID**. Check that it is the guest you mean.

> **Validation limit.** RC10's actions were checked with offline automated tests only, not against a live Proxmox host. Force stop can lose unsaved data. Disconnecting a link can cut off access. Grow disks only after a backup you have tested. Never grant these privileges on the Tide guest itself, your router or firewall, a domain controller, storage servers, or any guest you can't rebuild.

### Grant actions on one disposable guest

Keep `PVEAuditor` on `/`. Then create one narrow role and add it only where you need it. Don't use built-in roles such as `PVEVMUser` or `PVEVMAdmin`; they contain much more.

**Proxmox host** (root shell). Replace `ID` with the disposable guest's number and `STORAGE` with the storage that holds the disk:

```sh
pveum role add TideGuestActions --privs "VM.PowerMgmt,VM.Config.Disk,VM.Config.Network"
pveum acl modify /vms/ID --users tide@pve --roles PVEAuditor,TideGuestActions --propagate 0
```

Leave out any privilege you don't need. For example, use only `VM.PowerMgmt` if you only want power controls.

Disk growth also needs space on the storage. Add this only if you will grow disks, preferably on a storage used only by disposable guests:

```sh
pveum role add TideDiskSpace --privs "Datastore.AllocateSpace"
pveum acl modify /storage/STORAGE --users tide@pve --roles PVEAuditor,TideDiskSpace --propagate 0
```

`PVEAuditor` is repeated on each path so Tide can still read that guest and storage.

Check the result:

```sh
pveum user permissions tide@pve --path /vms/ID
pveum user permissions tide@pve --path /
```

The guest path should show only audit privileges plus the ones you granted. `/` must still show only `.Audit` privileges. Never grant these roles on `/`, `/vms` or a pool with propagation.

### Remove actions again

```sh
pveum acl delete /vms/ID --users tide@pve --roles PVEAuditor,TideGuestActions
pveum acl delete /storage/STORAGE --users tide@pve --roles PVEAuditor,TideDiskSpace
```

Proxmox checks permissions on every request, so the change applies straight away. Delete the custom roles with `pveum role delete` once nothing uses them.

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
- RC10 guest actions are limited to the list above and were validated offline only.
