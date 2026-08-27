# Anti-Overwhelm Work Dashboard

> ## ▶ START HERE
> **You don't have to read this file.** Put this folder somewhere Claude Cowork
> can reach, open a Cowork session in it, and type:
>
> ```
> set me up
> ```
>
> Claude reads `CLAUDE.md` automatically, notices there's no `profile.md` yet, and
> walks you through setup conversationally — then writes the config files for you.
> **No Markdown editing required.**
>
> Everything below is reference for when you want to understand or change something.

A personal work-tracking system that runs entirely on **a folder of Markdown +
HTML files** and **Claude Cowork scheduled tasks**. No app, no server, no
database. You talk to it; it does the bookkeeping.

Built by Raghav Prasad during a hardware design-verification internship, 2026.
Designed for people who lose track of what they did, freeze when the task list
gets long, and want a paper trail without maintaining one by hand.

---

## What it actually does

| Feature | What you get |
|---|---|
| **Morning briefing** (auto, weekdays) | Filtered field news, your meetings today, and **only the top 1–2 micro-steps** — never the full task list |
| **Evening braindump** (auto, weekdays) | You type one messy paragraph; it updates your task statuses, appends a polished "brag sheet" line, and records exactly where you stopped so tomorrow is a cold-start-proof |
| **Daily-status sync** (auto, weekdays) | Ingests recap files an agent writes on your workstation → keeps progress current even on days you forget entirely |
| **Meeting notes → tasks** (auto) | Pulls Zoom AI summaries / My Notes, turns *your* action items into tracked tasks, and separately tracks what you're **blocked on from other people** |
| **Dashboard** (`dashboard.html`) | Today's focus, task progress bars, streak, meetings, recent wins |
| **News page** (`news.html`) | 7-day date-tabbed archive; web headlines + curated Slack channel highlights, colour-coded by topic |
| **Task roadmap** (`tasks.html`) | Per task: promised · achieved · next steps · parked-with-reason. Copy-to-Markdown for pasting into Confluence |
| **Cockpit artifact** | A Cowork-sidebar companion with a chat box grounded in your board, plus buttons to fire the morning/evening runs |

The design principle throughout: **reduce cognitive load.** The daily view shows
one or two tiny steps. Everything else is one keyword away but hidden by default.

---

## Prerequisites

- **Claude Cowork** (desktop app) with access to a folder on your machine.
- **Optional connectors** — each unlocks one feature; all are optional and the
  tool degrades gracefully without them:

| Connector | Powers | Required? |
|---|---|---|
| *(none)* | Tasks, worklog, brag sheet, dashboard, roadmap, streak | Core — always works |
| **Enterprise search** (developed against Glean; or a plain calendar connector) | Meetings in the briefing, meeting prep, internal doc lookups | Recommended |
| **Slack** | Curated news channels on the news page (read-only) | Optional |
| **Zoom** | Auto-ingest of meeting summaries → tasks | Optional |
| **Google Drive** | Daily-status sync from a workstation agent | Optional |
| **Gmail** | Fallback for Zoom summaries when the connector can't reach one | Optional |

> **Note on corporate API allowlisting:** some organisations restrict API access
> by source IP. If you run anything that calls a model API **with an API key** from
> a machine outside your corporate network, check with your IT team first — a VPN or
> mesh-network path is usually the sanctioned answer. Tools authenticated via
> enterprise SSO (like Claude Cowork or Claude Code) are typically unaffected.

---

## Setup

### 1. Create the folder and copy the files
Put these in a folder Cowork can access (e.g. `~/Work Dashboard/`):

```
CLAUDE.md          ← the brain: rules + protocols (generic, keep as-is)
profile.md         ← YOU: role, priorities, people, how your brain works
config.md          ← IDs, paths, schedule, connector settings
tasks.md           ← your task list
worklog.md         ← braindumps + brag sheet
today.md           ← regenerated each morning
dashboard.html     ← the view
news.html          ← news archive        (+ news_archive.json)
tasks.html         ← task roadmap
```

Copy the two templates and fill them in:
```bash
cp config.template.md  config.md
cp profile.template.md profile.md
```
`profile.md` is the **only** file that should contain anything personal.
Everything in `CLAUDE.md` is mechanics and stays the same for everyone.

### 1b. Start minimal — turn features on as you want them
`config.md` has a **Features** block (`feature_*: on|off`). The template defaults
to a deliberately quiet setup — **focus card, task progress, streak, roadmap** —
because the full build is too verbose as a starting point. Anything set to `off`
is omitted entirely, not rendered empty. Flip things on one at a time:

| Want | Turn on | Needs |
|---|---|---|
| Meetings on the dashboard | `feature_meetings_widget` | Enterprise search or calendar |
| A news page with a 7-day archive | `feature_news_page`, `feature_news_card` | Web search (+ Slack for channel highlights) |
| Auto-progress even when you forget | `feature_daily_status_sync` | Google Drive + the workstation cron |
| Meeting notes → tasks automatically | `feature_zoom_meeting_sync` | Zoom |
| Weekly "what's actually still open" | `feature_reconcile` | Enterprise search |
| A sidebar companion with chat | `feature_cockpit_artifact` | — |

See **`FETCH_FLOW.md`** for exactly what each connector reads, when, and what
breaks if it's missing.

### 2. Point Cowork at the folder
Open Cowork, grant access to the folder. `CLAUDE.md` auto-loads in every session
started there — that's what makes the assistant behave correctly with no prompting.

### 3. Enable the connectors you want
In Cowork's connector settings, connect the ones from the table above that you
care about. Then add their IDs to `config.md` (Drive folder ID, Slack channel
IDs). Skip any you don't want.

### 4. Create the scheduled tasks
Ask Claude in that folder, verbatim:

> Read CLAUDE.md, then set up my scheduled tasks: a weekday morning briefing, a
> weekday evening braindump nudge, and (if I've set a drive_folder_id) a weekday
> daily-status sync. Use the protocols in CLAUDE.md as the prompts. Tell me what
> times you used.

Then click **Run now** once on each so it pre-approves the connector permissions
— otherwise the first scheduled run stalls on a permission prompt.

### 5. Seed your tasks
Just talk to it: `Add task: <describe it in plain words>`. It breaks each one
into micro-steps for you. You never format anything by hand.

---

## Daily use — the whole interface is trigger words

| Say this | It does |
|---|---|
| `Good morning` | Run the morning briefing now |
| `EOD` | Evening braindump — dump one messy paragraph, it files everything |
| `Add task: ...` | Capture a task, broken into micro-steps |
| `Master View` | Show the full task list (the *only* way to see everything) |
| `Roadmap` | Regenerate the task roadmap page |
| `News` | Rebuild the news page now |
| `Brag sheet` | Show your accumulated wins |
| `What's next` | 1–2 triaged next steps from the backlog |
| `Break down <task>` | Split a task into concrete sub-tasks |
| `Prep me for <meeting>` | Meeting prep pulled from calendar + docs |
| `Context: <topic>` | Look up an internal project/acronym |
| `Reconcile` | Cross-check open items against reality; close what's shipped |
| `Sync meetings` / `Sync status` | Pull meeting notes / workstation recaps now |
| `Refresh cockpit` | Re-bake the sidebar artifact |

---

## Optional: the workstation cron

The daily-status sync ingests recap files written by an agent on your dev box.
To set that up, SSH to your workstation, start Claude Code in your work
directory, and paste this:

> I want a daily status recap generated automatically. Please:
> 1. Write a script that, for each of my active work directories, collects
>    today's git activity (commits with messages, branch names, repo names) plus
>    any notes I've left, and skips directories with no activity.
> 2. Have it synthesize one Markdown file per weekday named
>    `Daily Status YYYY-MM-DD` with these sections: a `**TL;DR:**` line,
>    `## What I worked on` (a `### <repo> — <topic>` subsection per repo with
>    commit bullets), `## Blockers / open decisions`,
>    `## Carryover / next steps` (numbered), and a final one-line
>    `> YYYY-MM-DD: <summary>` suitable for pasting into a status report.
> 3. Upload it to my Google Drive folder `<YOUR_FOLDER_ID>`.
> 4. Install it as a cron job on weekdays at 17:57 local time, and make idle
>    days short-circuit before any LLM call so quiet days cost nothing.
> 5. Show me the cron line and how to check the logs.

Then put that Drive folder's ID in `config.md` as `drive_folder_id`. The Cowork
side picks it up from there — it only ingests dates newer than
`last_synced_date`, so re-runs are safe and the first run backfills.

---

## Customising the look

All three HTML pages share a control bar (bottom-right): **light/dark theme** and
**A− / A / A+** font sizing, both persisted in `localStorage`. Light mode is a
cream-and-brown palette with jewel-tone accents; dark is the default. Pages are
fluid-width (`min(1560px, 94vw)`).

If you regenerate a page by hand, preserve three things or you'll lose the
customisation: the `.ctrlbar` block and its script, the
`html[data-theme="light"]` CSS block, and the `max-width` rule. This is written
into `CLAUDE.md` so the scheduled tasks respect it automatically.

---

## Design notes / gotchas worth knowing

- **`tasks.md` is what you're doing; a LogSeq graph (optional) is what you're
  supposed to do next.** Keeping intent and progress in separate stores is what
  lets the briefing pick genuinely useful micro-steps.
- **Zoom's `get_meeting_assets` returns 75–165k characters** because it bundles
  the full transcript. Always extract the summary fields via a subagent; pulling
  it inline will blow up a scheduled run.
- **`has_summary: false` doesn't mean there's nothing** — for meetings hosted by
  someone else, the AI summary is often unshared but `my_notes.content_markdown`
  is still readable. That's usually the *better* source anyway (cleaner
  per-person action items, no link noise).
- **Zoom transcripts garble proper nouns.** Keep a correction list in
  `CLAUDE.md` and never let a garbled term become a task. When genuinely
  unclear, write it plainly and tag it as a question.
- **When two people give conflicting instructions, don't let the tool pick.**
  It should annotate both items with which supersedes and surface the collision.
  That was the single most valuable thing this system caught.
- **Auto-close tasks only on specific evidence** (a matching MR, commit, or
  ticket). Ambiguous matches go to a "please confirm" list — a false close
  loses real work.
- **Never write meeting Zoom links, dial-ins, or passcodes** into any file.

---

## Adapting it to a different job

The psychology and architecture are the portable parts. To repoint it:

1. Rewrite `profile.md` — role, mission, priorities, people, tone.
2. Update the news filter interests in `profile.md`.
3. Swap the connector IDs in `config.md`.
4. Delete `tasks.md` / `worklog.md` contents and start fresh.
5. Leave `CLAUDE.md` alone unless you're changing *how* it behaves.

Nothing in the mechanics is specific to design verification — it just needs to
know what you care about and what "next" means for you.
