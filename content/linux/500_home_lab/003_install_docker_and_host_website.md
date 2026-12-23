---
title: "website deploy into server docker"
date: 2026-12-24T20:00:00+06:00
weight: 503
draft: false
tags: ["advance", "linux", "home_lab"]
categories: ["linux"]
---

Docker Server: Deploy Your Website & Access All Wi-Fi Devices

{{< youtube Lxe2Mv5QExI >}}

## install docker command

**Prep docker install**

```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

```

<details> <summary> sudo tee explained </summary>

- Creates the file `/etc/apt/sources.list.d/docker.sources` using the modern **deb822** format (`sudo tee` is used because normal `>` redirection wouldn't have root permissions).
- **`Suites:`** dynamically reads your Debian codename (`trixie` for Debian 13) from `/etc/os-release` so the command works cleanly without hardcoding it.
- **`Components: stable`** pulls only tested, stable releases.
- **`Architectures:`** automatically detects your CPU architecture (e.g., `amd64` or `arm64`).
- **`Signed-By:`** tells `apt` to trust this repository _only_ if packages match the Docker key you just downloaded.

</details>
<br>

**Install the docker**

```bash
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Now check if everything is fine

1. `docker --version`
2. `docker compose version`
3. `sudo docker run hello-world`

### Add docker to the sudo user

Run `sudo usermod -aG docker $USER` and then
log out and login again.

## Deploy website

Move your website, replace `my_website` with your folder

```bash
scp -r my_website/ debian_lab:~/my_website
```

Then run

```bash
docker run -d \
  --name my-web \
  --restart unless-stopped \
  -p 8080:80 \
  -v ~/my_website:/usr/share/nginx/html:ro \
  nginx:alpine
```

Now check your server ip `ip a` and open in your desktop `server_ip:8080`.
You should see your website.

> firewall check if website doesn't show up

```bash
sudo ufw status
sudo ufw allow 8080/tcp
```

## SSH tunnel to access from all website

Replace with your server IP.

```bash
ssh -N -L 0.0.0.0:8080:192.168.122.180:8080 debian_lab@192.168.122.180
```

Now, find your main computer’s IP address using `ip a`. Then, use that IP address to connect.
