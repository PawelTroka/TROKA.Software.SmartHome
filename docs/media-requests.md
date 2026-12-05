# Movie and TV requests with Seerr

Seerr gives household members a mobile-friendly catalogue and a **Request**
button. Approved movies go to Radarr; TV requests go to Sonarr. This stack uses
the official `ghcr.io/seerr-team/seerr:v3.5.2` image and the existing
`traefik_proxy` network. The existing Ombi service has separate configuration
and request history; this addition does not migrate that data.

The intended shared address is `https://requests.${DOMAINNAME}`
(`https://requests.troka.software` for the usual domain). DNS, TLS, Seerr's
initial setup, and user accounts require configuration on the home server.
Adding this Compose service alone does not complete those steps.

## 1. Prepare persistent storage and start privately

Use the checkout containing the production `docker-compose.yaml` and `.env`
(documented elsewhere in this repository as `/app/homeserver`). The existing
stack must have its `traefik_proxy` network and media services running.

Seerr uses these values from the local `.env`:

| Variable | Purpose / default |
| --- | --- |
| `HOMESERVERDIR` | Existing configuration directory; data goes in its `seerr` subdirectory. |
| `PUID`, `PGID` | Existing numeric UID and GID; passed through Compose's `user` setting. |
| `TZ` | Existing timezone, with `Europe/Warsaw` as the fallback. |
| `DOMAINNAME` | Existing domain used by the HTTPS route. |
| `SEERR_PORT` | Optional host port; defaults to `5055`, bound to `127.0.0.1`. |
| `SEERR_ENABLE_PROXY` | Optional; defaults to `false`. Set to `true` after completing private setup. |

The official image does not implement LinuxServer-style `PUID`/`PGID`
environment variables. Compose runs its process as the selected UID/GID, so
the bind-mounted directory must be writable by that identity. SQLite settings,
users, request history, and service credentials persist under `/app/config`.

Export **only** `HOMESERVERDIR`, `PUID`, and `PGID` into your shell using the
same values as your existing `.env`; Compose loading `.env` does not export
them into the shell. Then run:

```sh
sudo install -d -m 0700 \
  -o "${PUID:?export PUID from the local .env}" \
  -g "${PGID:?export PGID from the local .env}" \
  "${HOMESERVERDIR:?export HOMESERVERDIR from the local .env}/seerr"
docker compose config --quiet
docker compose pull seerr
docker compose up -d --no-deps seerr
docker inspect --format '{{.State.Health.Status}}' seerr
```

Wait for `healthy`. If it stays unhealthy, inspect `docker compose logs --tail
100 seerr`, checking directory ownership and the health-check response. Keep
`SEERR_ENABLE_PROXY=false` during this initial setup so the first owner account
is created privately.

From your computer, open an SSH tunnel to the server (replace the login and
host; adjust the destination port if you changed `SEERR_PORT`):

```sh
ssh -N -L 5055:127.0.0.1:5055 your-user@your-server
```

Keep the tunnel open and visit `http://localhost:5055` in that computer's
browser. The published port is loopback-only; a phone on the LAN cannot reach
it directly by using the server's IP address.

## 2. Connect the media library and request services

Complete the owner-account setup using **one** of the existing media servers:
Plex or Jellyfin, according to which library you actually watch. Seerr supports
one media-server integration at a time. Select the intended Movies and TV
libraries and run the initial library scan.

These are container-network addresses, reachable from Seerr:

| Service | Hostname | Port | Scheme / relevant path |
| --- | --- | --- | --- |
| Plex | `plexms` | `32400` | HTTP (`http://plexms:32400`) |
| Jellyfin | `jellyfin` | `8096` | HTTP (`http://jellyfin:8096`) |
| Radarr | `radarr` | `7878` | HTTP; root folder `/movies` |
| Sonarr | `sonarr` | `8989` | HTTP; root folder `/tv` |

In **Settings → Services**, add Radarr and Sonarr. For each:

1. Use the internal hostname and container port above, with SSL disabled.
   `localhost` would point at Seerr itself. Leave URL Base empty unless that
   service has a base URL configured; if it does, copy the exact value.
2. Obtain its API key from **Settings → General → Security** in Radarr/Sonarr
   and enter it in Seerr's UI. These keys stay in the ignored runtime data.
3. Test the connection, fetch profiles/folders, and select the existing quality
   profile and the root folder shown above. Configure Radarr's minimum
   availability to match the desired release policy.
4. Mark the service as **Default**, enable scanning for existing media, and
   enable **Automatic Search** so approved requests begin a search.

The folder paths are interpreted by Radarr/Sonarr. Seerr needs only its own
configuration mount; it accesses the media services through their APIs.
Download clients and indexers continue to be configured in Radarr/Sonarr.

For a single Radarr or Sonarr instance, leave **4K Server** unchecked, even if
the chosen quality profile allows 2160p. That option is for separate standard
and 4K instances. Requested content must still be available through the
existing acquisition setup before it can appear in the library.

## 3. Create the household request account

Under **Users → Create Local User**, create a separate email/password account
and leave **Enable Local Sign-In** enabled. A manually chosen password avoids
requiring email delivery during setup. Media-server sign-in is also supported.

For the girlfriend's account, enable **Request** and **Auto-Approve**. This
allows movie and TV requests to be processed immediately. Leave administrative
permissions, **Manage Users**, **Manage Requests**, and **Advanced Requests**
off so the saved service defaults are used. **View Requests** is optional: it
allows seeing other users' requests. Set a per-user request limit if desired.

Keep the defaults for new users more restrictive: enable **Request**, then
grant **Auto-Approve** individually to trusted household members. If you only
want explicitly created accounts to enter, disable **Enable New
Plex/Jellyfin/Emby Sign-In** in **Settings → Users**.

**Auto-Request** is a different feature: it imports a Plex user's watchlist.
It is not needed for the Request button and is unavailable for local accounts.
Likewise, separate **Request 4K**/**Auto-Approve 4K** permissions are only
relevant when separate 4K services have been configured.

## 4. Enable HTTPS sharing

Ensure `requests.${DOMAINNAME}` resolves to the same ingress as the other
home-server routes and has valid HTTPS coverage in the existing Traefik /
Cloudflare setup. Check the host-local Traefik configuration and certificate
settings; repository labels do not create DNS records or certificates.
See [external service settings](external-services.md) for existing edge policy.

The service uses this repository's **Traefik v1** labels. Seerr requires a
dedicated hostname; a `/seerr` path prefix is not an officially supported base
URL. Set **Settings → General → Application URL** to the real HTTPS address.
Enable **Settings → Network → Enable Proxy Support** for the trusted Traefik
proxy so Seerr can use the forwarded client addresses.

After the owner and household accounts are ready, add this to the local `.env`:

```dotenv
SEERR_ENABLE_PROXY=true
```

Apply the label change to Seerr only:

```sh
docker compose config --quiet
docker compose up -d --no-deps seerr
```

Open the HTTPS address in a private browser window. Verify it shows the login
page, sign in as the household user, and make one intended movie or season
request. Confirm it appears in the correct Radarr/Sonarr instance with the
chosen profile and folder. Once imported, confirm Seerr reports it available.
Share this portal address and the household login with its owner.

For phone use, add the HTTPS page to the home screen. Optionally enable **Web
Push** in **Settings → Notifications**, then enable it in the household user's
notification settings. Email notifications/password resets additionally need
configured SMTP delivery and the correct Application URL.

## Maintenance and recovery

`seerr/` is ignored by Git because it contains credentials and mutable data.
Back up the entire `${HOMESERVERDIR}/seerr` directory to encrypted off-host
storage. For a consistent filesystem copy, stop only Seerr, copy the directory,
and start it again with `docker compose start seerr`.

Before changing the image version, take that backup and record the old image
reference. Apply updates with `docker compose pull seerr` followed by
`docker compose up -d --no-deps seerr`. To roll back a database-changing upgrade,
restore the matching data backup as well as the old image, keeping ownership
aligned with `PUID`/`PGID`.

To withdraw the shared portal, set `SEERR_ENABLE_PROXY=false` and recreate only
Seerr. To disable the service entirely, use `docker compose stop seerr` and
retain its data. A container health check confirms the web process responds;
the request-to-library check above verifies the integration.

## Upstream references

- [Seerr v3.5.2 release](https://github.com/seerr-team/seerr/releases/tag/v3.5.2)
- [Docker installation and process identity](https://docs.seerr.dev/getting-started/docker/)
- [Reverse proxy and subdomain support](https://docs.seerr.dev/extending-seerr/reverse-proxy/)
- [Proxy support settings](https://docs.seerr.dev/using-seerr/settings/network/)
- [Sonarr/Radarr settings](https://docs.seerr.dev/using-seerr/settings/services/)
- [Adding users](https://docs.seerr.dev/using-seerr/users/adding-users/)
- [User settings](https://docs.seerr.dev/using-seerr/settings/users/)
- [Web push notifications](https://docs.seerr.dev/using-seerr/notifications/webpush/)
