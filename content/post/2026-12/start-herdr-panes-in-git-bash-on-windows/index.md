---
title: "Start herdr Panes in Git Bash on Windows"
description: "herdr opens PowerShell by default on Windows. But would it not be awesome to have it use Git Bash so paths look UNIX-like?"
image: 2026-12-23-two-terminal-windows-one-in-git-bash-the-other-in-powershell.jpg
imageAlt: Two terminal windows, one in Git Bash, the other in PowerShell
date: 2026-12-23
categories:
  - Software Development
tags:
  - herdr
  - Git Bash
  - Scoop
  - Windows
  - chezmoi
---

I like UNIX paths. `/e/Git/GitHub/...` reads and types better to me than `E:\Git\GitHub\...`

I am planning to move my work to Linux, but in the meantime, I want to be able to use [herdr](https://herdr.dev/) on Windows.

So when I installed herdr with Scoop on Windows and saw PowerShell in every pane, I wanted it fixed. On December 20, 2026, I took action and with herdr 0.9.5 and Git 2.56 (both installed with Scoop), I made every new pane start in Git Bash. Here is how.

## Prerequisites

I needed two things:

- herdr installed with Scoop: `scoop info herdr` shows `Installed : 0.9.5`.
- Git for Windows installed with Scoop, so that `bash.exe` exists under the Scoop `git` app folder.

## Find the herdr Config File

The config lives in `%APPDATA%\herdr\config.toml`, for example `C:\Users\<username>\AppData\Roaming\herdr\config.toml`.

To see the default options, I ran:

```powershell
herdr --default-config | Select-String -Pattern 'shell|path|bash|cwd' -Context 2
```

Two keys matter. `default_shell` is empty by default, which means herdr falls back to `$SHELL`, then to `/bin/sh`. `shell_mode` accepts `auto`, `login` or `non_login`.

## Find the Right bash.exe

In PowerShell, `(Get-Command bash -All).Source` returned four results on my machine, and only one is the right choice:

- `E:\Applications\Scoop\apps\git\current\bin\bash.exe` is the one I used. `current` is a Scoop junction, so the path survives Git updates.
- `E:\Applications\Scoop\apps\git\2.56.1.2\usr\bin\bash.exe` is version-specific, so it breaks after a Git update.
- `E:\Applications\Scoop\shims\bash.exe` is a shim, and I avoid shims as a shell.
- `C:\Users\<username>\AppData\Local\Microsoft\WindowsApps\bash.exe` is the WSL launcher, not Git Bash.

`C:\Program Files\Git\bin\bash.exe` does not exist here, since Git comes from Scoop.

## Edit the Config

I added this table to `config.toml`. Forward slashes and single quotes keep TOML from reading backslash escapes (see [the TOML specification](https://toml.io/en/v1.0.0) on literal strings):

```toml
[terminal]
default_shell = 'E:/Applications/Scoop/apps/git/current/bin/bash.exe'
shell_mode = "login"
```

With `shell_mode = "login"`, Bash reads `~/.bash_profile`, so the usual Git Bash environment loads, my aliases included. If your `config.toml` already has a `[terminal]` table, add the two keys inside it, because a second `[terminal]` table is invalid TOML.

The same lines can be appended from PowerShell:

```powershell
Add-Content "$env:APPDATA\herdr\config.toml" -Encoding utf8 "`n[terminal]`ndefault_shell = 'E:/Applications/Scoop/apps/git/current/bin/bash.exe'`nshell_mode = `"login`"`n"
```

## Reload the Config

```powershell
herdr server reload-config
```

The expected answer contains `"status":"applied"` and empty `diagnostics`.

## Open a New Pane, Because Old Panes Keep Their Shell

This one surprised me. Closing every terminal window does not stop herdr: its server keeps running and restores the saved session. An old pane still shows PowerShell, because the shell setting only applies to panes created after the reload. So I opened a new tab, then closed the PowerShell one.

I would not run `herdr server stop` unless I accept losing every pane and the saved session.

## Verify Without Touching the Layout

To check, I created a throwaway tab, listed the children of the herdr server process, then closed the tab:

```powershell
herdr tab create --label shelltest
Get-CimInstance Win32_Process -Filter "Name='herdr.exe'" | Select-Object ProcessId,CommandLine
herdr tab close <tab_id>
```

Use the `tab_id` printed by the create command, for example `w2:t2`. The child of the `herdr.exe server` process must be `bash.exe -l`, not `powershell.exe`.

There is one limit. Only the shell inside the panes changed. herdr itself is a Windows binary, so its own config, logs and `--cwd` arguments still use Windows paths.

## Track the Config With chezmoi

I manage my dotfiles with [chezmoi](https://www.chezmoi.io/), so I added the herdr config to it. My chezmoi source path is `C:/Users/<username>/.local/share/chezmoi/home`.

```powershell
chezmoi add "$env:APPDATA\herdr\config.toml"
$r = "C:/Users/<username>/.local/share/chezmoi"
rtk git -C $r checkout -b feat/herdr-git-bash-shell
rtk git -C $r add home/AppData/Roaming/herdr/config.toml
rtk git -C $r commit -m "feat(herdr): start panes in Git Bash for UNIX paths"
rtk git -C $r push -u origin feat/herdr-git-bash-shell
rtk gh pr create --repo <your-github-username>/dotfiles --head feat/herdr-git-bash-shell --base main --title "feat(herdr): start panes in Git Bash"
```

A few notes on that snippet:

- I use `git -C <repo>` instead of `chezmoi cd`, because `chezmoi cd` opens an interactive shell that automation cannot use.
- chezmoi stores a plain copy at `home/AppData/Roaming/herdr/config.toml`. It does not create a symlink, because its symlink mode is not supported on Windows. After editing the live file, run `chezmoi re-add` (or `chezmoi add` again) to update the repo.
- My `.chezmoiignore` already lists `AppData/` for Linux, so the file is not applied there.

My other machines use the same Scoop path, so I kept the absolute `default_shell` path as is. I did not test it with `chezmoi apply` on another machine yet.

## Conclusion

Making herdr start in Git Bash turned out to be easy: two keys in `config.toml` and a reload. Bam! No more Windows-style paths.

If you liked this article…

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo created with Gemini Nano Banana 3.
