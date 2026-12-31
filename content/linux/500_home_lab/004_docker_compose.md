---
title: "Docker compose"
date: 2026-12-31T20:00:00+06:00
weight: 504
draft: false
tags: ["advance", "linux", "home_lab", "docker"]
categories: ["linux"]
---

## Docker compose

Deploy website from local-host to server.

{{< youtube Ulc4FrW6X4E >}}

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    container_name: my_project
    ports:
      - "8080:80"
    volumes:
      - ./website:/usr/share/nginx/html:ro
```

### server Preparation

TO organize our project. We are going to put all our project inside `stacks`

```bash
sudo mkdir -p /opt/stacks/
sudo chown -R $USER:$USER /opt/stacks
cd /opt/stacks/
```

- `mkdir -p` creates `stacks` subfolder for persistent files if not exits.
- `chown -R $USER:$USER` gives your user ownership so that we don't need to use `sudo` edit files.

NOW we are going to move our project inside `/opt/stacks/`

**commands**

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose logs --tail 50 web

docker compose stop
docker compose start
docker compose restart

docker compose pull && docker compose up -d

docker compose down
docker compose down -v # remove the voliume as well
```

Full rebuild `docker compose up -d --build`
