# Install Tide with Docker

**HTTPS on Docker:** choose Docker in the wizard. Enter the node certificate name explicitly. Use an existing certificate or [Certbot on a separate host](dns-and-certificates.md#optional-lets-encrypt-via-cloudflare-dns-01). Local CA generation and its timer are LXC features. Examples below use DNS; for IP mode use an IP SAN and substitute the exact listener address throughout.

This guide runs Tide 0.1.0~rc10 as a Docker container on a Linux machine that you already use for Docker. The recommended method is still [the Proxmox container (LXC)](installation-lxc.md). Choose Docker only if it suits you better. Don't run both for the same setup.

> **Release candidate.** Tide RC10 is a private test build. The Docker image has been checked by automated tests, but Tide has not been tested end-to-end on every Docker host, Linux distribution, or network. Keep your normal, direct Proxmox access open the whole time.

## Is Docker right for you?

Docker is a good fit only if **all** of these are true:

- [ ] You have a **Linux amd64** machine (64-bit Intel or AMD) with **Docker Engine** and **Docker Compose v2**. Check with `docker compose version`.
- [ ] It's **not** Docker Desktop on Windows or macOS. Tide needs *host networking* so that it can see each visitor's real IP address. Docker Desktop doesn't provide that in the same way.
- [ ] The machine is dedicated to a trusted, private purpose. It isn't shared with other people or exposed to the Internet.
- [ ] Nothing else on that machine uses port **443** on the address you will give Tide.
- [ ] You're comfortable with a root shell, file permissions, and your machine's firewall.

If any of these is not true, use the [LXC installation](installation-lxc.md).

## Where each command runs

| Label | Meaning |
| --- | --- |
| **Your computer** | A trusted laptop or desktop on your home network. |
| **Docker host** | A root shell (or `sudo`) on the Linux machine that runs Docker. |
| **Proxmox host** | A root shell on the Proxmox server (only needed to get its public certificate authority). |

There is no shell inside the Tide image. You can't "enter" the container, and you don't need to.

## The example network in this guide

| Role | Example name | Example address |
| --- | --- | --- |
| Docker host running Tide | `tide.home.arpa` | `192.168.1.20` |
| Proxmox host | `pve.home.arpa` | `192.168.1.10` |
| Allowed client 1 (laptop) | – | `192.168.1.31` |
| Allowed client 2 (phone) | – | `192.168.1.32` |

With Docker, Tide uses the Docker host's own address. `192.168.1.20` must be an address that is already assigned to that Linux machine.

## About host networking and port 443

Tide's compose file uses `network_mode: host`. This has two consequences:

- **Good:** Tide sees the real address of each visitor and can refuse anyone who isn't on your list.
- **Be aware:** The container shares the host's network interfaces. It can reach services on the host that listen only locally (on `127.0.0.1`). This is one reason the host should be dedicated and trusted.

RC10 serves HTTPS on the standard port, **443**. On Linux, a program that doesn't run as root needs a special permission to use a port below 1024. The RC10 compose file removes every Linux capability from the container and then adds back just one, **`NET_BIND_SERVICE`**. That capability is only the permission to use port 443. The container still runs as the unprivileged user `65532:65532`, with a read-only filesystem and `no-new-privileges`.

> **Known limitation.** Whether a non-root container actually receives `NET_BIND_SERVICE` can depend on your Docker Engine version and host settings. If Tide stops with `bind: permission denied`, see [Troubleshooting](troubleshooting.md#docker-messages). Don't work around it by running the container as root, adding `privileged: true`, adding other capabilities, or changing system-wide port settings on the host. Use the [LXC installation](installation-lxc.md) instead.

## Step 1: Verify the download

**Your computer:** Compare the ZIP's SHA-256 with the value the sender gave you over a separate channel:

```sh
sha256sum Tide-RC10-amd64.zip
```

If the values are different, stop. [Getting started](getting-started.md#before-opening-the-zip) has more detail. `START.md` inside the ZIP describes an optional extra signature check.

From the extracted ZIP you need:

- `tide-rc10-amd64.tar` and `tide-rc10-amd64.tar.sha256`
- `compose.yaml`
- `config.json` (made with `setup.html`, see [Getting started](getting-started.md))

## Step 2: Copy files to a root-only folder on the Docker host

**Docker host:**

```sh
install -d -m 0700 /root/tide-rc10
```

**Your computer** (replace `docker-host` with the host's name or address):

```sh
scp tide-rc10-amd64.tar tide-rc10-amd64.tar.sha256 compose.yaml config.json root@docker-host:/root/tide-rc10/
```

## Step 3: Load and check the image

This step doesn't use the Internet or any image registry.

**Docker host:**

```sh
cd /root/tide-rc10
sha256sum -c tide-rc10-amd64.tar.sha256
docker load -i tide-rc10-amd64.tar
docker run --rm --pull=never --network=none tide:rc10 version
```

The last command must print `0.1.0~rc10`. It runs with no network at all.

The image is very small. It contains only the Tide program (`/tide`), a license file, and an empty `/etc/tide` folder. It has no shell, no built-in settings, no keys, and no certificates. It runs as user `65532:65532`.

## Step 4: Check the compose file

Use the `compose.yaml` that came in the RC10 ZIP. Don't write your own from scratch. Open it and confirm these settings:

```sh
cat compose.yaml
```

You should see, among other lines:

- `image: tide:rc10`
- `network_mode: host`
- `user: "65532:65532"`
- `read_only: true`
- `cap_drop: [ALL]` and `NET_BIND_SERVICE` as the **only** added capability
- `no-new-privileges:true`
- a **read-only** bind mount of `/etc/tide`
- `restart: "no"`

If anything differs, or there are extra volumes, ports, or capabilities, stop and ask the sender before continuing. In particular, the file should have no `ports:` section. Host networking doesn't use one.

## Step 5: Create the settings folder

Tide reads its settings from `/etc/tide` on the Docker host. The container user has ID 65532. It needs to be able to read the files, and nobody else should.

**Docker host:** First check whether group ID 65532 already exists:

```sh
getent group 65532
```

- If this prints nothing, create a dedicated group:

  ```sh
  groupadd --system --gid 65532 tide
  ```

- If it prints a group, make sure that group exists only for this purpose and has no members. If it is used for something else, stop and ask for help.

If your Docker uses *user namespace remapping* (`userns-remap`), the container's ID 65532 maps to a different host ID. In that case, ask for help before continuing.

Now create the folder and move `config.json` into it:

```sh
install -d -m 0750 -o root -g 65532 /etc/tide
install -m 0640 -o root -g 65532 /root/tide-rc10/config.json /etc/tide/config.json
```

Check that `config.json` contains your values. `Listen` must be exactly one private IPv4 address assigned to this Docker host:

```json
{
  "Host": "tide.home.arpa",
  "Listen": "192.168.1.20",
  "NodeIP": "192.168.1.10",
  "NodeDNS": "pve.home.arpa",
  "Allow": ["192.168.1.31", "192.168.1.32"]
}
```

Confirm that the address really is on this host:

```sh
ip -4 addr | grep 192.168.1.20
```

## Step 6: Add DNS and certificate files

Follow [DNS names and certificates](dns-and-certificates.md) to make:

- `fullchain.pem`: the certificate for `tide.home.arpa` (followed by any intermediate certificates).
- `key.pem`: its private key, with no passphrase.
- `upstream-ca.pem`: the **public** certificate of the authority that signed your Proxmox certificate.

**Docker host:** Copy the three files to `/root/tide-rc10`, then install them in `/etc/tide` with the same ownership and permissions:

```sh
cd /root/tide-rc10
install -m 0640 -o root -g 65532 fullchain.pem /etc/tide/fullchain.pem
install -m 0640 -o root -g 65532 key.pem /etc/tide/key.pem
install -m 0640 -o root -g 65532 upstream-ca.pem /etc/tide/upstream-ca.pem
rm key.pem
ls -l /etc/tide
```

Each file should show `-rw-r-----  root 65532` (or `root tide`). Don't make the key readable by anyone else. Don't mount other secrets into the container, and never put passwords in `compose.yaml`. The mount is read-only, so you always change these files on the host.

## Step 7: Set up the firewall

With host networking, Docker's usual port publishing doesn't apply. Your **host firewall** decides who can reach port 443. Allow only:

| Direction | From | To | Port |
| --- | --- | --- | --- |
| In | `192.168.1.31`, `192.168.1.32` | `192.168.1.20` | TCP 443 |
| Out | `192.168.1.20` | Proxmox `192.168.1.10` | TCP 8006 |

Use the firewall tool you already manage on this host. For example, if the host already uses **ufw** with a default "deny incoming" policy:

```sh
ufw allow from 192.168.1.31 to 192.168.1.20 port 443 proto tcp
ufw allow from 192.168.1.32 to 192.168.1.20 port 443 proto tcp
ufw status numbered
```

Don't enable or reconfigure a firewall you don't understand on a remote machine. You could lock yourself out. Never forward port 443 to this host from your router.

## Step 8: Validate, then start

**Docker host:**

```sh
cd /root/tide-rc10
docker compose config --quiet
docker compose run --rm --no-deps tide check
```

`check` contacts your Proxmox host. A successful run ends with:

```text
Valid configuration, local certificate name and dates, verified upstream TLS, protected inventory. Check client trust and firewall separately.
```

If it fails, don't start Tide. See [Troubleshooting](troubleshooting.md#tide-check-messages).

When the check passes, start Tide:

```sh
docker compose up -d --pull never
docker compose logs --tail 30 tide
docker compose ps
```

The container should be listed as running, and the logs should show no errors.

## Step 9: Test from your client devices

On an allowed client, open:

```text
https://tide.home.arpa/app/
```

Then confirm:

1. There's no certificate warning.
2. You can sign in with the read-only account from [Proxmox permissions](proxmox-permissions.md).
3. An anonymous request returns `401`:

   ```sh
   curl -sS -o /dev/null -w '%{http_code}\n' https://tide.home.arpa/api2/json/cluster/resources
   ```

4. A device that isn't on the list can't connect.

## Day-to-day use

- **Tide doesn't start after a reboot or crash.** The compose file uses `restart: "no"` on purpose. When you want Tide, run `docker compose run --rm --no-deps tide check` and then `docker compose up -d --pull never` from `/root/tide-rc10`.
- **After changing a certificate or `config.json`:** run `check` again, then `docker compose restart tide`.
- **To stop Tide:** `docker compose down`. Your files in `/etc/tide` stay in place.
- **Don't use the Debian maintenance commands** (`tide update`, `tide rollback`, `tide backup`) with Docker. Updating works differently. See [Updating](updating.md#docker).

## Known limitations

- It requires Linux amd64. Docker Desktop, ARM hosts, bridge networking, port mappings, and reverse proxies aren't supported.
- Whether `NET_BIND_SERVICE` takes effect for a non-root container depends on your Docker Engine. See the note above.
- Host networking gives the container access to services on the host that listen locally.
- Certificates and firewall rules are managed by hand.
- The same sign-in and permission limits apply as for the LXC installation. See [Proxmox permissions](proxmox-permissions.md).

## Next steps

- [Set up your phone](mobile-setup.md)
- [Updating Tide](updating.md#docker)
- [Uninstalling Tide](uninstalling.md#docker)
- [Troubleshooting](troubleshooting.md)
