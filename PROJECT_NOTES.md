# Ward Monitor — project notes

Served at thy.drmjp93.in (GitHub Pages, `CNAME`).
- `index.html` — Ward Monitor: fever/PCM and sugar/insulin charting for ward patients. Single file, vanilla JS, no build.
- `thyindex.html` — older Hypothyroid note tool, unrelated, kept as-is.
- Backend: Cloudflare worker `ward-monitor-api.drmjp93.workers.dev` (source NOT in this repo).

## API contract used by the front end
- `GET /api/patients` → array of `{id,name,bed,type:"fever"|"sugar"|"both",discharged,dischargedAt,temp:[[ts,°F,by]],pcm:[[ts,mg,by]],sugar:[[ts,checkpoint,glucose,insulin,by]]}`
- `POST /api/patients` `{id,name,bed,type}`
- `POST /api/patients/:id/temp|pcm|sugar|discharge`
- `DELETE /api/patients/:id/temp|pcm|sugar/:ts` (sugar delete may not exist on the worker yet; the UI reports a rejection if so)
- Optional `Authorization: Bearer <code>` header, sent only when an access code is set in Settings.

## Architecture (Dec 2026 rebuild)
- Screen = server snapshot (`localStorage.wardMonitorV1`) + unconfirmed ops replayed from the outbox (`wardMonitorOutbox`). `apply()` is idempotent.
- Ops are retried on network/5xx errors, dropped with a visible notice on other 4xx errors, and kept until a later GET confirms them.
- Hash routing (`#/`, `#/p/<id>`, `#/new`, `#/settings`, `#/discharged`) so the phone's back button works.
- Background refreshes don't redraw while an input is focused.
- Care day runs 04:00–04:00; the suggested checkpoint follows the clock.
- Alerts: temp ≥100.4 °F, glucose <70 / >180 / >300, PCM ≥4000 mg/24 h, current checkpoint due. PCM warnings for a gap under 4 h or a total over 4000 mg.

- Past sugar readings: "Enter past readings" in the sugar form, or + on an empty flowsheet cell. Day is picked once, time fills from the checkpoint's usual hour (FBS 07:00, BL 12:30, Noon PPBS 14:30, BD 19:00, Dinner PPBS 21:30, 3 AM 03:00 next morning), and each save moves to the next empty checkpoint, then the next day, then back to now.
- Insulin left blank on a sugar check is saved as 0 and shown as "no insulin". Quick dose chips: yesterday's dose for that checkpoint ±2, else 2/4/6/8 U.
- Glargine (long-acting): stored through the sugar route as checkpoint "Glargine", glucose 0, insulin = units. The front end moves these into `p.basal`. Ward board flags "Glargine due" after 24 h. If the worker validates checkpoint names or glucose ≥ 20, it must accept this.
- Sugar tab: "Sugar control" table (mean, range, % in 70–180, lows per care day) and FBS beside the previous night's glargine. "Share summary" sends a plain-text handover (share sheet, else clipboard).
- Time is "now" by default; "Change time" reveals the date-time box.
- Background redraws wait while an input is focused or a press is in progress.

## Known issues / pending
- Worker has no authentication (front end only sends a token if one is set). Add a shared-secret check on the worker, then set the code in Settings on each device.
- Discharge can't be undone (no worker endpoint).
- No service worker, so the page itself needs a connection to open.
- Add the worker source to a repo so it can be reviewed.
