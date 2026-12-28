# Maximus PWA - Changelog & Walkthroughs



> **Agent Instruction**: To conserve context window space, read only the first 200 lines of this file to review recent version history. Read further down if a task explicitly references older updates. If this file exceeds 500 lines, move older releases to [CHANGELOG_ARCHIVE.md](./CHANGELOG_ARCHIVE.md).

This file contains the persistent record of all completed tasks, architectural updates, and styling changes made to the Maximus PWA.

## [v157] - 2026-12-25

### Feature: Hybrid Search (FTS + Keyword + Vector RRF), Smart Intent Router & Multi-Turn `+ Continue` Conversation UX (`dc6bfb4d`)
- **Changes**:
  - **Postgres Hybrid Search (`20261226_hybrid_search.sql`)**: Added stored weighted `fts` `tsvector` column (`summary` A, `topics` B, `content` C), GIN + `pg_trgm` indexes, and `hybrid_search_thoughts` RPC fusing full-text, exact substring, and pgvector rankings via Reciprocal Rank Fusion (RRF).
  - **AI & Edge Functions (`_shared/ai.ts`, `manage-thoughts`, `voice-gateway`, `media-ingest`, `gemini-live`, `open-brain-mcp`)**: Switched all search callers to `taskType: "RETRIEVAL_QUERY"` + `hybrid_search_thoughts`, prioritized high-signal OCR fields in `media-ingest` embeddings, added tiered model routing (`fast` / `smart`), expanded `voice-gateway` query prefixes + LLM intent disambiguation for fragments, and upgraded `handleFollowUp` to multi-turn `conversationHistory` with standalone query rewriting.
  - **Maximus Front Screen `+ Continue` UI (`app.js`, `style.css`)**: Added a **`+ Continue`** / **`× End`** conversation bar below Maximus's responses in `#chat-output` with a rolling multi-turn `conversationThread` (up to 6 exchanges) and compact scrollable mini-history so follow-ups stay in context without requiring a `?` from Maximus.

---

## [v161] - 2026-12-27

### Polish: Antigravity Conversation ID Badge (`💬 <id>`) on Coding Task Cards
- **Changes**:
  - **Clickable `💬 <shortId>` Badge (`app.js`, `style.css`)**: Any Coding Task spawned by the Queue Watcher now displays a purple monospace **`💬 <shortId>`** badge on the card header. Clicking it copies the full Antigravity Conversation ID to clipboard (and `🔗 Ref` now includes the Conversation ID too when present).

---

## [v160] - 2026-12-27

### Feature & Efficiency: Instant `⚙️ Processing…` State, Agent Feedback Banner & 99.9% Egress Reduction
- **Changes**:
  - **99.9% Lower Supabase Egress (`watch_coding_queue.py`, `maximus-queue-watcher`)**: Switched Queue Watcher from `list` (`limit: 1000`, ~200 KB/poll) to the ultra-lightweight `list_queued_coding_tasks` server-side filter (~30 bytes when idle — < 0.3 MB/month even at a 5-minute cadence).
  - **Instant `⚙️ Processing…` Feedback (`watch_coding_queue.py`, `app.js`, `style.css`)**: The moment the watcher spawns an Antigravity conversation, it immediately marks the task `in_progress` + `execute_state: 'processing'` + `execute_conversation_id` + `last_agent_note`, so cards show a live **`⚙️ Processing…`** pill and never bounce back to `🚀 Execute`.
  - **Built-In Blocker Feedback Loop (`watch_coding_queue.py`, `app.js`, `style.css`)**: Spawned agents now write plain-English blocker/input notes into `last_agent_note` and flip to `needs_clarification` if they ever need your input, rendered as a highlighted amber banner right on the card.

---

## [v159] - 2026-12-27

### Polish: Hover Tooltips on Coding Task Action Buttons & Rename `Reevaluate` → `📊 Grade Spec`
- **Changes**:
  - **Clear Hover Tooltips (`app.js`)**: Added descriptive `title` tooltips to all 6 Coding Task action buttons (`✨ Improve`, `📊 Grade Spec`, `📝 Raw`, `📝 Edit`, `💾 Save`, `🗑`) explaining what each button does and whether it modifies data.
  - **Renamed `🔄 Reevaluate` → `📊 Grade Spec` (`app.js`)**: Clarified that this button grades how well-written the spec is (1–10) and updates status rather than checking the codebase.

---

## [v157] - 2026-12-26

### Fix & Feature: Yellow Voice Orb Fallback (`MediaRecorder` + Gemini Audio Transcription)
- **Changes**:
  - **Automatic Built-In Browser Fallback (`app.js`, `voice-gateway/index.ts`)**: When Chrome's Web Speech API (`webkitSpeechRecognition`) is unavailable or fails with `network` / `service-not-allowed` (such as inside Antigravity's built-in browser / Electron webviews), the yellow orb now automatically switches to `MediaRecorder` (`🎙 Recording... tap orb to send`) and transcribes the clip via Gemini Flash (`action: 'transcribe_audio'` in `voice-gateway`, tuned with Catholic/Franciscan/Maximus vocabulary hints) before passing it straight to `askMaximus()`.
  - **Preserved Mic Error Messages (`app.js`)**: Stopped `recognition.onend` from immediately wiping out real microphone errors so any browser-level mic block shows clearly for 4.5–5 seconds instead of blinking silently.

---

## [v156] - 2026-12-24

### Polish: Show `🚀 Execute` Button on All `Antigrav Go` Cards (Including `Needs Logging`)
- **Changes**:
  - **All `Antigrav Go` Statuses (`app.js`)**: Expanded the **`🚀 Execute`** button to appear on every card in `STATUS_GROUPS.antigravGo` (`ready_for_antigravity`, `rework_in_antigravity`, and `needs_logging`).
  - **Queue Watcher Fix (`watch_coding_queue.py`)**: Filtered OpenBrain query by `types: ["coding_task"]` (`limit: 1000`) so older queued tasks are always found and picked up cleanly.

---

## [v155] - 2026-12-24

### Feature: 1-Click `🚀 Execute` Button for Autonomous Antigravity Queue
- **Changes**:
  - **1-Click `🚀 Execute` Button (`app.js`, `style.css`)**: Added a **`🚀 Execute`** toggle pill on all `ready_for_antigravity` and `rework_in_antigravity` Coding Task cards. Tapping it (from phone or desktop) sets `metadata.coding_task.execute_now = true` and flips to **`⏳ Queued`** so the Antigravity Scheduled Queue Watcher automatically picks it up and spawns a fresh agent conversation. Tapping again cancels the queue.

---

## [v154] - 2026-12-24

### Fix: Responsive Two-Row Opening Screen Header Buttons on Mobile (`65f4efaf`)
- **Changes**:
  - **Balanced 2-Row Mobile Header (`style.css`)**: Added `@media (max-width: 620px)` and `@media (max-width: 380px)` rules so `.header-actions` stays a single horizontal row on desktop (`> 620px`) and wraps cleanly into two balanced rows (`4` on top, `3` centered underneath) in one compact top-right cluster on mobile phones with zero overflow or clipping.

---

## [v153] - 2026-12-23

### Feature: 1-2-3 Focus HUD, Cross-Column Fill-In Tag, Auto Google Tasks Sync & Gemini Live Compression
- **Changes**:
  - **1-2-3 Focus HUD (`index.html`, `style.css`, `app.js`)**: Added a prominent **`🎯`** header button opening `#hud-panel` (plus a compact `#hud-peek-strip` right under the voice orb) designed for instant phone & desktop execution:
    - **#1 Primary Mission** with `✓ Done` (auto-promotes #2 → #1), persistent `25m / 45m / 90m` focus timer, and `Swap / Edit` picker (real OpenBrain tasks or custom mission).
    - **#2 Secondary (Next Up)** with `↑ Make #1`, `✓ Done`, and `Swap`.
    - **#3 Quick Fill-In (2–5 min)** showing **one card at a time** (with `✓ Done` and `↻ Next`), combining daily auto-resetting micro-routines (seeded with *"Clear 10 things off desk"*, *"Sort 1 War Chart column"*, *"Pop 1 DV tape"*, *"10 pushups"*, *"Quick Inbox triage (3 emails)"*) and only explicitly tagged Fill-In tasks. Synced across phone & desktop via Supabase `hud_config`.
  - **Cross-Column `Fill-In` Tag (`warchart.html`, `warchart.js`)**: Added a **`⚡ Quick Fill-In (2–5 min)`** checkbox inside War Chart's task detail modal (`#wc-detail-dialog`) setting `metadata.warchart_fill_in` so tiny tasks from any column can surface in HUD #3 without leaving their realm.
  - **Auto Google Tasks Two-Way Sync (`app.js`)**: Added silent background `autoSyncGoogle` reusing `sync-google` `pull`/`syncOrder` on boot, foreground return (`visibilitychange`), 10-min visible interval, and 3s post-mutation debounce — guarded by an in-flight lock + 5-min cooldown with quiet status pills (`#hud-sync-pill`, `#tasks-sync-pill`).
  - **Gemini Live `slidingWindow` Compression (`app.js`)**: Added `contextWindowCompression: { slidingWindow: {} }` to `setupPayload.setup` so long voice sessions don't drop at the context limit.

---

## [v152] - 2026-12-20

### Fix: Persist Approved Mary to the Moon Swaps Across Re-Runs
- **Changes**:
  - **Persisted Approved Swaps (`warchart.js`, `sync-google/index.ts`)**: Clicking **`✓ Approve Swap`** now saves the approved swap (`{ date, blockId, startTime, endTime, sacrificeBlockIds }`) in `warchart_config.horariumApprovedSwaps` (auto-pruned after 30 days) and passes `approvedSwaps` to `pack_horarium`. Future **`⚡ Auto-Block Routines`** runs automatically honor approved swaps, skip the sacrificed routine(s) on that date, and never re-prompt for that day.
  - **Clearer `1w | 2w` Tooltip (`warchart.html`)**: Clarified that `1w | 2w` sets how many weeks ahead Auto-Block writes onto Google Calendar (while the Hourly view shows 1 week at a time; use `>` to view Week 2).

---

## [v151] - 2026-12-20

### Polish & Feature: "Routines" Nomenclature (vs. Friary Horarium), "Skip This Time" & "Ask for Exemption"
- **Changes**:
  - **Nomenclature Alignment (`warchart.html`, `warchart.js`, `sync-google/index.ts`)**: Reserved **Horarium** strictly for the obligatory Friary/community schedule and renamed all flowing personal blocks across the War Chart UI to **Routines** (`⚡ Auto-Block Routines`, `⚙ Routines`, `Routine` calendar badge, `Routines Pack Summary & Conflicts`).
  - **`Skip This Time` Conflict Action**: Added one-click **`Skip This Time`** on conflict cards to intentionally skip a routine on a single date (`horariumSkippedOccurrences` persisted in `warchart_config` and auto-pruned after 30 days) so future packs don't re-prompt.
  - **`🙏 Ask for Exemption` Conflict Action**: Added one-click **`Ask for Exemption`** on both Friary and own-calendar Horarium conflicts—automatically creates a high-priority pending task (`Ask Superior for exemption: "<Event>" (<Date>)`) due the day before the event so it lands right in War Chart Inbox and Google Tasks.

---

## [v150] - 2026-12-20

### Feature: Clickable Event Busy/Free Inspector, Shorter Friary-Only Conflict Review & 1-Click M2M Swaps
- **Changes**:
  - **Clickable Google Calendar Event Inspector (`#wc-gcal-event-dialog` in `warchart.html`, `warchart.css`, `warchart.js`)**: Clicking any Google Calendar event in the Hourly Calendar opens a details modal showing full title, time, source calendar, description, direct "Open in Google Calendar ↗" link, direct **Mark as Busy / Mark as Free** Google Calendar write toggle (for writable calendars via `sync-google` `set_event_transparency`), and **Not Mine (I'm Free)** / **Treat as Busy for Me** (`horariumForceBusyEventIds`) overrides for shared Friary calendar events.
  - **Shorter, Smarter Conflict Review**: Restricts `"Not Mine (I'm Free)"` strictly to non-primary/Friary calendars (never prompting on your own primary `apostolate@airmaria.com` calendar) and collapses own-calendar skips into a tidy `<details>` summary.
  - **1-Click Mary to the Moon Swap Proposals (`apply_horarium_swap` in `sync-google/index.ts`)**: When M2M is blocked out of its morning slot, automatically checks whether trading `2:00–3:30 PM` (Siesta + Improve Live Stream) or `6:30–8:00 PM` (Evening Wind-Down) opens a clean 90-minute slot and offers 1-click **`✓ Approve Swap`** buttons.

---

## [v149] - 2026-12-20

### Polish & Fix: Hourly Calendar Side-by-Side Overlap Layout, Vertical Zoom & Rate-Limit Pacing
- **Changes**:
  - **Google Calendar-Style Side-by-Side Overlap Layout (`warchart.js`, `warchart.css`)**: Added `layoutOverlappingBlocks()` in `renderHourlyCalendar()` so overlapping events on the same day/hour render cleanly side-by-side (e.g., 50%/50%) instead of overwriting each other's text.
  - **Vertical Zoom (`− / +`) & Taller Pane (`warchart.html`, `warchart.css`, `warchart.js`)**: Added `− / +` vertical zoom buttons in the Hourly Calendar toolbar (steps `hourHeightPx` from `36px` to `96px`, default `52px`, persisted in `warchart_config`) with CSS `--hour-h` gridline scaling, and raised the draggable calendar resizer cap from `680px` to `900px`.
  - **Google Calendar Write Rate-Limit Fix (`sync-google/index.ts`, deployed live)**: Paced `pack_horarium` and `clear_horarium_range` writes (concurrency `2`, `350ms` spacing) with up to 5 exponential backoff retries on HTTP `403 rateLimitExceeded` / `429` + `Retry-After` support, and collected any remaining per-event errors without aborting the batch so the calendar always refreshes cleanly.

---

## [v148] - 2026-12-20

### Feature: War Chart Phase 2.5 — Native Horarium Auto-Packer (Replaces Reclaim)
- **Changes**:
  - **Backend (`supabase/functions/sync-google/index.ts`, deployed live)**: Added `pack_horarium` and `clear_horarium_range` actions, plus `recurringEventId`, `maximusHorariumId`, and `maximusHorariumDate` on `list_calendar_events`. Reads live Google Calendar events across checked calendars for 1 or 2 weeks (`7` or `14` days) with timezone-accurate local slot math, separates `horarium_block` events from busy obstacles, honors `horariumIgnoredEventIds`, places fixed (`skip`) blocks before flexible (`shift`) blocks, and diffs `create / update / delete / unchanged` in paced batches with zero duplicates on re-runs.
  - **War Chart Toolbar & Hourly Calendar (`warchart.html`, `warchart.css`, `warchart.js`)**: Added `1w / 2w` horizon toggle, 1-click **`⚡ Auto-Block Horarium`**, and **`⚙ Horarium`** buttons inside `#wc-calendar-pane`. Styled Horarium-packed blocks distinctly (`.wc-gcal-block.is-horarium`, green dashed `🔄` badge, click to edit rules).
  - **Horarium Editor & Conflict Review Modals**: Added `<dialog id="wc-horarium-dialog">` for toggling, editing, adding, deleting, or resetting recurring Horarium rules (persisted in `warchart_config`) + **Clear Packed Range** (removes only `horarium_block` events). Added `<dialog id="wc-horarium-conflicts-dialog">` with **`I'm Free (Not Mine)`** to ignore other friars' events on the shared Friary calendar and immediately re-pack, plus a **Mary to the Moon Catch-Up Alert** if a 90-min block can't fit on a day.
  - **Finalized ADHD Horarium Defaults**: Seeded from `b4533a1d` with Mon–Wed Homily (`8:30–9:00`) → Bird's-Eye (`9:00–9:15`), Thu–Sat Quick Stream Check (`8:30–8:45`) → Bird's-Eye (`8:45–9:00`), Mon–Sat protected 90-min Mary to the Moon Deep Block, light/restful Sundays, Friary anchors toggled off by default, and Evening Wind-Down auto-shifting around Feast Day 6–7 PM Recreation.

---

## [v147] - 2026-12-03

### UI Polish: Coding Tasks Filter Dropdown `(All)` Label
- **Changes**:
  - Updated top-level parent project options in the Coding Tasks filter dropdown (`#ct-filter-project` in `app.js`) from `<Project> (Main)` to `<Project> (All)` (e.g., `Chat Ops (All)`, `Maximus Core (All)`) to accurately reflect that selecting a parent project displays tasks across the parent and all of its subtopics.
  - Preserved `(Main)` on task-assignment dropdowns (add task, convert modal, and inline task card selector).

---

## [v146] - 2026-12-01

### Feature: Coding Tasks Last Modified Date, Deployment Stage Tracking & Env-Aware Feature UI Links
- **Changes**:
  - Added a **Last Modified** badge (🕒) to every Coding Task card header and a **Sort: Last Modified** option in \#ct-sort-by\ (\index.html\, \pp.js\, \style.css\) so tasks from the same batch of edits group together immediately.
  - Decoupled deployment stage (\metadata.coding_task.deployed_to\: \local\ | \dev\ | \prod\ + \deployed_at\) from verification status (eeds_verification\ remains intact until formally verified). Added \💻 Local\, \🧪 Dev\, and \🚀 Prod\ badges on every Coding Task card plus an inline Deployment Environment dropdown in the expanded card.
  - Updated enderFeatureBanner()\ with \pplyDeploymentEnvToFeature()\ so AirMaria **Feature UI** links dynamically rewrite to \http://airmaria-local.local\, \https://dev.airmaria.com\, or \https://airmaria.com\ (with matching icon & \(Local)\ / \(Dev)\ / \(Prod)\ label) and refresh immediately when the deployment stage changes.
  - Extended \	asks.py\ with \--deployed-to\ on \status\ and a new \python tasks.py deploy <none|local|dev|prod> <ids...>\ subcommand; updated \GEMINI.md\ and \deploy-to-remote/SKILL.md\ rules.

---

## [v145] - 2026-11-30

### Feature: Non-Blocking Background "Improve" Queue for Coding Tasks
- **Changes**:
  - Updated `maximus-pwa/app.js` with an in-memory `ctImproveJobs` queue so clicking **✨ Improve** on any coding task card fires the Gemini `improve_coding_task` request in the background without popping open the blocking Improve dialog, letting the user scroll down and queue multiple tasks in parallel.
  - Added live state sync (`syncImproveCardUI`) across both the expanded card button (`.ct-btn-improve`) and a compact header status pill (`.ct-improve-pill`) so cards show **Improving...** (with an inline indeterminate `<progress>` spinner), **✨ Review Ready (X/10)** / **✨ Review (X/10)** when ready, or **⚠️ Retry** on error.
  - Clicking **✨ Review Ready** or the header **✨ Review** pill opens `#improve-ct-dialog` instantaneously with pre-computed Gemini output, clarifications, and readiness score; queued states persist across `loadCodingTasks()` refreshes when submitting other tasks.
  - Styled loading, ready, and error states plus accessible native `<progress class="loading-spinner">` animations (`conic-gradient`, `mask-image` fallback, `forced-colors`, `prefers-reduced-motion`) in `maximus-pwa/style.css`.

---

## [v144] - 2026-11-27

### Feature: Dual-Bucket Private AWS S3 + Gemini Vision OCR Ingestion (Saint Max & M2M Studio)
- **Changes**:
  - Provisioned dedicated private AWS S3 buckets (`roderic-maximus-media` for personal Maximus scans/photos and `mary2moon-studio-media` for M2M episode visuals) with private presigned URLs via new zero-dependency Deno SigV4 helper (`supabase/functions/_shared/s3.ts`).
  - Added `analyzeImageWithGemini()` in `supabase/functions/_shared/ai.ts` (and upgraded Gemini calls from deprecated `gemini-2.0-flash` to `gemini-3.8-flash`) for verbatim Markdown OCR, searchable visual descriptions, and auto-tagging.
  - Deployed new `media-ingest` Supabase Edge Function (`presign_upload`, `analyze_and_save`, `sign_urls`, `delete_attachment`) and redeployed `manage-thoughts` and `voice-gateway`.
  - Built shared `media-capture.js` (client-side 480px WebP thumbnailer, 1600px Gemini OCR resizer, direct-to-S3 upload, signed GET URL cache, fullscreen lightbox).
  - Added **📷 Photo & Document OCR** modal to Saint Max PWA (`index.html`, `app.js`, `style.css`) with camera capture, file picker, drag-drop, `Ctrl+V` paste, bucket selector, **"OCR text-only (discard image)"** mode, and private S3 attachment thumbnails in thought detail modals.
  - Added **🖼️ Episode Visuals & Reference Images** gallery to M2M Studio (`warchart.html`, `warchart.js`, `warchart.css`) inside Tab 4 (`Graphics, B-Roll & Checklist`) with upload/drag-drop/`Ctrl+V` paste, auto-append OCR to Research, 1-click **"→ Research"** insert, fullscreen lightbox, and `🖼️ N` card badge pills.

---

## [Unreleased - Pending Verification] - 2026-11-24

### Task: War Chart "To Top" Priority Button on Every Card
- **ID**: `5310a984-e30c-49e8-bf08-7c6b24a06a75`
- **Changes**:
  - Updated `warchart.js` and `warchart.css` so every task card on the Maximus War Chart (Life Board, M2M Series War Chart, and M2M Production Kanban) always displays the 1-click **`⬆` To Top** button without requiring hover.
  - Added `moveCardToTopOfColumn(taskId, colKey)` in `warchart.js`, which immediately sets `metadata.warchart_order = minOrderInColumn - 1000` (switching the column to `manual` sort if it was in `date` sort) and persists via `manage-thoughts` in a single API call.

### Task: Add `workspace_scope` to Task Metadata with Keyword Auto-Detection
- **ID**: `2876637b-91be-4a3c-abc4-b8cad5e176ab`
- **Changes**:
  - Implemented `detectWorkspaceScope()` in `supabase/functions/_shared/ai.ts`, `supabase/functions/manage-thoughts/index.ts`, `maximus-pwa/app.js`, `maximus-pwa/warchart.js`, and `tasks.py`.
  - Automatically populates `metadata.workspace_scope` (and `metadata.coding_task.workspace_scope` / `workspace`) as `'airmaria'` or `'openbrain'` based on title/summary and content keywords (`chat_ops`, `homily`, `liturgy`, `runcloud`, etc. vs `maximus`, `warchart`, `supabase`, `saint max`, etc.) and project keys.
  - Added a workspace scope badge (`⛪ AirMaria` / `🧠 OpenBrain`) to coding task cards in `maximus-pwa/app.js` and updated `list_ready_tasks.ps1` to display `workspace_scope`.

### Task: MS Tasks List to OpenBrain Maximus Audit & Transfer Utility
- **ID**: `2c8bb341-8841-462e-b565-beeddeff411a`
- **Changes**:
  - Audited all 2,222 OpenBrain thoughts against the local Outlook MAPI Tasks store (`fra_roderic@outlook.com`, `olFolderTasks = 13`): confirmed **709 total MS Tasks** (`601` completed, `108` incomplete), of which **97 incomplete tasks** have not yet been transferred (`0` thoughts with `source: 'ms-tasks-transfer'`).
  - Added `ms-tasks` subcommand to `transfer_tool.py` (`python transfer_tool.py ms-tasks [--import] [--include-completed] [--since YYYY-MM-DD] [--limit N]`) with dry-run audit reporting, title deduplication against OpenBrain, and automatic War Chart project realm classification.

---

## [v143] - 2026-11-26

### Feature: Phase 2 — Hourly Google Calendar Time-Blocking (Retiring Reclaim)
- **Changes**:
  - Added `list_calendar_events` (multi-calendar with calendar colors, expanded recurring events, and Free/Busy `transparency` flags), `push_time_block` (syncs `⏱ Title` and keeps completed blocks as `✓ Title`), and `delete_time_block` to `supabase/functions/sync-google/index.ts`, and wired automatic time-block sync/cleanup into `supabase/functions/manage-thoughts/index.ts`.
  - Upgraded the War Chart Calendar pane (`warchart.html`, `warchart.css`, `warchart.js`) with a **`Strip` | `📅 Hourly`** mode toggle (4:00 AM – 10:00 PM timeline), sticky All-Day/date-only tray, live red current-time indicator, draggable height resizer (`#wc-cal-resizer`), and **`Calendars ▾`** multi-calendar picker persisted in `warchart_config`.
  - Added Free-vs-Busy parallel rendering (events marked Free render dashed/muted and allow War Chart cards to drop right over them), 30-minute drag-to-time-block with drop preview ghost, drag-to-move blocks across hours/days, 15-minute bottom resize handle, and Quick Time Block duration pills (`30m`–`3h`) in Task Details.

---

## [v142] - 2026-11-26

### Fix: M2M Studio "Other" Column JSONB Null Leak & Coding Task Safeguard
- **Changes**:
  - Fixed `manage-thoughts` (`metadata->>m2m` instead of `metadata->m2m`) and `extractMetadata()` in `supabase/functions/_shared/ai.ts` so non-M2M thoughts with JSON `null` no longer leak into M2M Studio's `Other` column; cleaned `m2m: null` on updates and deployed `manage-thoughts`, `ingest-thought`, and `voice-gateway`.
  - Added defensive client-side `metadata.m2m` object filtering on `state.m2mEpisodes` in `warchart.js` and updated `sendM2mEpisodeToLifeInbox()` to preserve `coding_task` type and project if triggered on a coding task.
  - Restored 7 coding tasks previously downgraded by `Send to Life Inbox` back to their proper `Maximus Core`, `Chat Ops`, and `Infrastructure` columns.

---

## [v141] - 2026-11-26

### Task: War Chart 2-Row Column Headers & M2M "Send to Life Inbox" Transfer
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - **2-Row Column Headers** (`warchart.css`, `warchart.js`): Upgraded column headers across Life Board and M2M Studio so Row 1 gives full width to wrapped column titles + count badge (especially helpful in Compact mode) and Row 2 surfaces clear labeled actions (`+ Add`, `↕ Manual`/`📅 Date`, `✎ Edit`, `Hide` on Life Board; `+ Episode`, `✎ Edit` on M2M SubSeries; `+ Task` on `⚙️ M2M Workflow`).
  - **Send to Life Inbox from M2M Studio** (`warchart.html`, `warchart.js`): Added `📥 Send to Life Inbox` button in the M2M Episode Workspace modal footer and a 1-click `📥` hover button on `Other` column cards so misplaced M2M items can be cleared out of M2M Studio straight into the Life Board Inbox for Triage Mode sorting.

## [v140] - 2026-11-25

### Task: Permanent M2M Workflow Column in M2M Studio Series War Chart
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - Added a pinned leftmost **`⚙️ M2M Workflow`** column to the **M2M Studio → Series War Chart** (`warchart.js`) displaying active `m2m_workflow` tasks with `+` quick-add capture.
  - Enabled bidirectional drag-and-drop: dragging a card from `⚙️ M2M Workflow` into any SubSeries column converts it into an M2M Studio episode (`stage: 'idea'`, exact drop order) and clears `metadata.project`; dragging an episode left into `⚙️ M2M Workflow` converts it back into a workflow task.

## [v139] - 2026-11-25

### Task: War Chart Editable M2M SubSeries & Life Board Inbox Triage Mode
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - **Editable M2M SubSeries**: Persisted SubSeries list (`m2mSeries`) in `warchart_config`, added `✎` Rename/Recolor/Remove controls on every M2M Series War Chart column header plus `+ SubSeries` in the M2M top bar (`#wc-m2m-series-dialog`). Renaming a SubSeries automatically batch-updates `metadata.m2m.subseries` on all episodes in that column.
  - **Life Board `📥 Triage` Bulk-Sort Mode**: Added a one-click `📥 Triage` toggle showing a full-height scrollable Inbox on the left and a responsive CSS Grid of Project Drop Tiles on the right (plus special drop tiles for `🎥 Move to M2M Studio`, `📖 Procedure / Reference`, and `🗑 Delete Permanently`). Each tile keeps the last dropped card visible with an `↩ Undo` button until replaced by the next drop, while preserving Inbox vertical scroll position.

## [v138] - 2026-11-24

### Task: War Chart Coding Status Filter, Version Badge & Overnight Queue Sort
- **IDs**: `6a687d70-a623-4871-ba11-0affed66e917`, `dd3cd32a-22fd-42c0-8591-3e3e7b653874`
- **Changes**:
  - Added a **Coding Status filter bar** (`All` / `🚀 Ready` / `Verify` / `Active` / `Draft`) to the War Chart top bar (`warchart.html`, `warchart.js`) so the overnight `ready_for_antigravity` / `rework_in_antigravity` queue can be isolated in one click.
  - Added distinct green **`🚀 Ready`** and amber **`⚡ Verify`** pill highlights (`warchart.css`) on coding task cards.
  - Added a **`v138` version badge** (`#wc-version-badge`) next to the War Chart title and wired `deploy.ps1 -Bump` to auto-increment it on every release.
  - Updated `list_ready_tasks.ps1` to sort ready tasks by `metadata.warchart_order` ascending (falling back to `priority` → `created_at`) so overnight `/goal` runs execute in exact War Chart column order.

## [v137] - 2026-11-23

### Task: War Chart Polish — Column Vertical Scroll Preservation & Full Type Reclassification
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - Added `captureColumnScrollPositions()` and `restoreColumnScrollPositions()` across Life Board, M2M Series War Chart, and M2M Production Kanban so deleting, editing, checking off, or dragging items partway down a column keeps every column locked at its exact vertical scroll offset.
  - Expanded the **Type** selector in War Chart Task Details to include all 7 canonical OpenBrain types (`Task`, `⚡ Coding Task`, `📅 Event`, `📖 Reference / Procedure`, `💡 Idea`, `📝 Observation / Thought`, `👤 Person Note`).
  - Added a one-click **`📖 Procedure / Ref`** button in the Task Details footer; reclassifying a task to `reference`, `idea`, `observation`, or `person_note` cleanly removes it from the War Chart and Google Tasks while keeping it searchable in OpenBrain for Saint Max briefings.

---

## [v136] - 2026-11-23

### Task: War Chart Phase 1.6 — Task Status, Inbox Dedup & M2M Series War Chart ↔ Kanban Auto-Rotation
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - Added `Task Status` dropdown (`Not Started` / `In Progress` / `Done`) to standard tasks in the War Chart Task Details modal, plus a cyan `▶ In Progress` badge on active in-progress cards (fully compatible with Maximus Tasks Dashboard & Google Tasks sync).
  - Filtered `metadata.m2m` episodes out of the Life Board `Inbox / Unassigned` column (removing 44 duplicate M2M items) and added a one-click **"🎥 Move to M2M Studio →"** SubSeries selector + transfer button inside Task Details.
  - Added **M2M Studio Dual View** (`⚔️ Series War Chart` ↔ `📋 Production Kanban`) right in the top bar:
    - **Series War Chart**: 8 draggable SubSeries columns (`#1`–`#8` rotation order persisted in `warchart_config.m2mSeriesOrder`), vertical priority dragging (`Cycle 1 · Front Line`, `Cycle 2`, …), cross-SubSeries dragging, stage filter (`Unpublished` / `Queued` / `Ideas` / `All`), and inline `+` episode creation per SubSeries.
    - **Production Kanban Auto-Rotation (`🔄`)**: Row-by-row round-robin interleaving on `🎯 Queued Next` and `💡 Ideas` (persisted in `warchart_config.m2mAutoRotate`), automatically generating `C1 · #1`, `C1 · #2`, …, `C2 · #9` cadence order straight from the Series War Chart.

---

## [v135] - 2026-11-21

### Task: War Chart Phase 1.5 — Front Line Polish, M2M Studio Board Switcher & Quick Delete
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - Added **Board Switcher** (`⚔️ Life Board` ↔ `🎥 M2M Studio`) in `warchart.html` with live episode badge count.
  - Built **🎥 M2M Studio** 7-stage video production pipeline (`💡 Ideas` → `🎯 Queued Next` → `📚 Research` → `✍️ Script Draft` → `🎙️ Record` → `🎬 Edit & Graphics` → `🚀 Published`), color-coded SubSeries filter pills, drag-and-drop stage & priority ordering, and a wide native `<dialog>` **Episode Workspace** modal (Read/Edit full untruncated Markdown research, Script Draft with live word count + `~130 wpm` spoken duration, and 7-step Production Checklist + B-Roll/Graphics notes).
  - Added **Life Board Front Line polish**: gold `★ Front Line` highlight on the `#1` top card of every project column, one-click hover `⬆` Move-to-Top button on cards, and the `Fill-In Jobs` starter column.
  - Added **one-click `🗑` Quick Delete** button on every Life Board & M2M Studio card (permanent delete without marking done), paired with a 6.5-second non-blocking `Undo` toast and a persisted top-bar `🗑️ Quick Delete` safety toggle.
  - Backfilled 556 OpenBrain records (122 Notion tasks/events auto-categorized into War Chart columns with `Notion & AI` merged into `Computer & Admin`, 396 M2M episodes tagged with SubSeries & stage, and all 60 truncated long research documents restored in full up to 327 KB).
  - Deployed updated Supabase Edge Functions (`manage-thoughts` `m2m_only` filter, plus automatic M2M & War Chart realm routing in `_shared/ai.ts` for `ingest-thought` and `voice-gateway`).

---

## [v134] - 2026-11-20

### Task: Maximus War Chart (Phase 1) — Project Columns Board & Weekly Calendar Strip
- **ID**: `6a687d70-a623-4871-ba11-0affed66e917`
- **Changes**:
  - Built dedicated full-width desktop War Chart page (`warchart.html`, `warchart.css`, `warchart.js`) sharing Saint Max authentication and live Supabase `manage-thoughts` persistence.
  - Added draggable project/realm columns (left/right header reordering persisted in Supabase as `warchart_config`), seeded with Notion realms and synced with `projects_config` coding projects.
  - Added draggable task cards (up/down fractional ordering via `metadata.warchart_order`, cross-column reassignment, edge auto-scroll, and drag-to-schedule onto the collapsible top Weekly Calendar strip).
  - Placed inline completion checkboxes directly in front of each task title with red (unscheduled), amber (scheduled), and green (completed) left-border status indicators, plus per-column Manual/Date sort toggles and inline `+` quick-add.
  - Included collapsible leftmost `Inbox / Unassigned` column for triaging unassigned OpenBrain tasks, Scope (`All`/`General`/`Coding`) and Status (`All Active`/`Unscheduled`/`Scheduled`/`Done`) filters, always-visible high-contrast horizontal board scrollbar, and native `<dialog>` Task Detail and Column Manager modals.
  - Added a War Chart columns button to `index.html` header, registered War Chart assets in `sw.js`, and extended `deploy.ps1 -Bump` to version-sync `warchart.html`.

### Task: Verification Step Explanation & Testing Guide Modal
- **ID**: `cac3951e-4cb2-4e0b-a79f-764c3e69331c`
- **Changes**:
  - Added on-demand AI testing guide generation for coding task verification steps in Maximus PWA.
  - Added subtle `ℹ️` info button next to each checklist item in `.ct-verification-item-row`.
  - Added `#verification-explain-modal` displaying the step being tested, a loading spinner, rendered Markdown explanation, and an interactive follow-up Q&A input.
  - Implemented `explain_verification_step` in Supabase Edge function `manage-thoughts`, prompting Gemini to generate structured output: 🎯 Context & Intent, 🛠️ How to Test, and ✅ Expected Result.
  - Implemented persistent database caching (`item.explanation`): once generated, opening the testing guide is instant (0ms latency, zero API calls), with an active gold visual cue (`has-guide`) on the icon button.
  - Included a follow-up query input inside the modal to ask Gemini specific technical questions without stalling verification or triggering rework status.

---

## [v133] - 2026-11-02

### Task: Expanded Verification Checkbox Clickable Target Area
- **Changes**:
  - Enlarged the verification checkbox element `.ct-verification-cb` from 15px to 20px (and 22px on touch/coarse devices) for direct optical clarity and effortless clicking.
  - Introduced `.ct-verification-cb-wrap`, wrapping each checkbox in a generous 36px x 36px click target on desktop, expanded to 44px x 44px on coarse pointers (`@media (pointer: coarse)`), satisfying WCAG 2.5.8 Target Size (Minimum) Level AA.
  - Added interactive hover (`rgba(255, 255, 255, 0.08)`) and active press feedback (`rgba(255, 255, 255, 0.16)`) around the checkbox target area.
  - Enabled label-click toggling so tapping or clicking anywhere on the verification description text automatically toggles the checkbox, while isolating embedded feature UI links (`e.target.closest('a')`).
  - Switched row alignment to `align-items: flex-start` with negative margin offsets on the hit-box wrapper so multi-line text remains cleanly aligned with the checkbox.

---

## [v132] - 2026-11-02

### Task: Direct Feature UI Links in Verification Checklist
- **ID**: `f7a4e589-0039-4d9e-a13e-ea0a14d062c2`
- **Changes**:
  - Implemented 3-tier feature URL resolution algorithm (`resolveFeatureVerificationUrl`) detecting explicit `verification_url`, links embedded in steps/content, or heuristic mapping across AirMaria (Credentials Console, Backups Dashboard, ChatOps, Stream Scheduling, Liturgy Explorer, Homilies Admin) and Maximus PWA.
  - Added dedicated Feature UI banner in `.ct-verification-section` with one-click external link (`🚀 Open Feature UI ↗`), auto-detection indicators (`🤖 Auto`), internal Maximus panel jump button, and inline URL override (`✏️`).
  - Added full support for active clickable markdown links `[label](url)` and bare URLs in verification checklist items with `event.stopPropagation()` to prevent accidental checkbox toggling.
  - Added `Verification / Feature UI URL` input field in Task Details modal, preventing metadata clobbering during modal updates.
  - Extended CLI tool `tasks.py` to support `--url` / `--verification-url` in `status` and `add` subcommands.
  - Bumped Service Worker cache name to `maximus-v132` in `sw.js` and asset query version to `v132` in `index.html`.

---

## [v131] - 2026-10-30

### Task: Supabase OpenBrain Key Rotation
- **Changes**:
  - Rotated active Supabase access key to `370a701b6b2d262447bde2d0a4c483903ba3a51a0297efc815b816f0b34bc259` in `app.js` and `migration.js`.
  - Bumped Service Worker cache name to `maximus-v131` in `sw.js` to ensure immediate asset cache invalidation and client-side reload.
  - Aligned client endpoints with dual-key grace mode on Supabase Edge Functions (`open-brain-mcp`, `manage-thoughts`, `ingest-thought`, `voice-gateway`, `sync-google`).

---

## [v130] - 2026-08-06

### Task: Add Hover Descriptions to Project Selector Items
- **ID**: `bc2db364-f2fd-46fb-a2ec-36c405baf879`
- **Changes**:
  - Generated concise (~100 character) hover descriptions for all 19 project selector items across Maximus PWA.
  - Updated `DEFAULT_PROJECT_TREE` in `app.js` with the concise project descriptions.
  - Updated `populateProjectDropdowns` in `app.js` to render escaped `title="${projDesc}"` attributes on `<option>` tags.
  - Updated Supabase `projects_config` thought `de690f2b-8957-488f-952d-59c6fa31bb87` metadata to persist hover descriptions for all client sessions.
  - Verified mobile support via the dedicated "Info" button and Project Info modal layout.
  - Bumped Service Worker cache version to `v129`.

---

## [v128.1] - 2026-07-31

### Task: Ingesting Nate Jones Substack Archive (Phase 2 Incremental Sync)
- **ID**: `0a20d715-560a-43f7-b53b-1073fb04769e`
- **Changes**:
  - Swept, cleaned, and ingested remaining Substack newsletters from the Outlook mailbox.
  - Handled transactional filtering to auto-archive login/verification emails while skipping database ingestion.
  - Verified archive integrity in Outlook with 119 newsletters read and moved to the 'Nate Jones' archive folder (0 remaining in Inbox).
  - Compiled and updated the workspace strategic roadmap at `nate_jones_synthesis.md` to catalog model bakeoff configurations, safety brake layers, and token-saving skills.

---

## [v128] - 2026-07-20

### Task: Pruning S3 Backup Retention
- **ID**: `5fbf13fb-ba57-4024-b889-a2f0de3b4fd3`
- **Changes**:
  - Replaced legacy S3 backup pruning logic in `cron_backup_s3.php` and `cron_backup_supabase.php` with a standard Grandfather-Father-Son (GFS) retention policy (last 5 days rolling, 1st of month for 1 year, Jan 1st indefinitely).
  - Configured hard-deletion of S3 backup files outside of the retention scope.
  - Parsed and isolated port numbers from hostnames in `samp_db.php` to resolve Windows CLI DNS hangs during mysqli connections.
  - Configured `cron_backup_supabase.php` to bypass SSL peer verification when executing under the local development stack.
  - Executed backup-pruning runs locally, removing 25 legacy MySQL backups and 15 legacy Supabase backups from S3.
  - Added port-splitting guidelines to the local PHP CLI debugging knowledge guide.

---

## [v127] - 2026-07-09

### Task: Unifying Maximus Project Architecture
- **ID**: `a36f1690-63cb-486f-860e-eb18f826a946`
- **Changes**:
  - Transitioned project configuration to a dynamic database-backed storage layer using Supabase (`projects_config` thought type).
  - Populated dropdowns dynamically using `<optgroup>` groupings from the loaded database configuration.
  - Replaced the workstream selector on all pages with the unified project dropdown selector.
  - Implemented the `Add Project` modal with validations (lowercase, numbers, underscores), duplicate key checks, and parent project selection.
  - Added backward-compatible fallback parsing client-side for legacy `workstream` metadata.
  - Configured details modal saves and inline dropdown changes to update the project and automatically clear out the legacy workstream metadata in Supabase.
  - Resolved a duplicate global declaration syntax error for `PROJECT_DESCRIPTIONS` in `app.js` which was preventing PWA script loading.
  - Fixed standard browser styling bug on dark-themed select elements by styling `<optgroup>` headers to match dark option backgrounds, resolving the light banded background layout.
  - Bumped Service Worker cache version and asset query version strings to `v127`.

---

## [v119] - 2026-06-19

### Task: Add yearly recurrence to recurring events and tasks (Rework - Hotfix)
- **ID**: `1d1833f6-91f7-4425-8621-1bcf67c5153f`
- **Changes**:
  - Fixed syntax error in `app.js` caused by duplicate declaration of `todayStr_pre` in `loadTasksDashboard` which had caused the script parsing to fail and make the PWA unresponsive.
  - Ported `getEasterDate`, `getNthWeekdayOfMonth`, and `getNextEnglishRecurrenceDate` helper functions locally to `app.js` to prevent ReferenceError crashes when parsing English recurrence patterns offline or on initial loading fallback paths.
  - Bumped PWA service worker cache name and asset version query strings to `v119`.

---

## [v118] - 2026-06-19

### Task: Add yearly recurrence to recurring events and tasks (Rework - Event Recurrence Projection & Auto-Roll)
- **ID**: `1d1833f6-91f7-4425-8621-1bcf67c5153f`
- **Changes**:
  - Implemented automatic background roll-forward for past recurring events in the PWA `loadTasksDashboard` to dynamically calculate, update locally, and persist next recurrence dates.
  - Implemented automatic background roll-forward for past recurring events in the `voice-gateway` agenda handler.
  - Allowed recurring events to fall through to recurrence checking logic in the voice gateway's `isScheduledForDate` function.
  - Enhanced the general search memory context generator in `voice-gateway` to expose Type, Status, Due Date, and Recurrence to Gemini for accurate natural-language recurrence replies.
  - Bumped PWA service worker cache name and asset version query strings to `v118`.

---

## [v117] - 2026-06-17

### Task: Add yearly recurrence to recurring events and tasks (Rework)
- **ID**: `1d1833f6-91f7-4425-8621-1bcf67c5153f`
- **Changes**:
  - Implemented backend action `get_next_recurrence_date` using Deno and Gemini to calculate complex/relative recurrences (e.g. `english:the first Friday of the month`, `english:every Easter`).
  - Integrated async recurrence rolling in the PWA client-side completion handler (`app.js`).
  - Implemented completed recurring task rollover support in Google Tasks pull sync (`sync-google` Edge Function).
  - Standardized prompt formats in the metadata extraction prompt in `_shared/ai.ts`.
  - Bumped PWA service worker cache name and asset version query strings to `v117`.

---

## [v116] - 2026-06-17

### Task: Thought summarizing is not functioning
- **ID**: `57f14716-4729-4d46-b30b-27661ab21e63`
- **Changes**:
  - Restandardized all summary prompt limits for coding tasks, tasks, events, and references to 8 words or fewer.
  - Implemented auto-summarization logic inside the `capture_thought` and `update_thought` MCP edge tools in `open-brain-mcp/index.ts`.
  - Executed a backfill to generate new 8-word summaries for all thoughts that were missing summaries or had overlong duplicate content in the database.
  - Bumped PWA version to `v116`.

---

## [v115] - 2026-06-17

### Task: Expand tasks in message history page when I click on the task (Rework)
- **ID**: `7da0d3ed-0927-4b95-aecd-f94832d01780`
- **Changes**:
  - Expanded the inline click-to-toggle details feature in the Message History panel to support all thought types (thoughts, observations, ideas, references, events, tasks, coding tasks).
  - Renamed `.task-item-clickable` to `.history-item-clickable` in both JavaScript and CSS.
  - Implemented dynamic metadata parsing and rendering, displaying event details (location, timing) and standard metadata fields (status, priority, due date, recurrence) when present.
  - Bumped cache and asset version query strings to `v115` to trigger client-side update.

---

## [v112] - 2026-06-17

### Task: Expand tasks in message history page when I click on the task
- **ID**: `7da0d3ed-0927-4b95-aecd-f94832d01780`
- **Changes**:
  - Implemented client-side details expansion for tasks and coding tasks in the Message History panel.
  - Rendered inline detailed metadata including full markdown description, status, priority, due date, recurrence, and coding task specifics (project, complexity, CT status, workstream).
  - Configured click handlers to toggle expansion, and stopped click propagation on action buttons (edit, details, delete) to prevent interference.
  - Styled hover states, expanded boundaries, and inline badges with harmonious colors conforming to the premium PWA visual language.
  - Bumped the Service Worker cache version and asset query references to `v112` to force client-side reload.

---

## [v111] - 2026-06-16

### Task: Add Ref button to copy task reference, summary, and ID
- **ID**: `2c1aad32-2288-4a27-8fbf-f8aa3304662c`
- **Changes**:
  - Rendered a "Ref" button for each Coding Task entry on the Coding Tasks page, styled with a teal gradient background.
  - Placed a matching "Ref" button inside the details modal footer (`#modal-ref-btn`), styled with a teal border.
  - Implemented event handlers to copy the format `"{Summary} (ID: {ID})"` to the clipboard, with visual "✅ Copied!" feedback on click.
  - Added new directives in `behavior_directive.md` to establish version bumping and deployment procedures for future PWA updates.
  - Bumped the Service Worker cache version and asset query references to `v111` to force client-side reload.

---

## [v110] - 2026-06-16

### Task: Make the verification Comment box larger & persistent
- **ID**: `550c571d-c51b-4e4a-8340-fe17b5319833`
- **Changes**:
  - Resized the verification/sendback comment text area to rows="5" (naturally holds 5-6 lines).
  - Configured `.ct-sendback-input` in `style.css` to limit height bounds (min-height: 120px, max-height: 250px, overflow-y: auto) to prevent layout obstruction.
  - Implemented vanilla JS auto-expanding height logic matching user typing.
  - Added in-memory caching (`ctInProgressComments`) and debounced database updates (500ms) to ensure in-progress comments are never lost when changing filters, opening the "+" Add Modal, or closing the PWA.
  - Automatically flushed saves on blur and cleaned up stored comments when tasks are successfully verified, sent back, or changed status.
  - Bumped Service Worker cache version and asset query version parameters to `v110`.

---

## [v109] - 2026-06-16

### Task: Enhance Improve: self-clarify via OpenBrain and include details
- **ID**: `83d4e870-2aaf-4a3a-8211-8038d61d77a5`
- **Changes**:
  - Enhanced the backend Deno Edge Function `manage-thoughts/index.ts` `improve_coding_task` handler to query OpenBrain to resolve clarification questions.
  - Successfully answered clarifications are appended under `## Resolved Clarifications (via OpenBrain)` in the task's improved text, and omitted from user suggestions.
  - Remaining unresolved multiple-choice suggestions include the option `"check existing code"`.
  - Updated the PWA frontend `renderInteractiveSuggestions` in `app.js` to render the `"check existing code"` option checkbox for multiple-choice suggestions.
  - Bumped the Service Worker cache version and index.html version references to `v109` to force client-side reload.

---

## [v108] - 2026-06-16

### Task: Adjust typing box expansion to avoid keyboard overlap
- **ID**: `d0623dae-c2e8-42f0-9ac4-4247dcbd179a`
- **Changes**:
  - Modified `<meta name="viewport">` in `index.html` to specify `interactive-widget=resizes-content` so Android Chrome resizes the layout viewport automatically when the keyboard is toggled.
  - Implemented `initViewportHandler()` in `app.js` to dynamically set `.app-container` height to `window.visualViewport.height` on resize or scroll, preventing keyboard overlap on all platforms.
  - Bumped Service Worker cache version and asset query version strings to `v108` to trigger visual update.

---

## [v106] - 2026-06-16

### Task: Set Default project to Maximus for create
- **ID**: `ec75c01a-fdf9-41f4-ba6b-0c81ba95b067`
- **Changes**:
  - Rearranged the dropdown options in the Add Coding Task modal (`#add-ct-project`) to place `Maximus Core` (`maximus_core`) as the first and selected option.
  - Updated the click listener for the "Add Coding Task" button in `app.js` to reset the project value back to `maximus_core` when opening the modal and no project filter is active.
  - Bumped Service Worker cache name to `maximus-v106` and updated asset version strings in `index.html` to trigger visual client reload.

---

## [v105] - 2026-06-16

### Task: Summarize long string thoughts and update Message History UI
- **ID**: `2e9bc48d-7090-4a25-8a0e-8e0b2f7c798f`
- **Changes**:
  - Modified the backend `manage-thoughts` Edge Function to automatically generate short summaries (<= 8 words) for incoming and edited thoughts when content is longer than 12 words, or use content verbatim if <= 12 words.
  - Wrote a batch migration script to retroactively summarize 211 existing thoughts in the database in batches of 30.
  - Updated the frontend `renderHistoryList` and `renderTaskSection` in `app.js` to render the short summaries and append a gold `+` sign suffix for entries that have longer content.
  - Bumped the Service Worker cache version and asset query strings to `v105` to trigger client-side update.

---

## [v104] - 2026-06-16

### Task: Remove complete buttons from events in Tasks and Events page
- **ID**: `c2a943d2-7098-4a8c-8fc0-000cb6087523`
- **Changes**:
  - Excluded completion radio checkboxes (`.task-checkbox`) from rendering for event items on the Tasks & Events list view.
  - Wrapped the checkbox click handler in a safety check to prevent JavaScript runtime errors when checkboxes are absent.
  - Hidden the "Complete" / "Reopen" button (`dom.modalComplete`) from the Task Detail Modal when the item is an event, including dynamic updates when switching types.
  - Updated the backend `manage-thoughts` Edge Function to delete the `status` field from metadata for `event` type thoughts on update.
  - Bumped the Service Worker cache version and asset query strings to `v104` to trigger client-side update.

---

## [v103] - 2026-06-16

### Task: Fix Maximus task Completion to prevent reverting to incomplete later
- **ID**: `4be4d1dd-fe91-45f9-aa1a-fe02765e8977`
- **Changes**:
  - Integrated the task completion `status` field into the `pushTask` Google Tasks API synchronization payload.
  - Corrected the two-way sync loop to prevent completed tasks from reverting to incomplete (pending) due to unmatched status alignment.
  - Reverted the experimental deletion tombstone tracking mechanism from Supabase Edge Functions (`sync-google`, `manage-thoughts`, and `voice-gateway`) to keep the architecture clean and maintainable.
  - Bumped the Service Worker cache version and asset query queries to `v103` to trigger visual client reload.

---

## [v102] - 2026-06-16

### Task: Improve Modal, Ensure general comments input is always enabled, never grayed out
- **ID**: `f49f4a1f-af95-4108-95de-4a422e626fd8`
- **Changes**:
  - Added a persistent `General Comments` textarea in `index.html` within the Improve Task modal (`improve-ct-dialog`).
  - Updated `app.js` to select the textarea and clear its value on opening the dialog.
  - Hooked up `improveAgainBtn` and `improveSubmitBtn` click listeners to collect the general comments, append them under a `## General Comments` header in the task content, and reset the field.
  - Bumped the Service Worker cache version and asset query references to `v102` to trigger an update toast on user devices.

---

## [v100] - 2026-06-15

### Task: Completed Button, Default hide completed Tasks (3-State Completed Filter Toggle)
- **ID**: `45eb3a7d-ac77-448e-95b1-e7c7f4e9ceab`
- **Changes**:
  - Replaced the binary "Show Completed" toggle with a 3-state cycle filter (State 1: Hide Completed [Default], State 2: Show Both, State 3: Show Only Completed).
  - Implemented `localStorage` persistence under the key `maximus_completed_filter` so that the user's selection remains consistent across sessions.
  - Added custom blue accent styles for the filter button's `only-completed` state in `style.css`, matching the premium visual design language.
  - Standardized completed task card styles (dimmed opacity, checkmark, and line-through content text decoration) across initial rendering and live interaction transitions.
  - Bumped the Service Worker cache name and asset query versions to `v100`.

---

## [v99] - 2026-06-15

### Task: Ensure Antigrav Go tasks on Coding Tasks page are not grayed out
- **ID**: `3647c017-5daa-44bf-9b4f-ba87afca98e7`
- **Changes**:
  - Toggled `ct-view-antigrav-go` class on the coding tasks list container (`ctDom.list`) in `renderCodingTasksList` based on the active quick filter state.
  - Added CSS overrides in `style.css` for `.ct-view-antigrav-go .ct-card.ct-done` to keep tasks fully bright (opacity: 1) in the Antigrav Go view.
  - Bumped the Service Worker cache name and asset query versions to `v99`.

---

## [v98] - 2026-06-15

### Task: Set Previous button to return to main screen (Back Interception Rework)
- **ID**: `61f8ad0d-6982-4a44-bbd4-8aad9e92f2e0`
- **Changes**:
  - Implemented a robust level-based visual routing architecture (Level 0: Main Screen, Level 1: Main Panels, Level 2: Modals & Editing states).
  - Hooked classList operations (`classList.add('hidden')` / `classList.remove('hidden')`) on all main panels and modals to automatically sync the browser history stack.
  - Implemented an `isNavigationTransitioning` guard flag to prevent `history.back()` from firing when panels are temporarily hidden visually during higher-level transitions (e.g. going from the Message History panel directly to edit/details mode).
  - Configured Service Worker cache and page query assets to bump to `v98` to force clients to update.

---

## [v97] - 2026-06-15

### Task: Set Previous button to return to main screen (Browser Back Interception)
- **ID**: `61f8ad0d-6982-4a44-bbd4-8aad9e92f2e0`
- **Changes**:
  - Created level-based popstate and history manager to intercept system Back button presses, returning from level 2 modals to level 1 panels, and level 1 panels to the main screen, preventing premature PWA closure.

---

## [v95] - 2026-06-14

### Task: Upgrade Maximus task dashboard with AJAX button
- **ID**: `2f3f8038-0c1a-470b-9c24-5cdef27e79fa`
- **Changes**:
  - Replaced the full-page reload on task completion with asynchronous background updates (AJAX) to the Supabase Edge Function (`manage-thoughts`).
  - Added local optimistic DOM updates to instantly show checked state, strike-through text, and dim opacity on the completed task.
  - Implemented a 3-second grace period with a dynamic countdown "Undo" button (e.g. "Undo 3s") next to the checkbox, allowing users to abort completion.
  - Handled automatic date calculation for recurring tasks, rolling their due date forward in the background.
  - Implemented asynchronous reopening (uncompleting) of tasks with immediate UI updates and error notification.
  - Smoothed user experience by fading out completed cards and dynamically removing empty sections without losing scroll position.

---

## [v94] - 2026-06-13

### Task: Smooth PWA Updates (Update Banner Notification)
- **ID**: `f0e84ae9-7a09-456e-ad00-eafa7793ebd2`
- **Changes**:
  - Implemented background Service Worker controllerchange event listener in `index.html` to automatically detect new Service Worker activation.
  - Added a stylish fixed overlay update notification banner (`#update-toast`) in `index.html` with a reload action button.
  - Added modern glassmorphic styles and slide-up micro-animations for the toast notification in `style.css`.
  - Configured reload button to trigger a page refresh to update all client-side assets in memory.
  - Bumped Service Worker cache version and script/style reference query version queries to `v94` in `sw.js` and `index.html`.

### Task: Manual Input Listener Deactivation (Focus Event Handler)
- **ID**: `ebdd3cd6-0c1f-4f71-b5d2-5083fd61c642` / `2ed40ae0-c5d7-496d-9855-2b9bc3e21e73`
- **Changes**:
  - Verified and closed the microphone auto-turn-off feature when the manual typing box gains focus.
  - Keeps voice orb status properly reset and clears any pending submission timeouts during manual entries.

### Task: Robust To-Do System Architecture & Workspace Sync
- **ID**: `a0da68d3-9dea-467b-9dca-bae7956edfa1`
- **Changes**:
  - Verified and closed the core architecture for Maximus and Antigravity task automations.
  - Formally resolved the synchronization logic and task management panel features built during earlier development phases.
- **Cache**: Bumped service worker cache name and asset queries to `v94`.

---

## [v93] - 2026-06-13

### Task: Planning Decision Delegation & Verification Efficiency
- **Changes**:
  - Shifted task complexity planning decision to Antigravity (eliminating the `needs_plan` status from the evaluator's output options).
  - Renamed the status key `needs_plan` to `needs_plan_approval` globally across Edge Functions, PWA components (`app.js`, `index.html`, `style.css`), PowerShell scripts (`list_ready_tasks.ps1`), and CLI utilities (`tasks.py`).
  - Added support for chat-based approval (such as "Go for it"), allowing Antigravity to autonomously transition tasks to `in_progress` in the database.
  - Implemented the **Verification Efficiency Rule**: Explicit division of the Verification Plan into "Agent Verification (Automated & Fast)" and "User Verification (Manual & Visual)" to completely avoid slow/expensive interactive browser subagent loops. Interactive visual checks are delegated to the user via checkable lists in the database.
  - Corrected the version bump in `index.html` loading tag for `app.js` to reference `v93`.
- **Cache**: Bumped service worker cache name and asset queries to `v93`.

---

## [v92] - 2026-06-13

### Task: Status Name Renaming
- **Changes**:
  - Renamed `done_in_maximus` status to `ready_for_antigravity` across PWA HTML select options, JavaScript app configurations, CSS status badge colors, Supabase Edge Function evaluator prompts, helper scripts (`list_ready_tasks.ps1`), CLI arguments (`tasks.py`), and documentation.
  - Renamed `ready_in_antigravity` status to `rework_in_antigravity` across PWA HTML options, JavaScript event/visibility triggers, CSS status badge colors, Supabase Edge Function sync maps, helper scripts, CLI arguments, and documentation.
- **Cache**: Bumped service worker cache name and asset link queries to `v92`.

---

## [v91] - 2026-06-12

### Task: Remove "Ready for Maximus" Status
- **Changes**:
  - Removed `ready_for_maximus` status from all UI dropdown options (filtering, creation, editing) in `index.html`.
  - Removed `ready_for_maximus` from labels and group configurations in `app.js` and badge styling in `style.css`.
  - Updated the Supabase Edge Function `evaluate_coding_task` system prompt in `index.ts` to assign structured but unfinished tasks to `needs_clarification` instead of `ready_for_maximus`.
  - Excluded `ready_for_maximus` from valid CLI argument choices in `tasks.py`.
- **Cache**: Bumped service worker cache name and asset link queries to `v91`.

---

## [v90] - 2026-06-12

### Task: Action Button Visibility Restriction
- **Changes**:
  - Restricted the visibility of the "Action" button on coding task cards to only show for statuses belonging to the `antigravGo` group (where the agent needs to do work, e.g. `needs_plan`, `done_in_maximus`, `ready_in_antigravity`, `needs_logging`).
  - Hides the "Action" button for tasks that are under the user's court (e.g. `needs_verification`, `needs_clarification`, `in_progress`, etc.) to prevent confusing and unnecessary prompt copies.
- **Cache**: Bumped service worker cache name and asset link queries to `v90`.

---

## [v88] - 2026-06-12

### Task: Update Action Button Text per Task Status
- **ID**: `90e0cdcc-b96c-471f-862d-e5e2dac964f0`
- **Changes**:
  - Updated the action prompt template in `getPromptTextForStatus` for the `ready_in_antigravity` status.
  - The copied prompt now directs the developer to review the verification feedback and address rework items, reflecting the status's role in the feedback loop.
  - Added an agent directive header block to prevent memory blowup and manage file archiving once size limits are reached.
- **Cache**: Bumped service worker cache name and asset link queries to `v88`.

---

## [v89] - 2026-06-11

### Task: Filtering Coding Tasks in PWA UI
- **ID**: `05276aff-0fff-4023-926d-7eb1efcaa38e`
- **Changes**:
  - Added quick filter buttons for "Needs Input" and "AntiGrav Go" in the Coding Tasks panel.
  - Filter membership is determined strictly by task status values.
- **Cache**: Bumped service worker cache name and asset link queries to `v89`.

---

### Task: Delete Button Styling Improvements
- **Changes**:
  - Restyled `.ct-btn-delete` to have a light red/pink solid background (`#fee2e2`), a solid vibrant red border (`#ef4444`), and a high-contrast dark red trash can icon color (`#991b1b`).
  - Added hover transitions with a slightly darker pink background (`#fecaca`) and border/text shifts.
- **Cache**: Bumped service worker cache name and asset link queries to `v86`.

---

## [v85] - 2026-06-11

### Task: Cache Bump for Update Verification
- **Changes**:
  - Bumped service worker cache name to `maximus-v85` and assets query parameters to `v=85` to force browser clients to detect and load the updated coding task deletion fixes and styling.

---

## [v84] - 2026-06-11

### Task: Coding Tasks Deletion & Modal Flow Optimization
- **ID**: `8364ed67-2241-412d-adeb-e6c6f1f5526d`
- **Changes**:
  - Tracked `editSource = 'coding_tasks'` when editing tasks from the coding tasks panel.
  - Configured modal save & delete handlers to correctly refresh the coding tasks panel and remove the correct card element.
  - Enhanced visual styling of `.ct-btn-delete` to make it larger and brighter red for better visibility on a dark background.
- **Cache**: Bumped service worker cache name and asset link queries to `v84`.

---

## [v83] - 2026-06-11

### Task: Add Task Summary to Action Button & Workflow Mods
- **ID**: `c3ee9fcf-99d0-41d3-b084-7ce9cf10e09f`
- **Changes**:
  - Prepended task summary and a newline to prompt text generated for the `done_in_maximus` status in `getPromptTextForStatus()`.
  - This allows the Antigravity conversation title to inherit the clean summary directly.
- **Workflow / DevOps Changes**:
  - Updated Agent Behavior Rules (`behavior_directive.md`) to establish a strict database state-sync workflow.
  - Mandated automatic task transitions to `in_progress` (at execution start) and `needs_verification` (on completion, with checklist details).
- **Cache**: Bumped service worker cache name and asset link queries to `v83`.

---

## [v82] - 2026-06-10

### Task: Responsive Install Banner & Authentication Finalization
- **Changes**:
  - Implemented responsive styling for the custom install banner.
  - Finalized Maximus PWA authentication session and login card.
- **Cache**: Bumped service worker cache name and asset link queries to `v82`.

---

## [v81] - 2026-06-08

### Task 4: Create Distinct Google Tasks Reorder Icon
- **ID**: `ed9169a8-c9b4-4f92-a172-7f6e25eeaed5`
- **Changes**:
  - Replaced the circular refresh arrow path on the `#sync-tasks` button in `index.html` with Feather's loop-arrows (`repeat`) icon.
  - This differentiates the Google Tasks sync button from the Coding Tasks page's Refresh button.
- **Cache**: Bumped service worker cache name and asset link queries to `v81`.

---

## [v80] - 2026-06-08

### Task 3: Visible App Version Badge & Dynamic Versioning
- **Changes**:
  - Added a version badge container (`.app-version` span) to the PWA header.
  - Implemented dynamic logic in `app.js` to parse the script tag's query string version (e.g., `?v=80`) on startup and write it to the header badge.
  - Avoids manual text changes in the HTML header whenever versions are bumped.
- **Cache**: Bumped service worker cache name and asset link queries to `v80`.

---

## [v78] - 2026-06-08

### Task 1: Match Improve Button Styling
- **ID**: `0dec0d2e-377c-4b87-84e9-99656dc50903`
- **Changes**:
  - Updated `#modal-ct-improve-btn` classes from `modal-btn modal-btn-primary` to `modal-btn ct-btn-improve` to inherit the purple theme from the Coding Tasks page.
  - Added active state scaling and color transitions in `style.css`.

### Task 2: Update Copied Button Text to Specify Relevant MD File
- **ID**: `2585c81c-36b5-4809-9d39-a770075ab1e1`
- **Changes**:
  - Created a centralized status-to-markdown file dictionary mapping (`STATUS_MD_FILES`) in `app.js`.
  - Refactored `getPromptTextForStatus` to append the correct markdown filename to the end of copy prompts (e.g., `as per implementation_plan.md`, `as per task.md`, or `as per walkthrough.md` including any follow-ups).
- **Cache**: Bumped service worker cache name and asset link queries to `v78` (and subsequently `v79`).

---

## Workspace Utilities

### Task CLI Manager (`tasks.py`)
- **Location**: Root of the `_OpenBrain` workspace.
- **Features**:
  - Zero-config: dynamically parses `maximus-pwa/app.js` to extract endpoint URLs and credentials.
  - Windows UTF-8 console output support for clean emoji status rendering.
  - Subcommands: `list`, `get <id>`, `status <id> <status>`, `add "<desc>"`.
