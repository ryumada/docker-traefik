# Docker Traefik Boilerplate

A production-ready [Traefik v3](https://traefik.io/) boilerplate using Docker Compose. This setup serves as a central reverse proxy for your Docker containers, featuring automatic SSL/TLS certificates via Let's Encrypt and a secure built-in dashboard.

## Features

- **Automatic Let's Encrypt SSL/TLS** configuration (HTTP-01 challenge).
- **Secure Dashboard** protected by Basic Authentication.
- **Centralized Docker Network** (`proxy`) for seamless container routing.
- **Persistent Certificate Storage** using a Docker Named Volume.

---

## Prerequisites

- Local machine or server running [Docker](https://docs.docker.com/engine/install/) and [Docker Compose configuration](https://docs.docker.com/compose/install/).
- Ports `80` and `443` open and unassigned on your host.
- A registered domain name pointing to your server's IP address (if using Let's Encrypt).

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ryumada/docker-traefik.git
   cd docker-traefik
   ```

2. **Configure your environment variables:**
   ```bash
   cp .env.example .env
   ```
   Open the `.env` file and configure your email and dashboard credentials (see the Configuration section below).

3. **Start the proxy container:**
   ```bash
   docker compose up -d
   ```

4. **Verify it is running:**
   Navigate to the host domain you set in your `DASHBOARD_HOST` via `https://` to access the Traefik dashboard.

---

## Configuration

Your stack relies on the `.env` file for core settings.

### Key Environment Variables

- `VERSION`: Traefik Docker image version (Default: `v3.1`).
- `LOG_LEVEL`: Adjust logging verbosity (`INFO`, `DEBUG`, `ERROR`).
- `ACME_EMAIL`: The email address associated with your Let's Encrypt SSL certificates (required for recovery/expiry notifications).
- `ENABLE_TRAEFIK_DASHBOARD`: Set to `true` to enable the Traefik web interface.
- `DASHBOARD_HOST`: The domain mapped to your dashboard (e.g., `traefik.yourdomain.com`).

### Generating a Dashboard Password
To construct a secure Basic Auth password for `DASHBOARD_PASSWORD`, you must use a bcrypt hash. Docker Compose requires you to escape `$` symbols with `$$`.

You can generate a valid Docker Compose string using `htpasswd` or `echo`:
```bash
echo $(htpasswd -nB admin) | sed -e s/\\$/\\$\\$/g
```
Place the output directly into the `DASHBOARD_PASSWORD` variable in your `.env`.

*(Note: The default password provided in `.env.example` is `password` for the user `admin`).*

---

## Connecting Other Applications

> Before you setup the Traefik labels, please point your domain or subdomain to the IP address of the server where Traefik is running.

This proxy creates an external-facing network called `proxy`. Other Docker Compose projects on your server can route traffic through Traefik by doing two things:
1. Attaching to the `proxy` external network.
2. Specifying Traefik routing rules via container `labels`.

**Example Service Setup (`docker-compose.yml`):**
```yaml
services:
  my-web-app:
    image: nginx:alpine
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`app.yourdomain.com`)"
      - "traefik.http.routers.myapp.entrypoints=websecure"
      - "traefik.http.routers.myapp.tls.certresolver=myresolver"

networks:
  proxy:
    name: proxy
    external: true
```

---

## Certificate Storage Info
The `acme.json` file which holds your SSL certificates is stored safely within the `traefik_certs_data` Docker named volume. You do not need to manually configure file permissions.

---

Copyright © 2026 ryumada. All Rights Reserved.

Licensed under the [MIT](LICENSE) license.
