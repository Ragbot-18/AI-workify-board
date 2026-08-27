# config.md — settings for the workflow
#
# ▶ SETUP: copy this file to `config.md` and fill in the values marked TODO.
#   Anything you leave blank is skipped gracefully — you do not need all of it
#   to get value. Start with the Schedule section and add connectors later.

## Features — turn sections on/off
<!-- ▶ START MINIMAL. The default below is the *quiet* setup: tasks, focus and
     streak only. Turn things on as you decide you want them. This exists
     because the full build is too verbose for most people as a starting point.
     Values: on | off -->
# — dashboard sections —
feature_focus_card: on            # today's 1–2 micro-steps (the core of the tool)
feature_task_progress: on         # per-task progress bars
feature_streak: on                # momentum / streak counter
feature_meetings_widget: off      # today's/tomorrow's meetings (needs Glean or Google Calendar)
feature_news_card: off            # news summary on the dashboard (needs web search)
feature_brag_sheet: off           # accumulated wins card
feature_wins_strip: off           # "logged this session" strip
feature_chat_pointer: off         # banner pointing at the sidebar cockpit artifact
# — extra pages —
feature_news_page: off            # news.html + 7-day archive (needs Slack for channel highlights)
feature_roadmap_page: on          # tasks.html — promised / achieved / next steps / parked
feature_cockpit_artifact: off     # Cowork sidebar artifact with chat + run buttons
# — automations —
feature_morning_briefing: on      # weekday morning run
feature_evening_braindump: on     # weekday evening nudge
feature_daily_status_sync: off    # ingest workstation recaps from Drive
feature_zoom_meeting_sync: off    # ingest Zoom summaries → tasks/notes
feature_reconcile: off            # weekly cross-check of open items against reality
feature_logseq_writeback: off     # write progress back into a LogSeq graph

## Stock portfolio  (optional)
<!-- Comma-separated tickers, e.g. NVDA, AMD, TSM. Leave blank to skip the
     stock line in the morning briefing entirely. -->
tickers:

## Schedule (your local timezone)
<!-- These are documentation only — the real schedule lives in the scheduled
     tasks. Keep them in sync so future-you knows what's meant to run when. -->
morning_briefing: 08:00 weekdays (Mon–Fri)
evening_braindump: 17:00 weekdays (Mon–Fri)
daily_status_sync: 18:30 weekdays (Mon–Fri)

## Daily-status sync — Google Drive  (optional, needs the Google Drive connector)
<!-- TODO: If you run an agent on a workstation that writes a daily recap file
     to Drive, put that folder's ID here. Get it from the folder URL:
     https://drive.google.com/drive/folders/<THIS_PART_IS_THE_ID>
     Expected filenames: "Daily Status YYYY-MM-DD".
     Leave blank to disable the auto-sync. See README §"Workstation cron". -->
drive_folder_id:
last_synced_date:

## Zoom connector  (optional, needs the Zoom connector)
<!-- No IDs needed — it reads your own meetings. Notes:
     search_meetings(from,to UTC) → meeting_uuid;
     get_meeting_assets(meeting_uuid) → meeting_summary.summary_markdown
                                      + my_notes.content_markdown
     Prefer my_notes (cleaner per-person Action Items). Responses are
     75-165k chars (they bundle the transcript) — always extract via a
     subagent, never inline. has_summary:false STILL often has my_notes
     (e.g. meetings hosted by other people). -->
last_zoom_sync:

## LogSeq graph  (optional — forward-looking work: next steps, blockers, backlog)
<!-- TODO: absolute path to your LogSeq graph folder, if you use one.
     The graph holds what you're SUPPOSED TO DO NEXT; tasks.md holds what
     you're doing now. Leave blank to disable graph reads/writes. -->
logseq_graph_path:

## Slack news channels  (optional, needs the Slack connector)
<!-- TODO: channels to build the news page from. Find an ID by opening the
     channel → View channel details → the ID is at the bottom.
     Format: one per line as `name | ID | what it's for`
     Leave the list empty to build the news page from web search only. -->
news_channels:
# #ai-tools            | CXXXXXXXX | internal AI-tooling tips & model evals
# #news-ai-ml-industry | CXXXXXXXX | industry / AI / silicon news links

## Zoom garble corrections (transcription fixes applied before writing notes)
<!-- TODO: Zoom AI transcripts reliably mangle proper nouns — product names,
     acronyms, people. List corrections here as you hit them.
     Format: wrong -> right, one per line. -->
garble_corrections:
# WrongName -> RightName

## Repo → task mapping  (optional)
<!-- TODO: if your daily recaps mention repo names, map them to your task IDs
     so the sync can tick the right boxes. Format: repo -> Tn -->
repo_task_map:
# my-repo-a -> T1
# my-repo-b -> T2

## Streak (auto-maintained by the evening protocol — leave as-is)
current_streak: 0
longest_streak: 0
last_braindump_date:
total_braindumps: 0

<!-- Streak = consecutive weekdays with an evening braindump logged.
     Weekends don't break it. It's deliberately forgiving: the point is
     momentum, not punishment. -->
