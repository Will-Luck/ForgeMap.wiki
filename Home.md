# ForgeMap

ForgeMap is a self-hosted, read-only page that shows every project on your
Gitea, Forgejo and GitHub accounts: what is active, what is deployed, and
what waits on you. For a picture tour of every page, see the
[README](https://github.com/Will-Luck/forgemap#readme).

**Try it in one command** (invented demo data, no token, no network):

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/will-luck/forgemap -demo
```

> **Sign-in is there only when you set it up in the browser:** with a config
> file or the quick-start variables, anyone who can reach the page sees what
> it shows. Read [Privacy and Security](Privacy-and-Security) before you
> point it at your own forges.

## Wiki pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | The demo, set up in the browser, GitHub only, Gitea or Forgejo only, both, Docker Compose, behind a login, tokens and scopes, Docker |
| [Privacy and Security](Privacy-and-Security) | What the page shows to anyone who can reach it, and how to keep it private |
| [Features](Features) | Project states, Needs you, how projects form, notes, ideas, plans, ship log, map |
| [Configuration Reference](Configuration-Reference) | Every setting, its default and an example |
| [FAQ and Known Limits](FAQ-and-Known-Limits) | Common questions and what it does not do yet |
| [API](API) | Each read-only endpoint, its keys, `/healthz` for monitors, a dashboard example |

Changes between versions are in the
[CHANGELOG](https://github.com/Will-Luck/forgemap/blob/main/CHANGELOG.md).
