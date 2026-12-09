---
title: "Automatic Git Identity Switching"
description: "How can we work with multiple accounts effortlessly?"
date: 2026-11-25T13:01:40+06:00
weight: 101
tags: ["github", "intermediate"]
ShowToc: true
categories: ["git"]
---

{{< youtube k4-RHHPSLcI >}}

Set up multiple GitHub accounts on one machine using Git's conditional configuration (`includeIf`). Create a separate `.gitconfig` file for a specific folder and point your global `.gitconfig` to it so repositories inside that folder automatically use a different Git username and email.

### 1.Default Global Config

Open your global Git config file:

- **Linux / macOS:** `~/.gitconfig`
- **Windows:** `C:/Users/YourName/.gitconfig`

```gitconfig
[user]
    name = yeasin50
    email = 46500228+yeasin50@users.noreply.github.com

[init]
    defaultBranch = master

[pull]
    rebase = true

[credential]
    helper = store
```

### 2.Create a Secondary Config

Create a separate config file in your home directory
(I am creating as `~/.gitconfig-yt`) for the second GitHub account:

```gitconfig
[user]
    name = yt-yeasin50
    email = dev.forge.master@gmail.com

[credential]
    helper = store
```

### 3.Create a Dedicated Project Folder

Create a dedicated directory where repositories for this account will live
(for example, `~/Documents/code/yt-github`),
then create or clone your repositories inside it.

### 4.Link the Secondary Config with `includeIf`

Update your global `~/.gitconfig` to conditionally load `.gitconfig-yt` whenever you are inside that folder:

```gitconfig
[user]
    name = yeasin50
    email = 46500228+yeasin50@users.noreply.github.com

[init]
    defaultBranch = master

[pull]
    rebase = true

[credential]
    helper = store

# Windows (adjust path if needed)
# [includeIf "gitdir:C:/Users/YourName/Documents/code/yt-github/**"]
#     path = C:/Users/YourName/.gitconfig-yt

[includeIf "gitdir:~/Documents/code/yt-github/**"]
    path = ~/.gitconfig-yt
```

### 5.Verify

Navigate into a repository inside `yt-github` and verify which config file and email Git is using:

```bash
git config --show-origin --get user.email
```

> empty folder won't show config email

If you have verified with [ssh-key](./100_git_ssh_auth.md) or [PAT](./015_PAT_authentication.md)
you can perform operation.
