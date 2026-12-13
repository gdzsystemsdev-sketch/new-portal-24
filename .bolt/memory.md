# Project memory

## Product intent & audience

- "Mini Cookies" Agency Admin Portal + Creator (Model) Portal — internal admin tool plus a creator-facing portal for a talent/creator agency; not public-facing.
- All 9 Admin sections complete: Dashboard, Statistics, Payouts, Schedule, Staff, Onboarding, Competitions, Library, Tasks.
- Model Portal complete: all 9 routes built — onboarding, streaming, off-platform, subscriptions, settings, competitions, credentials, library (`ModelLibrary.tsx`), meetings (`/model/meetings`).
- `/model-overview` is the per-creator summary page: shows every item, setting, note, payout detail, and uploaded file a model enters anywhere in the Model Portal, for the selected model, with live sync on storage/state updates.
- `/model/credentials` ("Credentials Vault"): 5 Quick Links tiles — Streaming Logins, Off-Platform & Social Logins, Subscription Page Logins, Verification & 2FA Status, Security & Access Notes. Masked entries (Show/Hide/Copy), status badges, verification pills, 3-tab notes. Never store actual secrets in memory or snapshots beyond what the model enters in-app.
- `/model/competitions`: reads shared competitions data; persists joined state, reward claims, strategy notes; no fabricated runs/rankings/winners.
- `/model/library`: header + instant search + 6 Quick Links tiles; 15 pre-loaded agency starter guides; resource cards with format badge, read time, summary; full-screen mobile reader; local `.txt` download; Save/Bookmark persisted.
- `/model/meetings`: dedicated page (`max-w-xl`); schedule sheet with Meeting Type/Platform pills, date/time pickers; Upcoming / Past tabs; Reschedule / Mark Completed / Cancel actions. Drawer `Meetings` entry routes there in Model mode.
- Model drawer has a "Viewing as" creator selector pill (Dashboard roster, defaults to Guest empty state). Drawer label for `/model/settings` is `Settings & Preferences`.
- Strictly no fabricated data — user-created records start zero/empty; derived figures from real data only.

## Brand personality & voice

- Minimalist, modern dark-mode SaaS aesthetic; crisp and understated rather than decorative.
- Wordmark "Mini Cookies." with the trailing period accented in pink.

## Visual design & UX direction

- Palette: pure black (#000000) canvas; elevated cards #0A0A0A / #111111 with thin subtle borders; deep pink (#FF1493) accent for active states, primary actions, highlights, pills, progress bars; white primary text; muted gray (#888888) secondary labels. Design system must not be altered.
- **Model Portal UX standard:** mobile-first, single-column centered layout, generous padding; body 16–18px, headings 22–26px bold; buttons/inputs/cards ≥48–56px tall; no dense tables or tiny text.
- **Quick Links action-tile pattern (off-platform, subscriptions, settings, competitions, credentials, library):** header + 2-col (mobile) / 3-col (desktop) grid of dark tiles with rounded colored icon badges, bold title, 1-line subtitle; tiles open dedicated sub-views with `← Back` header. Strictly group items by platform/category/status in sub-views.
- Top header: Menu toggle + wordmark left; `Admin`/`Model` role switcher pill + Logout right. Shared left drawer with pink active highlight; hosts "Snapshot data" controls (Export/Import Snapshot JSON, Reset to Repo Snapshot).
- Admin page pattern: pink primary + secondary config action → filter bar → KPI row → breakdown/ledger cards → detail drawer/modal.
- Platform rosters: Streaming = Stripchat, Chaturbate, MyFreeCams + 2 optional; Off-Platform = WhatsApp, Telegram, Snapchat + 2 optional; Subscription = OnlyFans, Fansly + 2 optional; optional names sync via shared `minicookies_platform_config` key.
- `/model/subscriptions`: 6 tiles — Subscription Vault, Scripts & PPV Flows, Custom Fan Orders, Feed & Promo Ideas, Page Notes & Rules, My Ideas.
- `/model/settings`: 5 tiles — My Profile & Bio, Payout Method & Details, Equipment/Toys & Space, Privacy & Content Boundaries, Notifications & App Preferences; big pink save buttons with saved-confirmation feedback.
- **`/model-overview` Content Vault card:** grouped Category (Streaming/Off-Platform/Subscriptions) → Platform → Folder, item counts per folder, category filter pills, per-folder search, type filters (photo/video/audio/text), breadcrumbs. Previews: image render, inline video/audio players, icon-card fallback for text/metadata. Details modal shows large preview + title, folder path, fan tag, description, date, size; per-item Download + per-folder Download Folder buttons.

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind, lucide-react icons, `@/` alias (per `.bolt/prompt`). React Router; `/` → `/dashboard`; role gating via route-based navigation.
- **Repo-backed JSON snapshot system (current persistence layer):**
  - `src/data/projectSnapshot.json` is the primary baseline for ALL non-media project data. Zero Supabase calls, zero network requests, no `.env` references.
  - Session live updates mirrored to `localStorage` under `minicookies_*` keys (scoped per creator/preview profile); "Reset to Repo Snapshot" clears session changes back to baseline.
  - Export/Import Snapshot JSON via drawer; media previews via `URL.createObjectURL` (session-only, not snapshot-persisted).
  - Null-safe helpers (`safeTrim`, `[]`/`{}` fallbacks) for all field access — snapshot load and model switching never throw.
  - Snapshot store is a shared module: admin table engine, all model-portal libraries, payout-stage/admin-notes helpers, onboarding tables read/write through it.
- **Unified vault collector:** a data-layer builder aggregates every uploaded item from all three portal vaults into one list consumed by `/model-overview`'s Content Vault card.
- **Download helper:** downloads the real file for valid data URLs/live URLs; on expired session blob URLs (across reloads/browsers) falls back to a clean `.json` metadata record, with status feedback and zero crashes.
- **Payment/payout sync:** `/model/settings` writes payout details (method, holder name, destination/account, currency, status) in the exact key/shape `ModelStatistics.tsx` and `/model-overview` payout cards read; save gated on required fields. Payout details from Settings appear live on `/model-overview` and admin payout views.
- Dashboard (`Dashboard.tsx`) locked; creator roster (Sara, Amy) drives creator selectors. Never modify completed pages — build new features via new files + drawer/router updates.
- Off-Platform Content Folder structure (exact order): L1 platform folders → L2: Morning/Daily/Night Selfies-Photos, Lifestyle Photos, Morning/Daily/Night Selfies-Videos, Lifestyle Videos, Voice Notes, then VIPs and Whales (each L3: Photos, Videos, Custom Content, Voice Notes). Coaching Description bullets + expandable `Detailed Description` per folder.
- Upload metadata rules (shared): standard folders require Description; VIPs/Whales sub-folders require BOTH Fan Name/Username AND Description (Save disabled until filled). Galleries with thumbnails; lightbox with prev/next + thumbnail strip; inline `<audio controls>` for voice notes.
- Agency split editable; splits applied at ingest; Payouts derives Net Payout from Statistics. Payout statuses default "Funds Processing". Admin Onboarding "Approve & Activate" adds applicant to Dashboard roster at 100%.
- Subscriptions Vault folder ordering: Wall & Free/Teaser → PPV Sets (Soft/Lingerie, Explicit/Solo, Themed/Roleplay) → Audio → VIPs/Whales. Coaching copy emphasizes multi-step PPV escalation.

## Open questions & assumptions

- Session-only blob URLs mean media previews/downloads degrade to `.json` metadata after reload or on another browser; full media persistence across sessions remains an open limitation of the snapshot system.
- Model-overview assumes all model-entered data flows through the shared snapshot store; any new Model Portal feature must register its items with the vault builder to appear on `/model-overview`.