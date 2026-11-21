# FAQ and Known Limits

This page answers common questions and lists what ForgeMap does not do yet.
Back to the [README](https://github.com/Will-Luck/forgemap#readme).

## Questions

- **Does it write anything to my forges?** No. Every call is a read.
- **What does it store?** Only `/data/state.json` (mode 0600) and the last
  good copies of the projects and ideas files, plus, on an install set up
  in the browser, `/data/settings.json` (its settings, tokens, password
  hash and feed key; mode 0600).
- **Does it have a sign-in?** Set up in the browser, yes: one account, with
  no other users and no single sign-on. A config file or quick-start
  install has none; put a login in front of it
  ([Behind a login](Installation#behind-a-login)), or move it to Settings
  with `forgemap -import-config`
  ([how](Installation#move-a-config-file-install-to-settings)).
- **Where is the Settings page?** Only an install set up in the browser has
  one. On a config-file or quick-start install `/settings` says so and
  links to the steps that move it.
- **GitLab, Bitbucket, several Docker hosts, more users, notifications?**
  Not in this version.
- **Does it need JavaScript?** No. Every page reads the same without it;
  the scripts only add to it. The project board's filters and the ideas'
  kind, size and issue filters work without it. Search, the theme button,
  Surprise me, the ideas' project filter and live updates need it.
- **Does F-Droid's main repo work?** Yes. Its index (about 75 MB) is
  streamed and only the packages the projects file names are kept. See
  [`fdroid`](Configuration-Reference#the-projects-file).

## Things that trip people up

- **Forks are left out.** A fork becomes a project only when the projects
  file names it, or with `forges[].forks: true` (`FORGEMAP_FORKS=true` in
  the quick start).
- **An empty page says why.** A forge that lists nothing the page can show
  names the reason in its source row, such as "No repos owned by acme: add
  your orgs to owners" or "Forks are left out (forks is off)".
- **An org in `owners` on Gitea or Forgejo** is read from its own list when
  the token has the `read:organization` scope, and from the same list as a
  user when it does not.
- **Label ideas** come from each repo's 10 newest open issues. On a busy
  repo an older labelled issue does not show as an idea, though the
  [issues page](Features#open-issues) lists up to 50.
- **Quote the ideas marker** in YAML: `marker: "forgemap-idea:"`. An
  unquoted value ending in `:` fails to load.
- **`${VAR}` expands only in string fields.** `heatmap: ${H}` fails to load,
  and in flow style quote the value: `{token: "${T}"}`.
- **Notes markers** right after Markdown punctuation (`**@me**`, `(@me)`)
  do not match.
- **Notes symlinks** that leave the notes folder, and absolute symlinks, are
  not followed. Files over 1 MiB are skipped.
- **Plans** need a date at the start of the file or folder name.
- **A long CHANGELOG.md or plan file** is read for its first 1 MiB. An
  Unreleased item is cut at 1024 bytes, and the Unreleased section is read
  for 500 lines.

## Known limits

- **Sign-in can be held shut for new browsers.** Five wrong passwords in 5
  minutes make every browser that has not signed in before wait a minute,
  and someone who keeps guessing can keep that wait going. Nobody gets in
  that way. A browser that has signed in before is not held, and the feed
  key keeps working. Block the guesser at your proxy or firewall; the link
  from `forgemap -reset-password` lets one sign-in skip the wait.
- **One F-Droid index read** can use a few times its 256 MiB read limit in
  memory while it is being read. Name only indexes you trust.

- **Homepage probes** do not refuse NAT64, benchmarking or other reserved
  ranges; they report only up or down and the latency.
- **A forge that has not listed its repos** (a wrong token, or offline)
  holds back new events for up to 10 minutes after start.
- **An outage is dated from its first failed check** (or the stop), up to
  2 minutes before it is confirmed. A viewer whose last visit fell in that
  gap does not see it under "Since you last looked"; it is still in Needs
  you and the activity feed.
