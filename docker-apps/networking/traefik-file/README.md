# Traefik (file provider)

Traefik for a small host that only needs HTTPS in front of a few apps on the
host itself, such as a Raspberry Pi running Pi-hole and UpSnap. Unlike
[networking/traefik](../traefik):

- **No Docker socket and no Docker provider.** Routes come only from YAML
  files in `${WORKDIR}/config` (Traefik's
  [file provider](https://doc.traefik.io/traefik/providers/file/)), which
  Traefik reloads when they change.
- **Host network, apps by HTTPS only.** It serves them on `TRAEFIK_HTTPS_PORT`
  (443 by default). Backends are reached on the host, for example
  `http://127.0.0.1:8090`.
- **Plain HTTP only redirects.** `TRAEFIK_HTTP_LISTEN` answers every request
  with a redirect to `https://`. By default it is `127.0.0.1:8880`, out of the
  way, so another app can keep port 80; set `:80` once that port is free.
- **No dashboard.** The API is off.
- **A memory cap that works without cgroups.** `GOMEMLIMIT` (48 MiB by
  default, `TRAEFIK_GOMEMLIMIT`) is Go's own soft limit: the runtime collects
  garbage harder as it nears it. A Docker memory limit needs the kernel's
  memory cgroup, which some Raspberry Pi firmware turns off.

## Environment

| Variable | Required | Meaning |
| --- | --- | --- |
| `WORKDIR` | yes | Folder with `config/` (the route files) and `certs/` (the ACME account and certificates) |
| `CF_DNS_API_TOKEN` | yes | Cloudflare API token with *Zone → DNS → Edit* on the zone |
| `CF_API_EMAIL` | yes | Email for the Let's Encrypt account |
| `TRAEFIK_HTTPS_PORT` | no | Port to listen on, default `443` |
| `TRAEFIK_HTTP_LISTEN` | no | Address and port of the redirect to HTTPS, default `127.0.0.1:8880`; `:80` for the whole network |
| `TRAEFIK_GOMEMLIMIT` | no | Go soft memory limit, default `48MiB` |

## A route file

`${WORKDIR}/config/routes.yml`, for an app listening on `127.0.0.1:8090`
under `app.example.com`, with one wildcard certificate for the host's names:

```yaml
http:
  routers:
    app:
      rule: Host(`app.example.com`)
      entryPoints: [https]
      service: app
      tls:
        certResolver: cloudflare
        domains:
          - main: example.com
            sans: ['*.example.com']
  services:
    app:
      loadBalancer:
        servers:
          - url: http://127.0.0.1:8090
```

Then `docker compose config` and `docker compose up -d`. After an edit to the
static config inside `docker-compose.yaml`, add `--force-recreate`: Compose
does not notice a change there by itself (a changed port variable it does).
