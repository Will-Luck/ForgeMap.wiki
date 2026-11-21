# Installation

This page covers every way to run ForgeMap: the demo, set up in the browser,
GitHub, Gitea or Forgejo, both, the tokens it needs and the Docker details. Back to the
[README](https://github.com/Will-Luck/forgemap#readme).

> **Only an install set up in the browser has a sign-in.** Read
> [Privacy](Privacy-and-Security) first. Publish the port on loopback
> (`-p 127.0.0.1:8080:8080`) until setup is finished, and, with a config file
> or the quick-start variables, unless something in front of it guards it.

## Contents

- [Try the demo](#try-the-demo)
- [Set it up in the browser](#set-it-up-in-the-browser)
- [Move a config-file install to Settings](#move-a-config-file-install-to-settings)
- [Share a folder](#share-a-folder)
- [GitHub only](#github-only)
- [Gitea or Forgejo only](#gitea-or-forgejo-only)
- [Both forges](#both-forges)
- [Docker Compose](#docker-compose)
- [Behind a login](#behind-a-login)
- [Images and binaries](#images-and-binaries)
- [Tokens and scopes](#tokens-and-scopes)
- [Docker](#docker)
- [Configure it further](#configure-it-further)

## Try the demo

An invented team's projects from a built-in fake forge: no token, no config,
no network.

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/will-luck/forgemap -demo
```

Open http://127.0.0.1:8080. Every page says it is demo data.

## Set it up in the browser

No token or config in the command: ForgeMap asks for them in the browser.

```bash
docker run -d --name forgemap --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:8080:8080 \
  -v forgemap-data:/data \
  ghcr.io/will-luck/forgemap:latest
docker logs forgemap
```

- **The setup window:** for 5 minutes after a start that finds no
  account, setup is open; the log says until when. Open
  http://127.0.0.1:8080, make your account, connect your forges (each token
  is tested before it is saved; GitHub can be added with no token, for
  public repos only) and choose who can see the page. When the 5
  minutes are up with no account, the page says so, and
  `docker restart forgemap` opens it again. If a new install shows anything
  but setup before you have made an account (it asks you to sign in, or
  shows a page), someone else made it first: stop
  ForgeMap, empty the data volume and start again. The password reset below
  alone does not undo it, because it keeps the feed key and the saved
  settings: after it, press **Make a new key** in Settings and check each
  forge and who can see the page.
- **When it applies:** no config file, none of `GITEA_URL`, `GITEA_TOKEN`,
  `GITHUB_TOKEN` or `GITHUB_OWNERS`, and a new data volume. A volume ForgeMap
  has used before, with no settings in it, stops the start as before.
- **Settings** changes everything later, without a restart.
- **Forgot the password?** `docker exec forgemap forgemap -reset-password`
  prints a new one and signs every browser out; the feed key and the
  settings stay as they were. Run it as the user ForgeMap runs as. It also
  prints a one-time link, `/signin?once=<token>`: add it
  to your ForgeMap address when the sign-in page says there were too many
  tries, and one sign-in skips the wait (it works once, for 15 minutes).

Four things to know before you open it up:

- **Set it up before you publish the port** anywhere but `127.0.0.1`:
  during the first 5 minutes anyone who can open the page can make the
  account. Start ForgeMap when you are ready to set it up, and do not
  expose a new install to the internet before the account exists.
- **Behind a reverse proxy**, the proxy must pass the browser's `Host` (or
  set `X-Forwarded-Host`) and set `X-Forwarded-Proto`, or every form is
  refused as sent from another site.
- **Plain HTTP sends the password across the network in clear.** Use HTTPS
  in front, or keep the page on your LAN or VPN.
- **Give it a host name of its own** when one address serves other apps:
  cookies are shared across the ports of one host name.

## Move a config-file install to Settings

An install that runs from a config file or the quick-start variables has no
sign-in and no Settings page. One command moves it, with its forges, their
tokens, its page settings and its history:

```bash
docker exec forgemap forgemap -import-config
```

- **It prints a one-time setup code** and the next two steps, written for
  your install. It contacts no forge and changes nothing but
  `settings.json` in the data volume.
- **Then run the container again without its config:** rename
  `forgemap.yml` on the host (or drop the config mount when nothing else
  is in it: keep it when your projects file, ideas file or notes are
  there), remove the container and run it with the same data volume and
  without `FORGEMAP_CONFIG`, `GITEA_URL`, `GITEA_TOKEN`, `GITHUB_TOKEN` and
  `GITHUB_OWNERS`. `docker restart` is not enough: it keeps the variables.
- **Open the page within 5 minutes** and make your account with the setup
  code. The code stops someone who reaches the page before you from taking
  an install that already holds your tokens.

Every step, what is carried, how to undo it and what to do about a lost
code: [Moving to Settings](Configuration-Reference#moving-to-settings).

## Share a folder

**Extra sources** in Settings read files and folders inside the container:
a notes folder, the Docker feed file, a projects or ideas file on disk. A
container set up in the browser has none of yours until you share them, and
Docker cannot add a folder to a running container, so make the container
again with the same data volume:

```bash
docker stop forgemap
docker rm forgemap
docker run -d --name forgemap --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:8080:8080 \
  -v forgemap-data:/data \
  -v "$PWD/notes:/notes:ro" \
  ghcr.io/will-luck/forgemap:latest
```

- **The same `-v forgemap-data:/data`** keeps your account, forges and
  settings: nothing is set up again, and setup does not open.
- **`$PWD/notes`** is the folder on the host, and `/notes` is where the
  container sees it, read-only. uid 1000 must be able to read it. Share each
  folder you need the same way, each with its own `-v`.
- **Then type `/notes`** in Settings, **Extra sources**, **Notes folder**,
  and press **Save and apply**. The field says **Found** once the container
  can see it.

## GitHub only

```bash
docker run -d --name forgemap --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:8080:8080 \
  -e GITHUB_TOKEN=github_pat_... \
  -e GITHUB_OWNERS=your-user,your-org \
  -e TZ=Europe/Paris \
  -v forgemap-data:/data \
  ghcr.io/will-luck/forgemap:latest
```

- **Each public repo** of the listed owners becomes a project.
- **Leave `GITHUB_OWNERS` out** to track only the token user's own repos;
  list orgs or other users to track theirs.
- **Private repos stay off.** To show them, add
  `-e FORGEMAP_INCLUDE_PRIVATE=true`: their names, issues, commits and CI then
  show to anyone who can reach the page, so put a login in front of it first
  ([privacy](Privacy-and-Security)).

## Gitea or Forgejo only

```bash
docker run -d --name forgemap --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:8080:8080 \
  -e GITEA_URL=https://git.example.com \
  -e GITEA_TOKEN=... \
  -e GITEA_OWNERS=your-user,your-org \
  -v forgemap-data:/data \
  ghcr.io/will-luck/forgemap:latest
```

- **The same rule:** leave `GITEA_OWNERS` out to track only the token user's
  own repos (not repos you collaborate on, nor your orgs' repos); list orgs
  or other users to track theirs.
- **The token is required.** Gitea and Forgejo need it; without one their
  API refuses the list.
- **Private repos stay off here too:** `-e FORGEMAP_INCLUDE_PRIVATE=true`
  shows them, behind a login.

## Both forges

Set both sets of variables, or write a config file. A repo with the same
name on both forges becomes one project: the first forge holds the primary
(tags, releases, CI, plans), the second is a mirror (stars, its issues, its
latest release).

```yaml
# config/forgemap.yml
site:
  title: Team status
  timezone: Europe/Paris
include_private: false   # true shows private repos: only behind a login
forges:
  - id: gitea
    type: gitea          # or forgejo
    url: https://git.example.com
    token: ${GITEA_TOKEN}
    owners: [acme]
  - id: github
    type: github
    token: ${GITHUB_TOKEN}
    owners: [acme]
    heatmap: false       # the mirrored commits are already counted on Gitea
```

```bash
docker run -d --name forgemap --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:8080:8080 \
  -e GITEA_TOKEN=... -e GITHUB_TOKEN=... \
  -v "$PWD/config:/config:ro" \
  -v forgemap-data:/data \
  ghcr.io/will-luck/forgemap:latest
```

## Docker Compose

One service with the settings of [Both forges](#both-forges): the config
file in `config/forgemap.yml` beside it, and the tokens in a `.env` file
there (Compose reads it), never in the file itself.

```yaml
# compose.yaml
services:
  forgemap:
    image: ghcr.io/will-luck/forgemap:latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      GITEA_TOKEN: ${GITEA_TOKEN}
      GITHUB_TOKEN: ${GITHUB_TOKEN}
    volumes:
      - ./config:/config:ro
      - forgemap-data:/data
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]

volumes:
  forgemap-data:
```

```bash
docker compose up -d
```

- **Only on `127.0.0.1`:** a config file has no sign-in, so put a login in
  front before you open it up ([Behind a login](#behind-a-login)).
- **No healthcheck:** the image has none on purpose. `GET /healthz`
  answers with each source's state if you want one ([API](API)).
- **No config file?** Drop the `./config` line and set the variables of
  [GitHub only](#github-only) or [Gitea or Forgejo only](#gitea-or-forgejo-only)
  under `environment:`, or set none and
  [set it up in the browser](#set-it-up-in-the-browser).

## Behind a login

For a config file or quick-start install, which has no sign-in of its own.
(Set up in the browser, ForgeMap signs you in itself.) Put a reverse proxy in
front that asks for a login. With [Caddy](https://caddyserver.com):

```caddy
status.example.com {
  basic_auth {
    you HASH_FROM_CADDY_HASH_PASSWORD
  }
  reverse_proxy 127.0.0.1:8080
}
```

- **The hash:** `caddy hash-password` prints it for your password.
- **Caddy in the same Compose file?** Use `reverse_proxy forgemap:8080` and
  drop ForgeMap's `ports:` lines.
- **Live updates** pass through: Caddy streams `/events` as it comes.
- **Single sign-on:** a forward-auth proxy such as oauth2-proxy or Authelia
  in front works the same way.

## Images and binaries

| What | Where |
|---|---|
| **Images** | `ghcr.io/will-luck/forgemap` and `willluck/forgemap` on Docker Hub, for amd64 and arm64 |
| **Binaries** | Linux (amd64, arm64, armv7) and macOS (amd64, arm64), on the [releases page](https://github.com/Will-Luck/forgemap/releases) |

Run the binary as `forgemap` with the same variables and `DATA_DIR` set to a
folder it can write, or `forgemap -demo`.

### Checking a download

Each release lists the SHA-256 of every binary in `SHA256SUMS`. From 0.3.2
the binaries and the ghcr.io image also carry signed build provenance, which
shows they were built by this repository's release workflow. With the
[GitHub CLI](https://cli.github.com/):

```bash
gh attestation verify forgemap-linux-amd64 --repo Will-Luck/forgemap \
  --signer-workflow Will-Luck/ForgeMap/.github/workflows/release.yml
gh attestation verify oci://ghcr.io/will-luck/forgemap:0.3.2 --repo Will-Luck/forgemap \
  --signer-workflow Will-Luck/ForgeMap/.github/workflows/release.yml
```

## Tokens and scopes

ForgeMap only reads. Give it a token that can only read.

### Gitea and Forgejo

An access token (Settings, Applications) with `read:repository`,
`read:issue`, `read:user` and `read:organization`. A token is required:
without one the API answers 401 and the forge's source shows as failing.

### GitHub

A fine-grained token with read-only **Metadata**, **Contents**, **Issues**,
**Pull requests** and **Actions** on the repos to track (choose "All
repositories" to pick up new ones). Use a fine-grained token where you can.
A classic token with no scopes reads public repos only; for private repos it
needs `repo`, which also allows writing. ForgeMap never writes, but that
token could.

What needs a GitHub token:

- listing an owner's repos (without one, only repos the projects file names
  are read);
- full detail: tags, commits, PRs, CI runs, the changelog and plans;
- the contribution calendar for the ship log, and the search that finds
  issues filed from ideas;
- anything private.

### Rate limits

- **Without a token** GitHub allows 60 requests an hour, so a tokenless
  forge reads each named repo lightly: the repo, its open issues and its
  latest release, every 30 minutes. In Settings and setup such a forge
  shows as **No token: public repos only**, and **Add a token** gives it
  one later.
- **With a token** the limit is 5,000 an hour, and every read is conditional
  (ETags), so unchanged data costs little.
- **A spent limit** is named in the forge's status with the time it resets,
  and the forge is asked nothing until then.

### Self-signed certificates

**Set up in the browser:** add the forge as usual. When its certificate is
self-signed, made for another name or out of date, **Connect** comes back
with the certificate: who it was issued to and by, its last valid day and
its fingerprint (SHA-256). If you can, compare the fingerprint with the one
your browser shows for the forge's own page. Then tick **Trust this
certificate for this forge**, paste the token again and press **Connect**.
ForgeMap then accepts that certificate, and no other, from that address;
its name, dates and issuer are not checked again.

The forge's page in Settings shows the trusted fingerprint and **Stop
trusting**. When the forge gets a new certificate, the overview says so and
the forge's page shows the new one with **Trust the new certificate**. A
forge that moves to a certificate from a public authority no longer needs
one trusted: press **Stop trusting**. GitHub's certificate is always
checked the normal way: when it is refused, something on your network
answers for GitHub, and the way out is the one below.

**With a config file, or for GitHub:** a forge whose certificate is signed
by your own CA fails with "a certificate ForgeMap does not trust". Mount the
CA file and point `SSL_CERT_FILE` at it:

```bash
  -v "$PWD/certs/forge-ca.pem:/certs/forge-ca.pem:ro" \
  -e SSL_CERT_FILE=/certs/forge-ca.pem \
```

`SSL_CERT_FILE` replaces the image's own list of public roots, so when the
same install also reads GitHub, make the file the public roots with your CA
added.

## Docker

- **Image:** Alpine, runs as uid 1000, listens on `8080`, no `HEALTHCHECK`
  (`GET /healthz` answers with each source's state if you want one; set up
  in the browser and asking for sign-in, only whether all is well).
- **`/data`** is a volume: `state.json` (events for 90 days, probe history)
  and the last good projects and ideas files. Set up in the browser, it also
  holds `settings.json` (mode 0600): the forge tokens in plain text, the
  password hash, the signing secrets and the feed key, so treat a copy of
  the volume as a secret. Use a named volume, or a directory uid 1000 can
  write.
- **`/config`** is where `forgemap.yml` is read from. Bind-mount the
  directory, read-only.
- **Locked down:** the commands above add `--read-only`, `--cap-drop ALL`
  and `--security-opt no-new-privileges` (in Compose: `read_only`,
  `cap_drop`, `security_opt`). ForgeMap writes only to `/data` and needs no
  Linux capabilities. The demo also writes to `/tmp`: run it read-only
  with `--tmpfs /tmp` too.
- **Tokens** come in as `-e` variables and are named in the file as
  `${GITHUB_TOKEN}`.
- **Notes:** mount the notes folder read-only. See
  [Notes](Features#notes). Set up in the browser, see
  [Share a folder](#share-a-folder).

### Containers on the page

Containers are optional. With `docker.feed` or `docker.host` set, "Where it
runs" shows each project's containers (see
[Where it runs](Features#where-it-runs)).

| Setting | How | Notes |
|---|---|---|
| none | | Nothing about containers is shown |
| `docker.feed` | A host cron runs [`scripts/docker-feed.sh`](https://github.com/Will-Luck/forgemap/blob/main/scripts/docker-feed.sh) every minute; mount its directory read-only at `/feed` | No Docker socket in the container. The safe default |
| `docker.host` | The Engine API: `tcp://socket-proxy:2375` or `unix:///var/run/docker.sock` | Prefer a socket proxy that allows only container listing. A mounted socket gives control of Docker even with `:ro`, and needs `--group-add` with the socket's group |

## Configure it further

One YAML file, `/config/forgemap.yml` (`FORGEMAP_CONFIG` names another path),
with `${VAR}` expansion so tokens stay in the environment. Every key, its
default and an example are in [docs/configuration.md](Configuration-Reference);
[forgemap.example.yml](https://github.com/Will-Luck/forgemap/blob/main/forgemap.example.yml) is a complete file to copy.

| Section | What it sets |
|---|---|
| [`site`](Configuration-Reference#site) | Page title, time zone, the names notes use for you |
| [`include_private`](Configuration-Reference#include_private) | Whether private repos show at all (off by default) |
| [`forges`](Configuration-Reference#forges) | Each Gitea, Forgejo or GitHub account: URL, token, owners, heatmap |
| [`projects`](Configuration-Reference#projects) | An optional [projects file](Configuration-Reference#the-projects-file): names, categories, grouped repos, containers, URLs to probe, holds, relations |
| [`ideas`](Configuration-Reference#ideas) | Idea labels, an optional [ideas file](Configuration-Reference#the-ideas-file), the filed-idea marker |
| [`needs_you`](Configuration-Reference#needs_you) | Which labels, assignments and review requests wait on you |
| [`notes`](Configuration-Reference#notes) | An optional notes folder |
| [`plans`](Configuration-Reference#plans) | Where plan files live in each repo |
| [`docker`](Configuration-Reference#docker) | A feed file or the Docker Engine API |
| [`probes`](Configuration-Reference#probes) | Whether repo homepages are probed |
| [`listen`, `data_dir`](Configuration-Reference#listen-and-data_dir) | Address and state directory |

Without a file, the [environment variables](Configuration-Reference#environment-variables)
above make an env-only setup.
