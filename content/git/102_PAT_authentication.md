---
title: "Fix Password Authentication Is Not Supported for Git Operations"
description: "Auth with PAT and store credential"
date: 2026-12-25T13:01:40+06:00
weight: 102
tags: ["github", "intermediate"]
ShowToc: true
categories: ["git"]
---

{{< youtube vRDld3mNJ7Q >}}

How to authenticate with GitHub using a Personal Access Token (PAT), save it so Git doesn't ask every time, and remove old stored credentials.

```bash
git config --global credential.helper store
```

### Remove Old Credential

```bash
git credential reject
    protocol=https
    host=github.com
```
