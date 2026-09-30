# session-bus-refresh — one-shot stateless refresh/rejoin packet

<div align="right">

![python](https://img.shields.io/badge/python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![stdlib only](https://img.shields.io/badge/stdlib-only-4B8BBE?style=for-the-badge)
![pure read](https://img.shields.io/badge/pure_read-no_side_effects-2EAD33?style=for-the-badge)

</div>

## Why should you care?

Refresh is the **same one-shot join-packet read at a newer cursor**. A worker
(or parent) holding a stale session-bus packet doesn't restart a daemon, repair
state, or run backfill logic — it makes one stateless call and gets back
everything after cursor N: the last five message lines, the latest decision
verbatim, and a new cursor M. Pure read, no side effects, byte-identical on
repeat. Verified live.

**License:** none declared (single-purpose utility) · **Security:** read-only by construction — `side_effects: false`, source file hash unchanged

## Features

- **One-shot** — single invocation, no daemon, no server, no state repair
- **Last-writer-wins decisions** — the decision field is always the newest `DECISION:` line in the source, independent of the cursor
- **Fail-open cursor clamping** — negative cursor → 0; cursor past EOF → empty messages; unreadable source → empty packet; a stale cursor never errors
- **Idempotent** — `refresh(source, M)` with the packet's own `cursor_out` returns byte-identical output; source file hash unchanged (proven in `evidence/`)
- **Sibling-compatible** — layers over any cursor-argumented join-packet fetcher on the same append-only source protocol

## How it works

```mermaid
flowchart LR
    W[worker holding stale packet] -->|source file + cursor N| R[refresh_rejoin_cursor.py]
    R -->|read lines after N| M[messages: last ≤5 lines]
    R -->|scan whole source| D[decision: newest DECISION: verbatim]
    R -->|line count| C[cursor_out M]
    M --> P[fresh packet JSON]
    D --> P
    C --> P
```

## Quick start

```bash
python3 refresh_rejoin_cursor.py <source_file> <cursor>
```

That's it — one command. Example source files follow the fleet-channel
convention: append-only text, newest lines at the bottom.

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

## Idempotency proof

`refresh(source, M)` where M is the packet's own `cursor_out` returns:

- `messages: []` (nothing after M)
- the same `decision` and `cursor_out: M`

Running the same refresh twice yields byte-identical output and the source
file hash is unchanged — verified live, see
`evidence/refresh-rejoin-cursor-live-verify.md`. No side effects, no
duplicates, no second-decision replay. Documented here, proven on the box.

## Files

- `refresh_rejoin_cursor.py` — the refresh helper (single file, stdlib only)
- `driver.py` — local driver exercising the seed/stale/append/last-writer-wins/idempotency/clamp steps
- `evidence/` — live verification logs and proofs, including sibling join-packet-fetcher compatibility notes

## License & security

No license file ships in this repo. The helper is a pure read: it never
writes, never errors on stale input, and the source hash is verified unchanged
after every run.
