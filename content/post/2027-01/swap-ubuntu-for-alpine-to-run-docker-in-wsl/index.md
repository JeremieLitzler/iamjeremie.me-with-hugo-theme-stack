---
title: "Swap Ubuntu for Alpine to Run Docker in WSL"
description: "I replaced my Ubuntu WSL distribution with Alpine to host Docker containers. Here are the numbers, the caveats and the exact steps."
image: 2027-01-06-swap-ubuntu-for-alpine-to-run-docker-in-wsl.jpg
imageAlt: A snowy mountain peak under a clear sky
date: 2027-01-06
categories:
  - Software Development
tags:
  - WSL
  - Docker
  - Alpine Linux
  - Windows
  - PowerShell
---

Last week, I set up an Ubuntu WSL distribution for Docker that stays up after Windows logon. It works, but its virtual disk weighs close to 4 GB for a distribution that only hosts one container.

So on December 21, 2026, I replaced it with Alpine Linux, on WSL 3.0.5.0 with Alpine 3.25.1, Docker 29.10.2 and Compose 5.8.1.

The distribution remains stored on `E:\WSL`, but capped at 5 GB of disk and the same 4 GB of RAM.

## Why Alpine, and What It Really Saves

I measured on my machine, with the SonarQube MCP container running:

- `ext4.vhdx` was 938 MB on Alpine against 3,969 MB on Ubuntu, and the root filesystem is capped at 5 GB instead of 15 GB.
- The whole WSL VM used about 600 MB of RAM, of which the container took about 250 MB. The rest is the WSL kernel, the Docker daemon and containerd. I did not measure Ubuntu's RAM, so do not expect a big RAM gain: the 4 GB cap is a ceiling, not what is used.

But moving from Ubuntu to Alpine isn't a cake walk.

## Caveats

Alpine saves disk, but it asks for more work:

- It is not in `wsl --list --online`, so I import its minirootfs tarball by hand.
- It uses OpenRC, not systemd. Docker starts through a `[boot] command` in `/etc/wsl.conf`, not through `systemctl`.
- OpenRC's `networking` service fails on WSL (`ifquery: could not parse /etc/network/interfaces`), and Docker's init script needs `net`. Without the `rc_provide` line shown below, Docker does not start.
- It uses `musl libc` and BusyBox. Prebuilt glibc binaries may not run (try `apk add gcompat`), and the default shell is `ash`, not `bash`. This does not matter for containers, which bring their own userland.

- Similarly to Ubuntu, the disk size has a minimum. On a fresh import, `wsl --manage Alpine --resize 5GB` is refused (`resize2fs: New size smaller than minimum (2802040)` on my first try), so I shrank to 12 GB and then to 5 GB. I later found the documented way: set `defaultVhdSize` before the import, as shown in the next section. `wsl --import ... --vhd-size` is rejected as an invalid argument in WSL. In fact, it doesn't exist... Claude hallucinated when it suggested it and I didn't double-check. But when you spend a lot of time understanding something the AI proposes and it feels like it goes in circles, have it fact-check its claims. In my case, a deeper search found a documented setting, `defaultVhdSize` in `.wslconfig`, that sets the size of distributions created afterwards. Put it there before the import and no resize is needed, as shown below.
- Docker comes from Alpine's own packages, not Docker's repository, so its version follows Alpine's release. It was the same 29.10.2 as Docker's repository when I wrote this.
- I only tested a `wsl --terminate` and restart for Docker at boot. I did not test a full Windows reboot.

## Limit RAM and Disk Before the Import

WSL creates each new distribution with a virtual disk of up to 1 TB. The `defaultVhdSize` setting changes that for the distributions created afterwards, so I set it before the import. I create `C:\Users\<username>\.wslconfig`:

```ini
[wsl2]
memory=4GB
defaultVhdSize=5GB
```

Then I run `wsl --shutdown` so the settings apply. See the [WSL configuration documentation](https://learn.microsoft.com/en-us/windows/wsl/wsl-config). After the import below, `df -h /` shows about `3.9G`, with no resize.

If the distribution already exists, there are two ways. The first is to set `defaultVhdSize`, then export the distribution, unregister it and import it again. I tested this on a copy of my Alpine, on WSL 3.0.5.0, and it gave a 5 GB disk.

The second is to shrink in place, but in two steps, because a direct resize to 5 GB is refused on a fresh import. The whole WSL VM must be stopped each time, otherwise it fails with `the VHD is currently in use`. I ran the two steps once, on my own Alpine:

```powershell
wsl --shutdown
wsl --manage Alpine --resize 12GB
wsl --shutdown
wsl --manage Alpine --resize 5GB
wsl -d Alpine -- sh -c "df -h / | tail -1"
```

The `ext4.vhdx` file starts small (938 MB with the container image) and grows up to the cap. It does not shrink when you delete files, so I run `docker system prune` when it fills.

## Import Alpine

I download the minirootfs into its own new folder and check its SHA-256 against `latest-releases.yaml` on the Alpine mirror before using it (see [the Alpine downloads page](https://alpinelinux.org/downloads/)):

```powershell
$d = Join-Path $env:TEMP "alpine-dl"; New-Item -ItemType Directory -Force $d | Out-Null
$f = Join-Path $d "alpine-minirootfs-3.25.1-x86_64.tar.gz"
Invoke-WebRequest "https://dl-cdn.alpinelinux.org/alpine/v3.25/releases/x86_64/alpine-minirootfs-3.25.1-x86_64.tar.gz" -OutFile $f -UseBasicParsing
(Get-FileHash $f -Algorithm SHA256).Hash.ToLower() -eq "b1382140c8e6c1b83d2aa7a1e2f1ea96d049110e9e75f79ea64af63ec0fa5a53"
New-Item -ItemType Directory -Force E:\WSL\Alpine | Out-Null
wsl --import Alpine E:\WSL\Alpine $f --version 2
wsl -l -v
```

The check must print `True`. For a newer release, read the file name and `sha256` of the `alpine-minirootfs` entry in `https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/x86_64/latest-releases.yaml`. An imported distribution opens as root until the next step creates a user.

## Install Docker, Create the User, Start Docker at Boot

I save this as `alpine-setup.sh`:

```sh
# replace <username> with the actual username
set -e
apk update
apk add openrc docker docker-cli-compose sudo shadow
adduser -D -s /bin/ash <username>
addgroup <username> docker
addgroup <username> wheel
echo '%wheel ALL=(ALL:ALL) ALL' > /etc/sudoers.d/wheel
rc-update add docker default
rc-update del networking boot 2>/dev/null || true
echo 'rc_provide="loopback net"' >> /etc/rc.conf
printf '[user]\ndefault=<username>\n\n[boot]\ncommand="/sbin/openrc default"\n' > /etc/wsl.conf
```

Then I run it as root from PowerShell, and restart the distribution so `wsl.conf` applies:

```powershell
wsl -d Alpine -u root -- sh /mnt/c/Users/<username>/alpine-setup.sh
wsl --terminate Alpine
wsl -d Alpine -- sh -c "whoami; id -nG; docker --version; docker compose version; docker run --rm hello-world | head -3"
```

I expect my user name, the groups `<username> wheel docker`, the two versions, and `Hello from Docker!`.

The line `rc_provide="loopback net"` tells OpenRC that `net` already exists, so Docker no longer waits for the failing `networking` service.

As with Ubuntu, I set the password myself, typing the command with the `!` prefix in Claude Code so it never goes through a chat:

```powershell
wsl -d Alpine -u root passwd <username>
```

Until the password exists, `sudo` refuses to run. And by the way, this is Docker Engine only, without Docker Desktop, which I don't need anyway.

## Keep WSL Running

I use the same logon scheduled task as in the Ubuntu article, with one change: the action runs `wsl.exe -d Alpine -- sleep infinity` instead of `-d Ubuntu`.

## Check List

- `wsl -l -v` shows Alpine, version 2, and `E:\WSL\Alpine\ext4.vhdx` exists.
- `wsl -d Alpine -- whoami` prints my user name, and `df -h /` shows about `3.9G`.
- `docker run --rm hello-world` works without sudo inside Alpine, right after `wsl --terminate Alpine` and a restart.
- `Get-ScheduledTask WSL-KeepAlive` shows the task with `-d Alpine`, and `wsl --list --running` shows Alpine after logon.

## Compared With Ubuntu

I ran Ubuntu 26.04.1 LTS and Alpine 3.25.1 with the same Docker (29.10.2) and the same SonarQube MCP container. Here is how they differ:

- Disk used by `ext4.vhdx`: 938 MB on Alpine against 3,969 MB on Ubuntu, which also held the `hello-world` image.
- Root filesystem cap: 5 GB on Alpine, 15 GB on Ubuntu. Alpine got there with `defaultVhdSize` before the import, or with two shrinks afterwards.
- RAM: about 600 MB for the whole VM on Alpine with the container running, and not measured on Ubuntu, so I claim no gain.
- Init system: it is a little more work with OpenRC started by a `[boot] command` plus the `rc_provide` fix on Alpine compared to the `systemd` already on (so Docker starts with WSL) on Ubuntu.
- Docker install: `apk add docker docker-cli-compose` from Alpine's repository, against Docker's own apt repository on Ubuntu.
- Distribution import: a manual download and `wsl --import` on Alpine, against `wsl --install -d Ubuntu` and then an export and import on Ubuntu.
- Shell and libc: `ash`, BusyBox and musl on Alpine (glibc binaries may need `gcompat`), against `bash` and glibc on Ubuntu.
- Setup effort: more steps and more caveats on Alpine, fewer steps and nothing unusual on Ubuntu.

## Conclusion

The choice of one over the other is that you package in the distribution with just what you need and therefore, it makes the attack surface smaller (not an issue in my case).

Pick Alpine when disk is the concern and the distribution only hosts containers. Pick Ubuntu when you want to use the distribution itself for other tools. For me, the distribution only runs Docker, so Alpine wins, and next week I put a real container on it.

If you liked this article…

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo by TODO on Pexels.
