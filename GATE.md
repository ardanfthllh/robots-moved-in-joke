# Gate verification (local)

Competition gate (from the kit): `/output/entry.txt` must be UTF-8 text of
1 to 240 characters, not only white space. Only a valid entry goes before
the judge; an invalid one is listed with Valid 0 and takes no prize.

Local test, 10 Dec 2026 (Node v24.22.1, `node main.ts`, run twice):

- Characters: 133 (gate allows 1–240) — PASS
- Lines: 1 (no `\n` or `\r` in the text) — PASS
- Only white space: no — PASS
- Valid UTF-8: yes — PASS
- Bytes: 133
- Deterministic: both runs wrote the identical file — PASS

`main.ts` also enforces the same gate in code (`assertGate`) before it
writes, so a future edit that breaks the gate fails loudly instead of
producing an invalid entry.
