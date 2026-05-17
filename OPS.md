# Operations — es-levels-public

Operational runbook for the Phase 19 mobile live cast. Covers: restart, verification, credential rotation, troubleshooting, the two pills, cache-busting, quota math, and decommission.

---

## 1. Canonical URLs

- **Mobile cast URL:** https://togbor.github.io/es-levels-public/x441073011215dded/
- **Pusher dashboard:** https://dashboard.pusher.com/apps/2155760/console
- **Local server health:** http://127.0.0.1:8080/api/health

---

## 2. Restart procedure (D-09 publisher + D-04 credentials)

To restart the laptop server:

1. Open a **fresh cmux interactive terminal** — NOT a `nohup`-spawned shell, NOT claude-code's Bash tool, NOT a tmux/screen/zsh subshell of any of those. The cmux daemon ancestry check is strict and will reject CMUX-pull from a non-interactive descendant after the first call. (Verbatim from `CLAUDE.md` Commands §: *"launch from your own interactive cmux terminal — NOT via nohup and NOT from claude-code's Bash tool — otherwise the CMUX-pull path … will be rejected after the first call. See memory note 'cmux-daemon-ancestry-check' for the gory details."*)
2. `cd /Users/togborwentum/code/levels/claude_levels`
3. `python3 server.py`
4. Confirm the server boot log shows:
   - `[mirror] enabled — cluster=us2 key=f8ffbf...` (cluster is `us2`, not the `us-east-1` placeholder in plan docs)
   - `[mirror] heartbeat thread started` (the periodic publisher)
   
   If you instead see `[mirror] credentials not found — mobile cast disabled`, the `.pusher-credentials.json` file at the repo root is missing or unreadable — see Section 4 to recreate it.

If CMUX-pull starts returning "Broken pipe" mid-session, the ancestry guard tripped. Stop the server and restart from a new cmux interactive terminal.

---

## 3. Verify the cast is flowing (30-second check)

Three steps:

1. **Server health** — `curl -s http://127.0.0.1:8080/api/health | python3 -m json.tool`. Confirm `lastMirrorPublishAt` is a Unix timestamp within the last ~60 seconds (the heartbeat thread fires at least every 30s, so anything older than ~60s means publishes are stalled). Confirm `lastMirrorPublishErr` is `null`.
2. **Pusher dashboard** — open https://dashboard.pusher.com/apps/2155760/console → Debug Console → confirm channel `levels` appears with ≥1 active connection and `snap` events streaming in.
3. **Mobile cast page** — open https://togbor.github.io/es-levels-public/x441073011215dded/ on the phone → confirm freshness pill says `fresh Xs` (not `stale` or `awaiting`) and connection pill says `live`.

If any of the three fails → Section 5.

---

## 4. Rotate Pusher credentials (D-04)

Used when a credential is suspected of leaking, or on a routine rotation schedule:

1. Pusher dashboard → App Keys → **Generate new key pair** → copy the new `key` and `secret`.
2. Edit `/Users/togborwentum/code/levels/claude_levels/.pusher-credentials.json` on the laptop — update the `key`, `secret`, and (if changed) `cluster` fields. **Do NOT commit the file** — the `.pusher-credentials*` glob in the trading repo's `.gitignore` blocks it. Confirm with `git check-ignore .pusher-credentials.json` (should exit 0).
3. Restart the server per Section 2. Confirm the boot log shows the NEW key prefix.
4. **If the PUBLIC KEY also changed** (it should not on a routine rotation, but does if the old key was leaked publicly): edit this public repo's `docs/x441073011215dded/index.html` — replace the `PUSHER_KEY` constant with the new public key value. Commit + push. Wait for the 10-min GH Pages CDN TTL OR force-refresh on the phone (Section 7).
5. Confirm the mobile cast is still arriving (Section 3 three-step check). ONLY THEN revoke the old key pair in the Pusher dashboard — the "confirm before revoke" ordering prevents a self-inflicted lock-out.

---

## 5. Troubleshooting

**Stale pill stays red on the phone:**
- (a) Check `/api/health` — if `lastMirrorPublishErr` is non-null, see the error catalog below.
- (b) Check the laptop is not sleeping or in low-power mode.
- (c) Check the desktop browser tab with the trading dashboard is actually open and running `compute()`. The publisher is browser-driven per D-09: no browser tab = no publishes = stale.

**Boot log shows `[mirror] publish error: HTTP Error 401` repeating:**
- Clock drift. Pusher REST rejects auth signatures whose `auth_timestamp` is off by more than 600s. Check `date` against an NTP source. macOS automatic time sync should normally keep this under 10 minutes; if drift exceeds that, force a sync.

**Boot log shows `[mirror] publish error: HTTP Error 403` with body containing "over quota":**
- Daily quota exhausted (very unlikely — phase math is 2-7% of Sandbox quota). Check Pusher dashboard → Statistics → Messages 24h. If a runaway loop is identified, restart the server — that clears `_last_hash` and re-engages the delta gate.

**Mobile page shows `browser not supported` pill:**
- Rare (Pusher 8.x supports all modern browsers). Try a different browser or reload.

---

## 6. Reading the two pills (RESEARCH.md Q6c)

Two distinct pills in the header, two distinct meanings:

- **Connection pill (left)** — driven by Pusher SDK WebSocket state.
  - `live` = healthy
  - `connecting…` = transient
  - `offline` = phone's network is down
  - `browser not supported` = catastrophic, rare
- **Freshness pill (right)** — driven by last-event-timestamp watchdog (60s threshold).
  - `fresh Xs` = a publish arrived within the last 60s
  - `stale 60s+` = no publish in over a minute (publisher silent or laptop asleep)
  - `awaiting…` = NO publish has EVER arrived in this tab's lifetime (just-opened tab + publisher off, or the page beat the first heartbeat by a few seconds)

**Diagnostic rule:** if connection is `live` but freshness is `stale`, the publisher is the problem — check `/api/health` and the desktop browser tab. If connection is `offline`, the phone's connectivity is the problem.

---

## 7. Cache-busting (D-21)

- GitHub Pages serves HTML with a 10-min CDN TTL. After a deploy to this repo, the phone may show the old HTML/CSS for up to ~10 minutes.
- Routine changes: wait it out.
- Emergency cache-bust: append `?v={timestamp}` to the URL once (e.g., `https://togbor.github.io/es-levels-public/x441073011215dded/?v=20260516`). Do NOT bookmark the query-string variant — the bookmark will lock to that version. After verifying the fix, drop the query string from the URL bar before re-bookmarking.

---

## 8. Expected daily quota burn (RESEARCH.md Q1c)

- Steady-state during active trading: ~3-5 publishes/min + idle heartbeats ≈ **~4,320 publishes/day** ≈ **2% of Pusher's 200K/day Sandbox quota**.
- Worst-case bound (ROADMAP §Phase 19): ~14,400/day = ~7%. Still well under the 10% target.
- Where to check: Pusher dashboard → Statistics → Messages (24h panel).

Sandbox tier is free and adequate. No upgrade required.

---

## 9. Decommission (if ever needed)

To stop the cast permanently:

1. Delete `/Users/togborwentum/code/levels/claude_levels/.pusher-credentials.json` on the laptop → on next server restart, the publisher boots in fail-open mode (`MIRROR_ENABLED=False`) → no more publishes.
2. Optionally: delete this public repo OR rotate the obscure path (move `docs/x441073011215dded/` to a new 16-hex directory; commit; push) so the old URL stops resolving.
3. The Pusher app itself can stay — Sandbox is free, no cost to leave idle.

---

*Decision references: D-04 (credential file location), D-09 (browser-driven publisher), D-15 (mobile row layout), D-17 (obscure path), D-18 (public repo = pure static mirror), D-19 (/api/health extension), D-20 (this runbook), D-21 (CDN cache-busting policy). See `.planning/phases/19-mobile-live-cast/19-CONTEXT.md` in the trading repo for full decision text.*
