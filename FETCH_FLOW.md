# How data gets in — the fetch flow

This documents every inbound data path: what it reads, when, what it writes, and
what breaks if it's unavailable.

**Everything inbound is read-only.** Nothing is ever posted, sent, or modified in
any connected service. The only things this system writes are local
files in this folder and (optionally) a local LogSeq graph.

---

## The shape of it

```
                        ┌──────────────────────────────────────┐
  Search ───meetings───▶ │                                      │
  Search ───docs/PRs───▶ │   Scheduled tasks (Cowork)           │
  Slack  ───2 channels─▶ │   • morning-briefing   ~08:00 wkdy   │──▶ today.md
  Drive  ───recaps─────▶ │   • evening-braindump  ~17:00 wkdy   │──▶ tasks.md
  Zoom   ───summaries──▶ │   • sync-daily-status  ~18:30 wkdy   │──▶ worklog.md
  Gmail  ───(fallback)─▶ │   • reconcile-open-items  Mon 08:00  │──▶ config.md
  Web    ───news───────▶ │                                      │──▶ *.html
                        └──────────────────────────────────────┘
                                        │
                                        └──▶ LogSeq graph (optional writeback)
```

---

## 1. Enterprise search connector — meetings + internal documents

| | |
|---|---|
| **Tools** | `meeting_lookup`, `search`, `chat`, `read_document`, `user_activity` |
| **When** | Morning (today's meetings), evening (tomorrow's), reconcile (Mondays), on-demand |
| **Writes to** | The meetings widget in `dashboard.html`, the "Meetings today" section of `today.md` |
| **Toggle** | `feature_meetings_widget` |

- `meeting_lookup` reads **your own calendar** — omit `peer` / `calendar_ids`. Pass `after`/`before` as a window (yesterday → tomorrow for "today").
- `search` is **keyword-only** — short discriminative terms. No full sentences, no boolean, no synonym-stuffing. Filters that matter: `from:"me"`, `app:"gitlab"`, `app:"jira"`, `updated:"past_week"`.
- Used by `reconcile-open-items` to find merged pull requests and closed tickets so finished work gets auto-closed.

**Privacy rule:** meeting results contain Zoom join links, dial-ins and passcodes. **Only title + start time are ever extracted.** Credentials are never written to any file.

**If unavailable:** the meetings widget is omitted; everything else works. A plain calendar connector can substitute for meetings but not for document search.

## 2. Google Drive — daily status recaps from the workstation

| | |
|---|---|
| **Tools** | `search_files`, `read_file_content` |
| **When** | `sync-daily-status`, weekdays ~18:30 (after the 17:57 workstation cron writes) |
| **Writes to** | `worklog.md` (raw + brag sheet), `tasks.md` (checkboxes, next steps), `config.md` (streak, `last_synced_date`) |
| **Toggle** | `feature_daily_status_sync` · needs `drive_folder_id` |

**Flow:** an agent on the dev box collects git activity per work directory → synthesizes one Markdown file per weekday named `Daily Status YYYY-MM-DD` → uploads to a Drive folder. This side then ingests it.

- Discovery: `search_files` with `parentId = '<drive_folder_id>'`.
- **Idempotent** via `last_synced_date` — only dates strictly after it are pulled, so re-runs are safe and the first run backfills.
- Expected sections in each recap: `**TL;DR:**`, `## What I worked on` (`### <repo> — <topic>` + commit bullets), `## Blockers / open decisions`, `## Carryover / next steps`, and a final `> YYYY-MM-DD: …` line that is already brag-sheet-ready.
- Repo → task mapping lives in `config.md` (`repo_task_map`).

**Why it exists:** this is the path that keeps progress current on days the user forgets to braindump entirely. It's the most valuable single automation.

**If unavailable:** progress only updates from the evening braindump.

## 3. Zoom — meeting summaries → tasks

| | |
|---|---|
| **Tools** | `search_meetings`, `get_meeting_assets` |
| **When** | Evening (primary), morning (overnight catch-up), on-demand via `Sync meetings` |
| **Writes to** | LogSeq meeting pages + journal entries; `config.md` (`last_zoom_sync`) |
| **Toggle** | `feature_zoom_meeting_sync` |

1. `search_meetings(from, to)` in **UTC ISO** → returns `meeting_uuid`, `topic`, `host_name`, `attendees`, `has_summary`, `has_summary_permission`.
2. `get_meeting_assets(meetingId=<uuid>)` → two usable fields:
   - **`my_notes.content_markdown`** — ⭐ preferred. Clean structure (`## Key Outcomes`, `## Decisions Made`, `## Risks/Escalations`, `## Pending Confirmation`, `## Action Items` already per-person), no link noise.
   - **`meeting_summary.summary_markdown`** — AI Companion summary (`## Quick recap`, `## Next steps` with per-person `### <Person>`, `## Summary`). Carries inline `tasks.zoom.us` links that must be stripped.

**Three gotchas that cost real debugging time:**
- ⚠️ **Responses are 75–165k characters** because they bundle the full transcript. Always extract the two summary fields **via a subagent**; pulling inline will blow up a scheduled run.
- ⚠️ **`has_summary: false` does not mean empty.** For meetings hosted by someone else the AI summary is often unshared — but `my_notes.content_markdown` is still retrievable, and it's usually the better source.
- ⚠️ **Transcripts garble proper nouns** (a tool name rendered as an unrelated brand, an acronym rendered as a similar-sounding word, a protocol name mis-split into two words). Correct against known names; if genuinely unclear, write plainly and tag `#question` rather than guessing.

**Idempotency:** a meeting is skipped if `pages/Meetings___<date> <Short Name>.md` already exists. Combined with `last_zoom_sync`, re-runs can't duplicate.

**If unavailable:** falls back to Gmail (§5), then to the user pasting a summary into chat.

## 4. Slack — news channels (read-only)

| | |
|---|---|
| **Tools** | `slack_read_channel` (~15 messages per channel) |
| **When** | Morning, and on-demand via `News` |
| **Writes to** | `news_archive.json` → baked into `news.html` |
| **Toggle** | `feature_news_page` · needs `news_channels` |

- Channels are configured in `config.md`, not hardcoded.
- Each item gets the external article link **plus** a Slack permalink: `https://<workspace>.slack.com/archives/<channelID>/p<ts-without-dot>` (ts `1784132387.469629` → `p1784132387469629`).
- Login/support/complaint noise is filtered out; genuine tips and evals are kept. Poster credited by first name.
- **Never posts or reposts.** Strictly a personal digest.

## 5. Gmail — Zoom fallback only

| | |
|---|---|
| **Tools** | `search_threads`, `get_thread` |
| **When** | Only when the Zoom connector can't reach a meeting |
| **Query** | `from:no-reply@zoom.us subject:"Meeting assets" after:YYYY/MM/DD` |

The HTML body carries `<h2 id="quick-recap">`, `<h2 id="next-steps">` with per-person `<h3>` lists, and `<h2 id="summary">`. Other zoom.us mail (join notices, deleted-meeting notices) is ignored.

## 6. Web search — field news

Morning only. 3–5 filtered items, interests taken from `profile.md`. Preferred sources come from `profile.md` — list the publications that actually matter for the user's field. Feeds the news card and `news_archive.json`.

---

## Outbound: the LogSeq writeback

The only non-local write path, and the only one that can damage something. Toggle: `feature_logseq_writeback`.

**Hard constraints:**
1. **Never edit `logseq/config.edn`** — malformed EDN breaks the graph on load.
2. **Never edit a `{{query …}}` block** or its `query-table::` / `query-properties::` children.
3. **Never bulk-reformat a file** — surgical single-line edits only.
4. Only three task markers are valid: `LATER` → `NOW` → `DONE`. Anything else (`TODO`, `DOING`, `WAITING`, lowercase) vanishes from every query.
5. Progress = a **single-token replacement** on the existing line. Never rewrite the text, move the line, or drop the trailing `[[Project]]` ref.
6. Page filenames encode `/` as three underscores: `[[Meetings/2026-08-11 Bo Sync]]` → `pages/Meetings___2026-08-11 Bo Sync.md`.
7. Date links use display format with ordinals (`[[Aug 11th, 2026]]`), not ISO. Filenames stay `2026_08_11.md`.
8. After writing, tell the user to reindex (**Cmd+Shift+R**).

---

## Failure behaviour, in one line

Every connector is optional. If one is missing or a toggle is `off`, the
corresponding section is **omitted entirely** — never rendered broken or empty —
and the rest of the system continues to work. The core (tasks, focus, worklog,
brag sheet, streak) needs no connectors at all.
