---
title: "Headless server + ssh"
date: 2026-12-17T20:00:00+06:00
weight: 502
draft: true
tags: ["advance", "linux", "home_lab"]
categories: ["linux"]
---

## Server setup

Debian Headless Server Install for Beginners

{{< youtube 8zglV_OiaIE >}}

## SSH

Connect Your PC to a Linux Server (No Passwords + File Sharing)

{{< youtube Li4VszM8g6k >}}

Check ssh `ssh -V`

2. install ssh

`sudo apt update && sudo apt install -y openssh-server`
`sudo systemctl status ssh`

Enable ssh `sudo systemctl enable --now ssh`
