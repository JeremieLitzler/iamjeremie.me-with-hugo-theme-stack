---
title: "Connect Claude Code to SonarQube Cloud With a Local MCP Server"
description: "I run one long-lived SonarQube MCP container in WSL and register it in Claude Code over HTTP. Here are the steps, the traps and the two ways to get findings."
image: 2027-01-13-connect-claude-code-to-sonarqube-cloud-with-a-local-mcp-server.jpg
imageAlt: A magnifying glass over lines of code on a screen
date: 2027-01-13
categories:
  - Software Development
tags:
  - SonarQube
  - MCP
  - Claude Code
  - Docker
  - WSL
---

Over the last weeks, I prepared WSL to run Docker and stay up. Today, I put a container on it.

Last December, I set up one long-lived SonarQube MCP container in WSL, reachable from Claude Code on Windows at `http://localhost:8080/mcp`, and talking to SonarQube Cloud (EU) for my organization `jeremielitzler`. I used the image `sonarsource/sonarqube-mcp`, described in [the project's repository](https://github.com/SonarSource/sonarqube-mcp-server).

## Prerequisites

I needed three things:

- WSL with Docker Engine, and WSL kept running (see the previous articles). Without a running WSL, the container is down and Claude Code gets `ECONNREFUSED`.
- A SonarQube Cloud user token for the EU region (`sonarcloud.io`).
- The organization key, here my own: `jeremielitzler`.

## Choose the Transport: HTTP, One Shared Process

The image supports stdio and Streamable HTTP. However, Stdio variant starts one container per Claude session, but that can add up if you're not careful. HTTP gives one process shared by every session, tab in herdr or a subagent, so I chose HTTP. No third-party proxy such as `mcp-proxy` or `supergateway` is needed.

Sonar calls plain HTTP "not recommended" for multi-user networks. That is acceptable here because I bind the port to loopback only.

## Check the Token and the Organization

Of course, **never paste the token in a chat**. I store it as a Windows user variable, from my own terminal:

```powershell
setx SONARQUBE_TOKEN "<token>"
```

Then I validate the token and read its organizations without printing it:

```powershell
$t = [Environment]::GetEnvironmentVariable('SONARQUBE_TOKEN','User')
Invoke-RestMethod "https://sonarcloud.io/api/authentication/validate" -Headers @{Authorization="Bearer $t"}
Invoke-RestMethod "https://sonarcloud.io/api/organizations/search?member=true" -Headers @{Authorization="Bearer $t"} | ForEach-Object { $_.organizations.key }
```

Against `sonarcloud.io`, the first call returns `valid` as `True` and the second lists my organization key, `jeremielitzler`. The same token returned `valid=False` on `sonarqube.us` and `sonarqube.au`, so my Cloud region is EU. For the US or AU region, add `-e SONARQUBE_URL=https://sonarqube.us` (or `.au`) to the container.

## Run the Container Without an Organization

You achieve that with the following command:

```powershell
wsl -d Alpine -- docker run -d --name sonarqube-mcp --restart=unless-stopped --init -p 127.0.0.1:8080:8080 -e SONARQUBE_TRANSPORT=http -e SONARQUBE_HTTP_HOST=0.0.0.0 -e SONARQUBE_READ_ONLY=true sonarsource/sonarqube-mcp
wsl -d Alpine -- docker logs --tail 12 sonarqube-mcp
```

Each setting has a reason:

- `SONARQUBE_HTTP_HOST=0.0.0.0` is the bind address inside the container, so the port mapping works.
- `-p 127.0.0.1:8080:8080` publishes the port on loopback only, and WSL2 forwards `localhost` to Windows.
- `SONARQUBE_READ_ONLY=true` leaves 17 tools. Removing it allows changes to issues.
- The organization is not set on the container. Setting `SONARQUBE_ORG` on an HTTP server is deprecated, and the log warns: `Configuring SONARQUBE_ORG on an HTTP server is deprecated. Remove it and use the optional SONARQUBE_ORG request header or tool organization argument instead.` Claude Code sends the organization as a request header instead.
- The server holds no token. Each client sends its own `Authorization: Bearer` header.

The log must show `MCP HTTP server started successfully on http://0.0.0.0:8080/mcp`, `Instance: SonarQube Cloud`, `URL: https://sonarcloud.io` and `Mode: READ-ONLY`. The warning about HTTP without TLS is expected, and there must be no warning about `SONARQUBE_ORG`.

The container has no volumes, so recreating it loses nothing. That matters, because environment variables are fixed when a container is created. To change one, such as `SONARQUBE_READ_ONLY`, I remove the container and run it again with the full command above:

```powershell
wsl -d Alpine -- docker rm -f sonarqube-mcp
```

## Test the Endpoint

Without a token, the server must answer 401:

```powershell
try { Invoke-WebRequest http://localhost:8080/mcp -Method Post -Body '{}' -ContentType application/json -UseBasicParsing | Out-Null } catch { "HTTP status: " + [int]$_.Exception.Response.StatusCode }
```

With the token, I can call a tool directly, which is useful when Claude Code's connection is down:

```powershell
$header = @{Authorization="Bearer $env:SONARQUBE_TOKEN"; SONARQUBE_ORG="jeremielitzler"; Accept="application/json, text/event-stream"}
$request = Invoke-WebRequest -Uri http://localhost:8080/mcp -Method Post -Headers $header -ContentType application/json -UseBasicParsing -Body '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"cli","version":"1"}}}'
$sid = $request.Headers['Mcp-Session-Id']; if ($sid) { $header['Mcp-Session-Id'] = [string]$sid }
Invoke-WebRequest -Uri http://localhost:8080/mcp -Method Post -Headers $header -ContentType application/json -UseBasicParsing -Body '{"jsonrpc":"2.0","method":"notifications/initialized"}' | Out-Null
(Invoke-WebRequest -Uri http://localhost:8080/mcp -Method Post -Headers $header -ContentType application/json -UseBasicParsing -Body '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_my_sonarqube_projects","arguments":{}}}').Content
```

With the `SONARQUBE_ORG` header set and no `organization` argument, I got the two projects Sonar knows about. 🎆

## Register the Server in Claude Code

```powershell
claude mcp add --transport http --scope user sonarqube http://localhost:8080/mcp --header 'Authorization: Bearer ${SONARQUBE_TOKEN}' --header 'SONARQUBE_ORG: jeremielitzler'
claude mcp list
```

User scope writes to `C:\Users\<username>\.claude.json` and applies to every project. I use single quotes so PowerShell does not expand `${SONARQUBE_TOKEN}`. Also, the token is read from the environment, so it is not stored in the file.

The `SONARQUBE_ORG` header sets the organization on every request, so Claude never passes an `organization` argument and the tools do not ask for one. As I said above, **do not also set `SONARQUBE_ORG` on the container**: when both are present, the server rejects every request with HTTP 400 (`The SONARQUBE_ORG header is not allowed: this server is already configured with an organization`) and Claude Code marks `sonarqube` as failed. To change an existing entry, run `claude mcp remove sonarqube -s user` and add it again with both headers.

## Possible Caveat with the Token Environment Variable

Claude Code expands `${SONARQUBE_TOKEN}` from the environment of the process that started it. If you ran `setx` after opening the terminal, Claude sees an empty token and every call fails with `Not authorized` or `Forbidden`, while `claude mcp list` still says `Connected` with the warning `Missing environment variables: SONARQUBE_TOKEN`.

The fix is to close the terminal itself, not only Claude Code, open a new one, start Claude Code from it, then ask for `list_organizations` and `search_my_sonarqube_projects`.

## Reconnect After a WSL Stop

When WSL stops, Docker and the container stop with it, and Claude Code marks `sonarqube` as failed with `ECONNREFUSED` on `localhost:8080`. I restart WSL, wait for the port, then reconnect:

```powershell
Start-ScheduledTask -TaskName "WSL-KeepAlive"
Test-NetConnection localhost -Port 8080 | Select-Object TcpTestSucceeded
```

Then I type `/mcp` in Claude Code and reconnect `sonarqube`, because Claude Code does not retry by itself. If the tools still do not load after the reconnect, try to restart Claude Code. In one session, the tools stayed unavailable after `/mcp` while direct HTTP calls worked.

## Where the Findings of a New Feature Come From

The MCP server only reads findings that already exist. Two options differ by where the analysis runs and when the findings exist.

### Option 1

The analysis runs in CI on SonarQube Cloud. It happens when I push the branch, open a pull request and let the GitHub workflow scan it (if Sonar is set up in the workflow). I then ask Claude to query the findings with `pullRequest` set to the PR key. The findings only exist after the push, and they are the same ones the quality gate uses.

### Option 2

The analysis runs on my machine before the push. The analyzers are plugin jars that run in the MCP container's own Java process (the same engine as SonarQube for IDE), so no Sonar server runs the analysis and the findings exist before any push.

The source code is not uploaded. SonarQube Cloud is still contacted on every call, to fetch the quality profile and active rules of the organization, so the local result follows the same rules as CI.

### What Do I Use

Option 2 is off today. The container log says so: `Local analysis tool is not enabled`, and the tool list has no analysis tool.

Over HTTP, the `analyze_code_snippet` tool needs a startup `SONARQUBE_TOKEN` in the container and the `analysis` toolset enabled (Sonar's README and `docs/tool-loading.md`, which I checked on December 21, 2026). Without the startup token, the tool and the analyzer downloads stay off, even with `SONARQUBE_FORCE_LOCAL_ANALYSIS=true`. The startup token only initializes the analyzers: each call still uses the caller's own token for the quality profile and active rules.

Adding it would change the container setup above, where the server holds no token, because the token would then sit in the container's environment (`docker inspect`) and in the `docker run` command. Reading files by path also needs a workspace mount at `/app/mcp-workspace`. Without it, the file content must be passed in each call. Finally, the Sonar docs mark the tool as deprecated and point to SonarQube for IDE in connected mode instead. I have tried none of this in this setup.

Here is a recap of both options:

```mermaid
flowchart TB
    subgraph O1["Option 1: analysis in CI, findings after the push"]
        direction TB
        A1["Write the feature locally"] --> B1["Push the branch and open a PR"]
        B1 --> C1["GitHub workflow runs the Sonar scan"]
        C1 --> D1[("SonarQube Cloud stores the PR analysis")]
        D1 --> E1["Local MCP server reads it with pullRequest = PR key"]
        E1 --> F1["Claude Code shows findings and quality gate"]
    end

    subgraph O2["Option 2: analysis on this machine, findings before the push"]
        direction TB
        A2["Write the feature locally"] --> B2["MCP asks SonarQube Cloud for the quality profile and active rules"]
        B2 --> C2["Analyzer jars in the container scan the file, no code uploaded"]
        C2 --> D2["Local MCP server returns the findings"]
        D2 --> E2["Claude Code shows findings"]
        E2 --> F2["Fix, then push and open a PR"]
    end
```

I use option 1 for now because only it produces the quality gate result that decides the merge of a PR. I will see if I use option 2 to catch issues earlier and avoid a push for each feedback round.

## Check List

- `wsl -d Alpine -- docker ps` lists `sonarqube-mcp` with `127.0.0.1:8080->8080/tcp`.
- `wsl -d Alpine -- docker inspect sonarqube-mcp --format '{{range .Config.Env}}{{println .}}{{end}}'` shows `SONARQUBE_READ_ONLY=true` and no `SONARQUBE_ORG`.
- `localhost:8080/mcp` answers 401 without a token.
- `claude mcp list` shows `sonarqube` as connected, with no missing variable warning.
- `search_my_sonarqube_projects` returns the two projects without an `organization` argument.

## Conclusion

Most of the trouble with this setup is not the container, it is the plumbing around it: a token that Claude Code cannot see, an organization set in two places, a WSL that stopped without telling anyone.

Keep the server stateless, send the token and the organization from the client, and the container becomes disposable. When something breaks, a direct HTTP call tells you in seconds which side is at fault.

If you liked this article…

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo by TODO on Pexels.
