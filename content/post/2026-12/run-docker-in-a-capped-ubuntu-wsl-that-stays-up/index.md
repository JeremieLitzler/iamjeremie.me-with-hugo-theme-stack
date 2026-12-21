---
title: "Run Docker in a Capped Ubuntu WSL That Stays Up"
description: "How I set up an Ubuntu WSL2 distro on E:\\WSL, capped at 15 GB of disk and 4 GB of RAM, running Docker Engine and kept alive from Windows logon."
image: 2026-12-30-run-docker-in-a-capped-ubuntu-wsl-that-stays-up.jpg
imageAlt: Shipping containers stacked in a harbor
date: 2026-12-30
categories:
  - Software Development
tags:
  - WSL
  - Docker
  - Ubuntu
  - Windows
  - PowerShell
---

A container is only useful while it runs. On WSL, there is a catch: WSL stops a distro as soon as no process uses it, and Docker and every container stop with it.

On December 20, 2026, I set up an Ubuntu WSL2 distro stored on `E:\WSL`. I capped at 15 GB of disk and 4 GB of RAM to avoid later surprises. It runs Docker Engine, and keep running from Windows logon.

I used WSL 2.7.3.0, Ubuntu 26.04.1 LTS, Docker 29.10.2 and Compose 5.8.1.

This is the base for a SonarQube MCP container I cover in a later article.

## Install Ubuntu

The first step:

```powershell
wsl --status
wsl --install -d Ubuntu --no-launch
```

If the install fails with `ERROR_ALREADY_EXISTS`, like I did since I was playing with different options, it means a distro is already registered. Check it with `wsl -l -v`. In my case, Ubuntu was registered but would not start: `Failed to attach disk 'E:\WSL\Ubuntu\ext4.vhdx'`, path not found, which made sense since I manually deleted the folder...

However, if you are not in my case, and only when you accept losing the old distro, unregister it and reinstall:

```powershell
wsl --unregister Ubuntu
wsl --install -d Ubuntu --no-launch
```

`wsl --unregister` deletes the distro and its data for good. Also, a distro installed with `--no-launch` opens as root until you create a user.

## Move the Disk to E:\WSL

My E drive is larger than the Windows default C drive, so I needed to export the distro, unregister it, then import it into the target folder:

```powershell
New-Item -ItemType Directory -Force E:\WSL\Ubuntu | Out-Null
$tar = "$env:TEMP\ubuntu-export.tar"
wsl --export Ubuntu $tar
if ($?) { wsl --unregister Ubuntu; wsl --import Ubuntu E:\WSL\Ubuntu $tar --version 2; Remove-Item $tar }
wsl -l -v
Test-Path E:\WSL\Ubuntu\ext4.vhdx
```

If the import fails, keep the tar, because it is your only copy. An imported distro always opens as root.

## Create the Default User

```powershell
wsl -d Ubuntu -u root -- sh -c "adduser --disabled-password --gecos '' <username> && usermod -aG sudo <username> && printf '[user]\ndefault=<username>\n' >> /etc/wsl.conf"
wsl --terminate Ubuntu
wsl -d Ubuntu -- sh -c "whoami; id"
```

The message `usermod: no changes` is harmless. I set the password myself, because `passwd` is interactive and a password must not go through a chat:

```powershell
wsl -d Ubuntu -u root passwd <username>
```

Until the password exists, `sudo` will refuse to run.

## Limit RAM and Disk

RAM is precious, so I needed to limit the WSL use it. To do so, I created `C:\Users\<username>\.wslconfig`:

```ini
[wsl2]
memory=4GB
```

`memory=4GB` is the cap. It applies after `wsl --shutdown`. See the [WSL configuration documentation](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) for the other settings.

For the disk, I shrank the virtual disk in place with the distro stopped:

```powershell
wsl --shutdown
wsl --manage Ubuntu --resize 15GB
wsl -d Ubuntu -- sh -c "df -h / | tail -1; free -h | sed -n 2p"
```

I expected about `14G` on `/` and `3.8Gi` of memory. Two limits are worth knowing:

- 10 GB is impossible with a fresh install. The filesystem cannot shrink below about 13.8 GB (`resize2fs: New size smaller than minimum (3374815)`), so I used 15 GB.
- `wsl --import ... --vhd-size` is rejected as an invalid argument in WSL 2.7.3.0. Resize after the import instead.

The `ext4.vhdx` file starts small (2.67 GB on my machine) and grows up to 15 GB. It does not shrink when you delete files.

## Install Docker Engine From Docker's apt Repository

I followed [Docker's instructions for Ubuntu](https://docs.docker.com/engine/install/ubuntu/) and saved them as `install-docker.sh`:

```sh
set -e
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
cat > /etc/apt/sources.list.d/docker.sources <<EOT
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOT
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
usermod -aG docker <username>
```

I run it as root from PowerShell, using the `/mnt/c/...` path of the file, then restart WSL so the `docker` group applies:

```powershell
wsl -d Ubuntu -u root -- sh /mnt/c/Users/<username>/install-docker.sh
wsl --shutdown
wsl -d Ubuntu -- sh -c "id -nG; docker --version; docker compose version; docker run --rm hello-world | sed -n 2p; systemctl is-enabled docker"
```

The groups must include `docker`, `Hello from Docker!` must appear, and `systemctl is-enabled docker` must print `enabled`. systemd was already on in this distro, so Docker starts with WSL.

This is Docker Engine only, without Docker Desktop. `docker` works inside WSL, and from PowerShell I run `wsl -d Ubuntu -- docker ...`. The images live in the 15 GB virtual disk, so I run `docker system prune` when it fills.

## Keep WSL Running, Otherwise Containers Stop

Here is the catch from the introduction. When WSL stops the distro, a service such as an MCP server on `localhost:8080` answers `ECONNREFUSED`. `--restart=unless-stopped` cannot help while the VM is off.

My fix is a logon scheduled task that starts a keep-alive process (`sleep infinity` inside Ubuntu), so WSL runs from each Windows logon. The task runs `wsl.exe` through `conhost.exe --headless`, so no console window opens. It is per-user and needs no admin rights, and I verified it after a restart:

```powershell
$a = New-ScheduledTaskAction -Execute "conhost.exe" -Argument "--headless wsl.exe -d Ubuntu -- sleep infinity"
$t = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$s = New-ScheduledTaskSettingsSet -Hidden -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit ([TimeSpan]::Zero) -StartWhenAvailable
Register-ScheduledTask -TaskName "WSL-KeepAlive" -Action $a -Trigger $t -Settings $s -Description "Keeps the WSL VM running so containers stay up" -Force | Out-Null
Start-ScheduledTask -TaskName "WSL-KeepAlive"
```

To remove it, run `Unregister-ScheduledTask WSL-KeepAlive -Confirm:$false`. T

The task only fires at logon. If I run `wsl --shutdown`, or kill the `wsl` processes, the keep-alive dies and nothing restarts it until the next logon. To recover:

```powershell
Start-ScheduledTask -TaskName "WSL-KeepAlive"
Test-NetConnection localhost -Port 8080 | Select-Object TcpTestSucceeded
```

## Check List

I validate the setup with four checks:

- `wsl -l -v` shows Ubuntu, version 2, and `E:\WSL\Ubuntu\ext4.vhdx` exists.
- `wsl -d Ubuntu -- whoami` prints my user name.
- `docker run --rm hello-world` works without sudo inside WSL.
- `Get-ScheduledTask WSL-KeepAlive` shows the task, and `wsl --list --running` shows Ubuntu after logon.

## Conclusion

A containerized service on WSL is only as reliable as the VM underneath it. Cap the RAM and the disk, install Docker Engine, and add one hidden logon task to keep it running. After that, the containers survive as long as I stay logged in.

If you liked this article…

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo by TODO on Pexels.
