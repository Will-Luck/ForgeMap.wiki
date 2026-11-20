# Features

This page explains what each part of ForgeMap shows and the rules behind it.
Back to the [README](https://github.com/Will-Luck/forgemap#readme).

## Contents

- [What it shows](#what-it-shows)
- [Project states](#project-states)
- [The overview](#the-overview)
- [Open issues](#open-issues)
- [How projects form](#how-projects-form)
- [Needs you](#needs-you)
- [Where it runs](#where-it-runs)
- [Notes](#notes)
- [Ideas](#ideas)
- [Plans and changelogs](#plans-and-changelogs)
- [Ship log and map](#ship-log-and-map)
- [Search](#search)
- [Live updates](#live-updates)

## What it shows

ForgeMap shows each project's state, what is waiting on you, versions and
deploys, CI, issues, plans in progress, a ship log and a map.

Nothing on the page is typed in by hand: every state comes from the forges,
and optionally from a Docker host, HTTP probes, F-Droid and a notes folder.

## Project states

Every project is in one of six states. The overview lists them in this
order.

| State | What it means |
|---|---|
| **Active** | Commits in the last 3 weeks |
| **Live** | Running and answering, no recent commits |
| **On hold** | Parked or frozen on purpose. The badge says **On hold** for both; its icon is a pause when parked and a snowflake when frozen, and the project page says which |
| **Quiet** | Some commits in the last 4 months, nothing running |
| **Dormant** | No commits for 4 months or more |
| **Archived** | Retired or archived |

Active, Live and On hold start open on the overview; the other three start
folded.

## The overview

- **Count tiles:** Projects, Active, Live, Needs you, Open issues (with the
  open PR count) and Shipped in 30 days. The first four jump to their
  section. **Open issues** opens the [issues page](#open-issues), and
  **Shipped in 30 days** opens the [ship log](#ship-log-and-map) at just
  those releases.
- **Commit strip:** one bar per week for 53 weeks. It links to the ship log.
- **Needs you:** up to 8 cards, the rest behind "Show N more". See
  [Needs you](#needs-you).
- **Since you last looked:** what changed in the last 7 days, grouped by
  project. A run of the same change folds into one row ("9 new commits").
  Each project shows at most 3 rows (the rest under "N more") and the block
  at most 12, every project's first row before any project's second. With
  JavaScript it shows what is new since this viewer's last visit, up to 14
  days back, folded and capped the same way (a return within 30 minutes is
  the same visit).
- **All projects:** category filters, then one section per state. Each card
  shows up to 5 chips (such as running version, CI, issues and PRs) and a
  12-week commit sparkline.

## Open issues

The **Open issues** tile opens `/issues`: every open issue and pull request
ForgeMap has read, on one page.

- **Two sections,** Issues and Pull requests, each grouped by project. In a
  project the most recently updated comes first, and a GitHub mirror's
  issues sit under their own heading.
- **Each row** links to the forge and shows the number, title, labels,
  comment count and when it was last updated. A draft pull request says so,
  and a project with several repos names the repo on each row.
- **Up to 50 of each per repo.** Where a repo has more, the page says
  "Showing 50 of 80." and links to the forge for the rest. A repo that has
  not been read yet says "Not read yet."
- **Issues only** for a mirror, and for a GitHub repo read with no token:
  their pull requests are not read.
- **Which 50:** the most recently updated. On Gitea and Forgejo, and on a
  GitHub mirror or a GitHub repo read with no token, the issues are taken
  from the newest opened.
- **At 0** the tile is a plain number, with no link.

The project page still lists a project's 10 newest, and search,
[Needs you](#needs-you) and [label ideas](#ideas) read those 10.

## How projects form

- **Every tracked repo** that the projects file does not claim or hide
  becomes a project.
- **A repo with the same name on two forges** becomes one project: the first
  forge holds the primary (tags, releases, CI, plans), the second is a
  mirror (stars, its issues, its latest release).

## Needs you

These rules feed the overview's **Needs you** list, and each project's
"Waiting on you":

| Verb | When |
|---|---|
| **Fix** | A project's main container has been stopped for 2 minutes, or one the projects file names has been missing for 2 minutes; a `urls:` probe from the projects file failed 2 checks in a row |
| **Deploy** | The running container's version (or the F-Droid build's) is older than the newest version tag |
| **Review** | An open PR, not a draft, with no update for 2 days; a PR that asks for your review (`needs_you.review_requests`) |
| **Confirm** | A project on hold has commits since the hold began: still parked? |
| **Decide** | An open issue or PR with a `needs_you.labels` label (`needs-you`, `decision`); one assigned to you (`needs_you.assigned`); a notes item |

- **"You"** on each forge is the token's user.
- **To flag something** as waiting on you, with no notes at all, label it or
  assign it to yourself.
- **Failing CI** shows on the project's card and page, not in the list.

Settings: [`needs_you`](Configuration-Reference#needs_you).

## Where it runs

Containers are optional. With a Docker source, "Where it runs" shows each
project's containers, their state and running version, and the Deploy rule
compares that version with the newest tag. Each probe shows there too, with
its 24-hour uptime.

A container belongs to a project when:

- the projects file lists it;
- it is named like the project's slug; or
- its `org.opencontainers.image.source` label is one of the project's repo
  pages.

How to connect Docker: [Containers on the page](Installation#containers-on-the-page).

## Notes

Notes are optional (`notes.type: none`). Mount the folder read-only.

### markdown

- **What it reads:** any folder of `.md` files, such as an Obsidian vault.
- **Which project:** a file belongs to a project by its name (`<slug>.md`,
  or the slug with `-` as `_`), by front matter `project: <slug>`, or by the
  projects file's `notes:` list.
- **Decide items:** a list item with a marker (`WAITING:` or `@me` by
  default) is a **Decide** item.
- **The panel:** the note's body shows in the project's Notes panel, and its
  age from front matter `updated:` or the file's time.

### claude-memory

- **What it reads:** a Claude Code memory folder: a `MEMORY.md` index and
  one file per note.
- **Decide items:** a clause that waits on one of your names in `site.you`
  ("awaits Mark", "needs Mark", "Mark's decision") is a **Decide** item.
- **The panel** is called "Claude's notes".

Most people want `markdown` or `none`. Settings:
[Notes folders](Configuration-Reference#notes-folders).

## Ideas

- **From issues:** open issues labelled `idea` or `enhancement`
  (`ideas.labels`) are ideas, on the **Ideas** page and each project's page.
- **Kind and size** come from `kind/*` and `size/*` labels.
- **From a file:** an optional ideas file holds ideas that are not issues
  yet. Each has **File as issue**, a filled-in new-issue link whose last line
  is the `ideas.marker` and the idea's id, so once filed the idea links its
  issue.
- **When the page shows:** the Ideas page and its link show when an ideas
  file is set up or any idea exists. Otherwise there is no link and the
  page answers 404.

On the page, filter by kind and size, pick a project, or press **Surprise
me** for a random idea. With an ideas file, the **Issue** filter shows
**Filed** (every idea that has an issue, ideas from labelled issues
included) or **Not filed**. Settings: [`ideas`](Configuration-Reference#ideas).

## Plans and changelogs

- **Plans:** ForgeMap reads dated plan files from each primary repo
  (`plans.dirs`, by default `docs/plans` and `docs/superpowers/plans`):
  Markdown files named `2026-10-28-new-editor.md`, or dated folders with a
  `plan.md`.
- **Progress:** a plan with some, but not all, of its checkboxes ticked
  shows under "Next up" as "3 of 7", for up to 120 days from its date; at
  most 3, newest first.
- **Changelog:** a Keep a Changelog `CHANGELOG.md` adds its Unreleased
  items.

Settings: [Plans and changelogs](Configuration-Reference#plans-and-changelogs).

## Ship log and map

- **Ship log:** commits per day for 53 weeks, with the busiest day and the
  current streak, then every release of the last 18 months, by month. A
  deployed release has a **running** badge. **Last 30 days**
  (`/ships?days=30`, where the overview's **Shipped in 30 days** tile
  leads) shows only the releases that tile counts; **Show all 18 months**
  goes back.
- **Map:** every project as a star, grouped by category. Colour and the
  corner badge give the state, size gives the last 12 weeks of commits, and
  lines are relations. Hover or focus a star to light up its neighbours.
  A plain list by category sits under the map.

## Search

Press **Ctrl K** (Cmd K on a Mac) or **/** to search projects, ideas, open
issues and commands. Letters match in order, so a few are enough.

The commands: Overview, Ideas (when there are ideas), Ship log, Map, Open
issues, **Toggle theme**, **Refresh now** (unless `refresh: false` turns it
off) and **Surprise me** (when there are ideas). On an install run from a config file or the
quick-start variables, typing **settings** also finds **Settings (off on
this install)**, a link to
[Moving to Settings](Configuration-Reference#moving-to-settings).

## Live updates

- **No reload needed:** cards and project panels change in place, and a
  short message names each new event.
- **Header status:** it says **Live**, which source is failing, or
  Reconnecting. Click it to see every source and its age.
- **Restarts:** after a deploy or a restart the page reconnects on its own.
  After 2 minutes without the server the header says **Offline, retrying**
  and the sources list offers a Reload link.
