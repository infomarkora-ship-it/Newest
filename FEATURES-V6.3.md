# v6.3.0: the 50-feature round (all additive, no API keys needed)

Everything here is built on top of v6.2.1. Nothing was removed or rewritten: the InstantDM code
under `server/inbound/` is untouched (RULE 1 respected), no existing route moved, and the pages
keep their layout — the new UI is one new **Toolkit** page in the sidebar plus extra controls on
the pages that needed them. All four suites pass from `server/`:

- `smoke-one.js` — ALL PASS (26 checks)
- `feats-outbound.js` — ALL PASS
- `feats-v6.js` — 42/42 checks pass
- `feats-v63.js` — **NEW this round**: 56/56 checks pass (every new endpoint exercised)

## Where the 50 features live

### In the database (upgrades of things that were weaker before)

1. **Lead tags in the database** — used to live per-browser in localStorage; now `leads.tags` + `PUT /api/leads/:id/tags`, `GET /api/tags`, server-side tag filter on `/api/leads?tag=`. Old localStorage tags are simply superseded.
2. **Undo toasts** — rejecting a lead (Review), removing a tag, adding do-not-contact from the drawer, and pausing a campaign all offer an Undo for 8 seconds. Reject-undo even re-queues the opener through `POST /api/undo/lead-reject`.
3. **Export CSV everywhere** — the Toolkit → Maintenance → Export center exports leads (all campaigns or this one), appointments, opportunities, senders, notifications, the DNC list and voice-clip metadata as CSV, built in the browser.
4. **Pagination on the leads table** — 200 at a time with a "Load more (N left)" button, backed by the real total.
5. **Bulk edit leads** — tick rows on the leads table: add/remove a tag, archive (cold), mark do-not-contact. `POST /api/leads/bulk-tags` and `POST /api/leads/bulk-edit`.
6. **Sticky saved filters** — the leads filters survive reloads (stored per browser, `mo_lead_filters`).
7. **Column sorting** — click Pipeline / Score / Last activity / Value headers to sort.
8. **"Why is this lead held?"** — a plain-English block in the lead drawer (and `GET /api/leads/:id/why-held`): pending review, AI pause, snooze, DNC, do-not-contact stage, next follow-up time — every hold explained in one place.
9. **Keyboard shortcut sheet** — press `?` anywhere.
10. **Print/PDF report** — Toolkit → Maintenance → "Print report" builds a print-only sheet from `/api/growth-report` (print stylesheet included).

### Outbound engine (all local SQL over tables that already existed)

11. **Today vs average card** — Home shows sent / replies / booked today against the 7-day average (`GET /api/stats/today`).
12. **Send-time heatmap** — Toolkit → Reporting: replies by weekday × hour over up to 180 days, with the best hour called out (`GET /api/stats/heatmap`).
13. **Opener ranking** — Toolkit → Reporting: every first message sent 3+ times, ranked by reply rate (`GET /api/stats/opener-ranking`).
14. **Follow-up timeline in the drawer** — "What happens next" shows the lead's exact sequence: which step they're on, when the next one fires, every step's text, and how many went out.
15. **Quiet-hours indicator** — Inbox rows show a "quiet hours" chip when the lead's local time (from `tz_guess`) is outside the campaign's sending window.
16. **Warm-up streak calendar** — Toolkit → Reporting: GitHub-style 35-day grid per sender from the event log, plus warm_done / holds / missed counters.
17. **Account health badge** — the health score rides on every sender card on Home (green/amber/red chip).
18. **Fuel gauge** — the sent-today meter turns amber at 80% of the daily cap and red when spent.
19. **Dry-run queue preview** — Toolkit → Automation → "Next 24 hours": exactly which pending sends would go out and which the guards would skip, with the reason, and nothing is sent (`POST /api/scheduler/preview`).
20. **Duplicate check while pasting** — the Import box checks your records against the campaign as you paste and names the duplicates before you confirm (`POST /api/leads/dupe-check`).

### Inbound / replies

21. **Reply SLA badges** — Inbox rows show "waiting 12m / 3h" chips that turn amber then red against the campaign's `slaMinutes` promise (`GET /api/stats/sla` backs it up on Toolkit).
22. **Unread counter in the tab** — the favicon gets a red badge and the title a `(N)` prefix so replies are visible from another tab.
23. **Saved replies** — manage snippets in Toolkit → Automation; insert them straight into the Inbox compose box with one dropdown (`/api/saved-replies` CRUD).
24. **Away mode** — Toolkit → Automation (or Ctrl+K → "Away for 1h"): follow-ups hold, first messages and replies keep their rules; expires by itself; banner at the top while active; the scheduler skips follow-ups while the flag is set.
25. **Keyword alert rules** — Toolkit → Automation: words like "refund" or "scam" raise matching notifications to warn/critical so they reach the bell, webhook and Telegram (`/api/alert-keywords`; the notify hook wraps growth.notify once at boot).
26. **Sentiment dot** — Inbox rows show a green/grey/red dot from the lead's stored sentiment.
27. **Opt-out one-click** — "Do not contact" in the lead drawer: DNC + stage change + tasks recalled, with Undo.
28. **Quick-jump** — press `>` to jump to search; the palette also deep-links to any lead.

### Dashboard UX

29. **Command palette** — `Ctrl+K` everywhere: pages, quick actions (away, exports, digest, client view) and real lead/message search in one box.
30. **Table density toggle** — Display prefs in the sidebar gain "Table density: Comfortable / Compact", saved per browser.
31. **Campaign quick look** — a magnifier button on every campaign row opens a drawer with its numbers without leaving the list.
32. **Skeleton loaders** — Toolkit tabs load with shimmer placeholders instead of blank space.
33. **Sticky table headers** — leads/campaigns tables keep their header row while scrolling.
34. **Relative time, exact on hover** — timestamps in the live feed carry the exact time in their tooltip; `relTime()` helper used by the new UI.
35. **Sparklines on Home KPI cards** — leads sourced, messages sent and booked carry mini trend lines from the ROI series.
36. **Notification history page** — Toolkit → Maintenance: the full bell archive, filtered by kind, read state and text search (`GET /api/notifications/history`).
37. **Confirm on danger** — destructive buttons confirm before acting (capture-phase guard, so it works on every page).
38. **Copy lead details** — one button in the drawer copies username, score, stage, niche, source note and tags to the clipboard.
39. **Keep-alive nudge** — a signed-out banner appears instead of silently failing requests.
40. **Empty-state next actions** — the empty Inbox list offers "Approve leads in Review" / "Import leads" buttons.

### Growth / reporting (Toolkit → Reporting + Maintenance)

41. **Campaign comparison** — leads, sends, reply rate, booked, won revenue, AI cost, cost-per-booked and monthly cost side by side.
42. **Import cohorts** — every import batch with how far it got: approved, contacted, replied, booked, reply rate.
43. **Funnel with conversion percentages** — Imported → Approved → Contacted → Replied → Interested → Booked, each step showing its share of the previous one.
44. **Weekly digest file** — one printable HTML page of last week's numbers, opened in a tab and saved to `server/data/reports/week-YYYY-MM-DD.html` locally — no email, no external service.
45. **Goal tracker** — set targets for replies / booked calls / leads / sends / revenue per week or month; progress computed from real data and shown on Home too.
46. **Source attribution** — a manual "source note" field on every lead (drawer) plus a reply-rate-by-source breakdown (Instagram imports vs Ad Library vs other).
47. **Lost reasons tally** — pick a reason when a lead is lost (drawer field, or bulk-edit); Toolkit tallies lost reasons and automatic rejection reasons.
48. **Response-time report** — median / p90 / average minutes a lead waits for the answer.
49. **Client view** — one toggle (Home actions or Ctrl+K) that hides internal-only panels (alerts, cost cards) for sharing the screen with a client; remembered per browser.
50. **Data hygiene page** — Toolkit → Maintenance finds orphan leads, stale tasks, queued messages to DNC names, conversations missing an Instagram id, unlinked senders and quarantined accounts — with one-click fixes for the safe ones (`GET /api/hygiene`, `POST /api/hygiene/fix`).

## Implementation notes

- New backend module: `server/src/features.js` (registered with one line at the end of `registerApi`). DB additions: `leads.tags`, `leads.lost_reason`, `leads.source_note` columns and `saved_replies` / `alert_keywords` / `goals` / `undo_log` tables — both SQLite and PostgreSQL, applied in place on boot like every earlier migration.
- Scheduler change: exactly one added gate (`away_until` skips follow-up tasks). Warm-up, caps, pacing, story-first, harvest, the InstantDM bridge and every other guard are untouched.
- The Chrome extension is untouched (still 7.2.0): everything in this round is dashboard-side.
- The weekly digest writes only inside `server/data/reports/`. Nothing is sent anywhere; the feature works even when that directory is read-only (the dashboard still gets the HTML back).
