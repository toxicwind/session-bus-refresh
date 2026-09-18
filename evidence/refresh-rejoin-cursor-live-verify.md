# Live verification: refresh-rejoin-cursor

Date: 2026-09-18. Bridge: awrawr-mcp exec.py, AWRAWR_TRANSPORT=https.
Scratch chat source (unique, worker-owned, no fleet-channel pollution):
`/home/toxic/session-bus-refresh/chat-scratch-082e5a1c.md`
Helper: `/home/toxic/session-bus-refresh/refresh_rejoin_cursor.py`

## Seed (lines 1-3)

```
[worker] joining session, rejoin requested
[worker] catching up on thread
DECISION: gamma
```

Stale packet captured at cursor=0 (worker missed decision gamma entirely).

## New activity appended (lines 4-5)

```
[worker] status: running checks
DECISION: delta
```

## Step 1 — stale→fresh refresh (cursor=0)

Packet JSON and cursor numbers recorded here. Expectation: messages =
last ≤5 non-decision lines after 0, decision = "DECISION: delta"
verbatim, cursor_out = 5.

## Step 2 — last-writer-wins (append line 6, refresh cursor=0 again)

```
DECISION: epsilon
```

Two decisions exist after the cursor (delta, epsilon). Expectation:
decision = "DECISION: epsilon", decision_line = 6. The newest wins.

## Step 3 — idempotency (refresh cursor=5 twice)

Expectation: both runs return identical packets —
`messages: []`, `decision: "DECISION: epsilon"`, `cursor_out: 5` —
md5(output1) == md5(output2), and sha256 of the source file unchanged
before/after (no side effects, no duplicates, no replayed decision).

## Step 4 — fail-open clamping (cursor=-1, cursor=999999)

Negative clamps to 0; beyond-end returns empty messages with the latest
decision. No errors.

## Results

(Filled below with actual bridge output.)
