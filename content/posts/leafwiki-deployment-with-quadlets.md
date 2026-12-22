+++
title = "LeafWiki deployment with Quadlets"
date = "2026-12-22 15:01:28"

[taxonomies]
tags = ["podman", "quadlets", "leafwiki"]
+++

Sometimes, I need to write documentation somewhere without editing Markdown files manually and managing them with Git. The amount of information & processes that I either come across or solve is too much to remember, and structuring everying into neat blog posts simply takes too much time.

Most wiki solutions out there such as [Outline](https://www.getoutline.com/) or [Docmost](https://docmost.com/) are too heavy (I really don't need `redis`, `postgres`, and an HTTPS reverse proxy to manage an internal wiki). [DokuWiki](https://www.dokuwiki.org/dokuwiki) is outta the 2000s, and [BookStack](https://www.bookstackapp.com/) also seems excessive (and I'm not feeling hot about the PHP codebase given PHP2Shell is [still causing headaches](https://www.php.net/archive/2026.php#2026-12-17-1)).

I came across a couple excellent lightweight, self-hosted personal wiki/engineering notebook solutions: [LeafWiki](https://leafwiki.com/) and [LeoMoon Wiki-Go](https://wikigo.leomoon.com/).

This post is a good rundown of what it takes to set up a fairly simply application (LeafWiki) with Podman Quadlets (rootless, of course).


## Docker Compose to Quadlets

The official [Compose file](https://github.com/perber/leafwiki#docker-compose) is very simple, and a perfect use case.

```yaml,name=compose.yaml
services:
  leafwiki:
    image: ghcr.io/perber/leafwiki:latest
    container_name: leafwiki
    user: 1000:1000
    ports:
      - "8080:8080"
    environment:
      - LEAFWIKI_JWT_SECRET=yourSecret
      - LEAFWIKI_ADMIN_PASSWORD=yourPassword
      - LEAFWIKI_ALLOW_INSECURE=true  # Required for plain HTTP. Omit for HTTPS (ensure `X-Forwarded-Proto: https` is forwarded).
    volumes:
      - ${HOME}/leafwiki-data:/app/data
    restart: unless-stopped
```

There are only 3 Podman components that need to be configured:

1. The container quadlet
2. The volume quadlet
3. The Podman secrets (created manually in the next section)

```ini,name=leafwiki.quadlets
# Minimal, personal wiki/engineering notebook
# Website: https://leafwiki.com/
# Github: https://github.com/perber/leafwiki

# FileName=leafwiki
[Unit]
Description=LeafWiki
Documentation=https://github.com/perber/leafwiki

[Container]
Image=ghcr.io/perber/leafwiki:v0.15.2
User=1000:1000
PublishPort=8080:8080/tcp

# Mandatory secrets
Secret=leafwiki-admin-password,type=env,target=LEAFWIKI_ADMIN_PASSWORD
Secret=leafwiki-jwt-secret,type=env,target=LEAFWIKI_JWT_SECRET

# Allow plain HTTP access
Environment=LEAFWIKI_ALLOW_INSECURE=true

# Data volume
Volume=leafwiki-data.volume:/app/data:Z

[Service]
Restart=on-failure

[Install]
WantedBy=default.target
---

# FileName=leafwiki-data
[Volume]
---
```


## Create Podman Secrets

The secrets need to be created manually outside of the Quadlets file. First, I set them as environment variables:

```bash
export LEAFWIKI_ADMIN_PASSWORD='<password>'
export LEAFWIKI_JWT_SECRET='<secret>'
```

Then, the secrets can be created as a environment variables with `--env=true`:

```bash
podman secret create --env=true leafwiki-admin-password LEAFWIKI_ADMIN_PASSWORD
podman secret create --env=true leafwiki-jwt-secret LEAFWIKI_JWT_SECRET
```

> [!TIP]
> Technically you can do this all in one line (no lingering variables in your shell) with:
> ```bash
> $ LEAFWIKI_ADMIN_PASSWORD='<password>' podman secret create...
> ```

They can be listed with:

```bash
[podrunner@argus]~% podman secret list
ID                         NAME                     DRIVER      CREATED            UPDATED
9ab543bb23d430890858a5718  leafwiki-admin-password  file        About an hour ago  About an hour ago
2cfc4c1978fbf5d2e71866d5a  leafwiki-jwt-secret      file        About an hour ago  About an hour ago
```


## Deployment

> [!NOTE]
> To manage the Quadlet deployment, I'm using the shell aliases I [created here](@/posts/exploring-podman-part-2-quadlets.md#aliases)

Installation and activation look like this:

```bash
# 'Install' the quadlets
[podrunner@argus]~% q.install quadlets/leafwiki.quadlets
/home/podrunner/.config/containers/systemd/leafwiki.container
/home/podrunner/.config/containers/systemd/leafwiki-data.volume

# List them to get their .service names
[podrunner@argus]~% q.list --filter name=leafwiki*
inactive/dead    - leafwiki-data.volume -> leafwiki-data-volume.service
inactive/dead    - leafwiki.container -> leafwiki.service

# Manually start them
[podrunner@argus]~% q.start leafwiki-data-volume.service leafwiki.service

# List them again to see their status change
[podrunner@argus]~% q.list --filter name=leafwiki*
inactive/dead    - leafwiki-data.volume -> leafwiki-data-volume.service
active/running   - leafwiki.container -> leafwiki.service
```

Make sure to open the target port in your firewall (done with an admin user with `sudo` access):

```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent 
```

And you will see the running site:

![leafwiki-webpage](/assets/leafwiki-deployment-with-quadlets/leafwiki.png)


## Manual Volume Backup

LeafWiki already has a backup functionality in the app, but if you want to export the Podman volume directly, you can run this:

```bash
podman volume export systemd-leafwiki-data --output leafwiki-data-volume.tar
```

Importing back into another existing volume is as simple as:

```bash
podman volume import leafwiki-data-restore leafwiki-data-volume.tar
```

---

## Resources

- [LeafWiki](https://leafwiki.com/)
- [LeafWiki Github](https://github.com/perber/leafwiki)
- [devedge Quadlet shell aliases](@/posts/exploring-podman-part-2-quadlets.md#aliases)

---

_A careful observer may have noticed that at no point was this post listed in my [active projects](/activity-status/)... I certainly have a problem with chasing shiny new things before completing the old ones..._
