---
title: "Search &  replace in nvim"
description: "better than you can think"
date: 2026-11-25T06:00:22+08:00
weight: 301
draft: false
tags: ["vim", "neovim"]
categories: ["vim"]
---

{{< youtube gsAsYje_L7g  >}}

## How to search and move between words

1. `/` Search forward.
2. `?` Search backward.
3. `n` / `N` Jump between matches forward/backward.
4. `*` / `#` Search the word under the cursor forward/backward. No need to type the search term.
5. `:noh` Clear search highlighting.
6. `Ctrl + R "` Paste from the unnamed register.

## How to replace words

1. `cw` Change the current word; use `.` to repeat.
2. `:%s/old/new/g` Replace throughout the file.
3. `:s/old/new/g` Replace on the current line. But why not use `cw` and repeat with `.`?
4. `:'<,'>s/old/new/g` Replace within a visual selection.
5. `cgn` Change the next search match; use `.` to repeat.
6. `:cdo` Execute a replacement command across quickfix results.
7. `:argdo` Execute a command across argument-list files.
8. `:bufdo` Execute a command across all open buffers.
9. `:e!` Discard unsaved changes and reload the file.
10. `F2` LSP word replacement (custom keybinding).

```lua
vim.keymap.set("n", "<F2>", vim.lsp.buf.rename, { desc = "LSP Rename symbol" })
```

## The Elephant in the Dark

<pre class="poetic">
In the dark, an elephant came,
And people gathered to see.
Each touched a part and thought,
That they knew what it could be.

One touched the trunk and said,
"This creature is like a pipe."
One touched the ear and said,
"It is like a fan, wide and light."
</pre>

[checkout full poem](https://satyori.com/sacred-poetry/rumi-elephant-in-the-dark/)
Or
[Rashomon effect](https://en.wikipedia.org/wiki/Rashomon_effect)
