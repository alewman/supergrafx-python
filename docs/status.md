<!-- SPDX-License-Identifier: MIT -->
# Status

Every rung, its command, its count, and the commit and date it was measured (charter
methodology, "Documents"). Tier: `x-python`, the reference SuperGrafx add-on, on
pcengine-python. The numbers are taken from [restart.md](restart.md) and
[m6-record.md](m6-record.md) as they stand; this file re-measures nothing except the quick suite
(the "today" row).

**The commits.** The history before `dbb4da7` was removed on 2026-11-21, so the commits the
records name are on no branch now; `dbb4da7` committed the clean rewrite's tree as one commit and
`git diff dbb4da7 HEAD -- src` is empty. The base board the rows ran on is named in each row
(pcengine-python `03ac699`, the board main pins today as `2a3768f`, the same board after that
repository's own history reset). The referees (Mesen2, Beetle PCE) are emulators run as closed
boxes, tier 5; nothing here ran on a real console.

## Rungs

| Rung | Command | Count | Commit, date |
| --- | --- | --- | --- |
| Quick suite, today | `pytest -q` | 44 passed; CPython 3.14.4, the repository's `.venv` (base board installed at `03ac699`, core at `6ce348e`: the trees main pins as `2a3768f` / `03d1247` after the history resets; not a fresh install from the pins) | `29e90f6` (the SPDX headers), 2026-12-02 |
| Quick suite, the base board on the HuC6270 core (repin to pcengine-python `2ce9079`, huc6270-python `bd8ac38`) | `PYTHONPATH=<base tree>/src pytest -q`, the base at `96f132e` (before) and `2ce9079` (after) | 44 passed before and after, CPython 3.14.4 and PyPy 7.3.23 | 2026-12-07 |
| Quick suite, PyPy and CPython | `pytest -q` | 44 passed | on base `03ac699`, 2026-11-19 |
| Five library cards, frame 300, rows against Mesen2 / Beetle PCE (OBSERVED, emulator tier) | m6-record.md, "Pictures" | 1.0000 / 1.0000 on four; Granzort 0.9959 / 1.0000 (C-MESEN1, row 0) | on base `03ac699`, 2026-11-19 (run `base-03ac699-2026-11-19`) |
| Daimakaimura past the title, `run@400+10 run@700+10`, frames 800, 1000, 1600 | m6-record.md | 1.0000 / 1.0000 at each | on base `3318027`, 2026-11-19 (not rerun on `03ac699`, which changes no line the library reaches) |
| Window and backdrop probes, 15 probe cards x 3 judges | restart.md | identical figures on every probe and judge to the run on `3318027` | on base `03ac699`, 2026-11-19 (run `probes-base-03ac699-2026-11-19`) |
| Base-mode fallback, MAME runs (`sgx_fallback.py`, `sgx_mame.py`) | m6-record.md | as recorded there | not re-measured since 2026-11-12 (before the clean rewrite; the first compares the board with itself, MAME draws no window on the probes) |
| Save states over the SuperGrafx (VPC, page, both VDCs) | `pytest tests/test_state.py` (a synthetic card) | in the quick suite | in the quick suite |
| Save states, a round trip on the five library cards | README, "Status" | 5 of 5 | not re-measured since 2026-11-12 |
