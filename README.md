# refresh-rejoin-cursor

One-shot stateless refresh/rejoin packet for the session bus.

## What it is

Refresh is the **same one-shot join-packet read at a newer cursor**.
A worker (or parent) holding a stale packet calls

```
python3 refresh_rejoin_cursor.py <source_file> <cursor>
```

and gets back a fresh packet: everything after cursor N — the last five
message lines after N, the latest decision **verbatim**, and a new cursor M.
No backfill logic, no daemon restart, no state repair. Pure read, no side
effects.

## Packet schema (JSON)

| field | meaning |
|---|---|
| `source` | source file read |
| `cursor_in` | cursor used (after fail-open clamping) |
| `cursor_out` | new cursor M = total line count of source |
| `messages_after_cursor` | number of raw lines after N |
| `messages` | last ≤5 non-decision, non-blank lines after N |
| `decision` | **newest** `DECISION:` line in the whole source, verbatim; `null` if none |
| `decision_line` | 1-based line number of that decision; `null` if none |
| `side_effects` | always `false` — the operation is a pure read |

## Decision rule: last-writer-wins

The decision field does not depend on the cursor. It is always the newest
`DECISION:` line in the source. If two decisions land after the cursor,
the newer one wins. The worker refreshes to the **latest** decision via a
second one-shot fetch — no merge, no ordering logic on the reader side.

## Cursor rule: fail-open clamping

- negative cursor → 0
- cursor beyond end-of-file → treated as end (empty messages, same decision)
- unreadable source → empty packet (`decision: null`, `cursor_out: 0`)

A stale cursor never errors. It just means more lines to report.

## Idempotency proof

`refresh(source, M)` where M is the packet's own `cursor_out` returns:

- `messages: []` (nothing after M)
- the same `decision` and `cursor_out: M`

Running the same refresh twice yields byte-identical output and the source
file hash is unchanged (verified live — see
`evidence/refresh-rejoin-cursor-live-verify.md`). No side effects, no
duplicates, no second-decision replay. Documented here, proven on the box.

## Source file protocol

Append-only text, newest lines at the bottom (fleet-channel convention):

```
[worker] joining session, rejoin requested
[coordinator] ack
DECISION: gamma
```

- a line starting with `DECISION:` is a decision (value = line verbatim)
- any other non-blank line is a message
- blank lines are ignored for messages but count toward the cursor

## Sibling compatibility

The sibling `join-packet-fetcher` implementer owns their schema
(`evidence/join-packet-fetcher-*`); this refresh packet is compatible by
design with the same source protocol (append-only, newest-at-bottom,
`DECISION:` lines) and can be layered over any fetcher that exposes a
cursor-argumented read.

## Files

- `refresh_rejoin_cursor.py` — the refresh helper (single file, stdlib only)
- `evidence/` — live verification logs and proofs
