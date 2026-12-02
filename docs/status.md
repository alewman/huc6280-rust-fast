<!-- SPDX-License-Identifier: MIT -->
# Status

The gate is `scripts/ladder.sh` (the fork's core gate: `cargo test --release` and rungs 1 to 5
against the reference's cached side, `--faults` for rung 6). The board-level check is
pcengine-rust-fast's own `scripts/ladder.sh`, run on this crate. The README's "Status" and
"Speed" have the rest.

## 2026-12-02: huc6280-rust `4e6747d` merged (reference huc6280-python `684ec86`)

huc6280-rust moved its reference from huc6280-python `03d1247` to `684ec86` (tool and document
moves; in `src/` one docstring, carried into `src/alu.rs`) and gained its own
`scripts/ladder.sh`. The merge keeps this fork's `scripts/ladder.sh` (the cached core gate) and
README, and takes the repinned fetch script, the docstring and `reference_dormann.py`'s. No code
of this fork changed, so no speed claim is made and no A/B was run.

The reference venv was reinstalled (`scripts/fetch_huc6280python.sh "" ../huc6280-python`): the
checkout at `684ec86`, clean, 6502-python `58d6d32`.

**The reference caches.** The rung 2 verdicts (`external/sst/reference-*`) and rung 5 reports
(`external/rung5/*.reference.txt`) cached from `03d1247` are byte-identical to what huc6280-rust's
ladder computed live from `684ec86` the same day, and the Dormann line is the same, so they were
kept. The lockstep traces (`external/refcache`) and the ADC/SBC tables
(`external/alu.reference.txt`) were moved aside (`external/refcache-03d1247`,
`external/alu.reference-03d1247.txt`) and regenerated from `684ec86` by the ladder.

`nice taskset -c 24-31 scripts/ladder.sh --faults`, 2026-12-02, log
`external/logs/ladder-2026-12-02.log` (not committed):

| Step | Result |
| --- | --- |
| `cargo test --release` | 23 tests pass |
| 1 | arithmetic tables identical (regenerated, byte-identical to the old); 5 of 5 scenarios identical |
| 2 | 0 cases judged differently under either decimal formula |
| 3 | `success at $5675 after 20936652 instructions (test case 240)` |
| 4 | 38 of 38 scenarios identical (the regenerated lockstep traces byte-identical to the old) |
| 5 | 8 of 8 identical (6 MAME replays, 2 synthetic runs) |
| 6 | 43 caught, 0 missed (huc6280-rust's 40 and three on this fork's shortcuts) |

`core gate: PASS` (exit 0). The board check on this crate is pcengine-rust-fast's ladder, run the
same day (its docs/status.md).

Nothing here was run on a real console: every count is equivalence with huc6280-rust and the
reference (execution fidelity), not hardware accuracy.
