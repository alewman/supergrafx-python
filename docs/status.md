<!-- SPDX-License-Identifier: MIT -->
# Status

Every check with its command, its count, and the commit and date it was measured. This is the
Python version of the SuperGrafx add-on, the specification its Rust version is transcribed from;
it runs on pcengine-python, the base board. Brought up to date on 2026-12-22 at `b405635`: the
rows marked 2026-12-22 were run that day; every other number is quoted from the record named
beside it ([restart.md](restart.md), [m6-record.md](m6-record.md)) and was not rerun.

**What the judges are.** Mesen2, Beetle PCE and MAME are other emulators, run as closed boxes:
they can show a disagreement, not which side is right (the family's tag is OBSERVED). The mixing
chip's rules come from MacDonald's `sgxtech.txt`, a document (DOC). Nothing here ran on a real
console, and no check here has hardware behind it.

**The commits.** The history before `dbb4da7` was removed on 2026-11-21, so the commits the
records name are on no branch; `dbb4da7` committed the clean rewrite's tree as one commit, and
`git diff dbb4da7 b405635 -- src tests` is empty (checked 2026-12-22). What has moved since is
the base board underneath: each row names the base it ran on. (Corrected 2026-12-22: this file
said main pins the base board as `2a3768f`; `pyproject.toml` pins `b1e02a0` since 2026-12-08.)

## Checks

| Check | Command | Count | Commit, date |
| --- | --- | --- | --- |
| Unit tests | `python -m pytest -q` in a clean virtual environment made from this commit (the base board and its cores from their GitHub pins) | 43 passed, 1 skipped (the test that needs the base board's fetched test card); 44 passed with `PCENGINE_PYTHON` naming a pcengine-python checkout that has it; CPython 3.14.4. PyPy not rerun: 44 passed on 2026-12-07 (row below) | `b405635`, 2026-12-22 |
| The README's example | extracted from the README and run on a SuperGrafx card (Aldynes) | runs, both asserts hold, writes a 341 x 242 picture; 180 frames in 1 min 55 s (0.03 of real time, CPython 3.14.4, a shared Linux machine) | `b405635`, 2026-12-22 |
| Unit tests across the repin to pcengine-python `b1e02a0` (huc6270-python `a7170c4`) | `pytest -q` on both bases | 44, the same on both (the commit's message; pcengine-python docs/status.md, the PSG row) | `b405635`, 2026-12-08 |
| Unit tests as run on 2026-12-02 | `pytest -q` | 44 passed; CPython 3.14.4, the repository's `.venv` (base board installed at `03ac699`, core at `6ce348e`: the trees then pinned as `2a3768f` / `03d1247` after the history resets; not a fresh install from the pins) | `29e90f6` (the SPDX headers), 2026-12-02 |
| Quick suite, the base board on the HuC6270 core (repin to pcengine-python `2ce9079`, huc6270-python `bd8ac38`) | `PYTHONPATH=<base tree>/src pytest -q`, the base at `96f132e` (before) and `2ce9079` (after) | 44 passed before and after, CPython 3.14.4 and PyPy 7.3.23 | 2026-12-07 |
| Quick suite, PyPy and CPython | `pytest -q` | 44 passed | on base `03ac699`, 2026-11-19 |
| Five library cards, frame 300, rows against Mesen2 / Beetle PCE (OBSERVED, emulator tier) | m6-record.md, "Pictures" | 1.0000 / 1.0000 on four; Granzort 0.9959 / 1.0000 (C-MESEN1, row 0) | on base `03ac699`, 2026-11-19 (run `base-03ac699-2026-11-19`) |
| Daimakaimura past the title, `run@400+10 run@700+10`, frames 800, 1000, 1600 | m6-record.md | 1.0000 / 1.0000 at each | on base `3318027`, 2026-11-19 (not rerun on `03ac699`, which changes no line the library reaches) |
| Window and backdrop probes, 15 probe cards x 3 judges | restart.md | identical figures on every probe and judge to the run on `3318027` | on base `03ac699`, 2026-11-19 (run `probes-base-03ac699-2026-11-19`) |
| Base-mode fallback, MAME runs (`sgx_fallback.py`, `sgx_mame.py`) | m6-record.md | as recorded there | not re-measured since 2026-11-12 (before the clean rewrite; the first compares the board with itself, MAME draws no window on the probes) |
| Save states over the SuperGrafx (VPC, page, both VDCs) | `pytest tests/test_state.py` (a synthetic card) | in the quick suite | in the quick suite |
| Save states, a round trip on the five library cards | README, "Status" | 5 of 5 | not re-measured since 2026-11-12 |

The last recorded card results are the "Five library cards" and "Daimakaimura" rows, 2026-11-19.

## Not rerun, and why that is safe (or not)

- **The cards, Daimakaimura and the probes** ran on base `03ac699` (or `3318027`) on 2026-11-19.
  This repository's code is unchanged since. The base board has changed underneath in three
  steps, none of which was meant to change behaviour, and each was checked there, not by a
  picture run here: socket 5's `next_due` (unused here), the video chip's move to huc6270-python
  (`2ce9079`: unit tests here 44 before and after; all 277 of pcengine-rust's reference traces
  byte-identical) and huc6270-python `a7170c4` (an option with its default unchanged). That is
  evidence of no change, not a rerun.
- **The save-state round trip on the cards** and **the fallback and MAME runs** were last run on
  2026-11-12, before the rewrite of 2026-11-19. Not safe to assume: owed below.
- **No faults have been put into this repository on purpose** to show its checks can fail.
  supergrafx-rust does that for the transcription, which says nothing about these checks.

## Upstream and downstream

| What | Commit | Read from |
| --- | --- | --- |
| pcengine-python, the base board | `b1e02a0` | `pyproject.toml` |
| the CPU, video and sound cores | by the base board's pins (huc6280-python `03d1247`, huc6270-python `a7170c4`; `b1e02a0` still carries its own sound generator) | pcengine-python's `pyproject.toml` at that commit |
| supergrafx-rust follows this repository at | `76cd38f` | its `scripts/fetch_reference.sh` |

**Waiting to travel.** supergrafx-rust follows `76cd38f` on base `2a3768f`. Since then this
repository has only repinned its base (`d2860bf`, `b405635`) and added licence headers and
documents: no `src` or `tests` change, so the Rust side owes a repin and new reference traces,
not new code. The base board itself is one behaviour-neutral step ahead of the pin here
(pcengine-python `9914ccb`, the sound generator's move to its own core).

**Pushed.** Local main equals GitHub's (`b405635`).

## Branches

`main`; `docs-2026-12-22` (this documentation pass, local).

## Owed

- Save states on the five cards and the fallback run, rerun on the code and base as they are.
- A picture run of the five cards on the current base (the last is 2026-11-19).
- The window origin at the 7.16 MHz dot clock is provisional: the two emulators differ by 22
  dots and the code takes Beetle PCE's value ([m6-record.md](m6-record.md), U-SGX1).
- No release tag exists (the tags went with the history reset of 2026-11-21); `pyproject.toml`
  says 0.1.1 and CHANGELOG.md says "Releases are git tags". A tag is the owner's call.
- `tests/test_gate.py` is skipped in continuous integration and in any fresh install: it needs a
  sibling pcengine-python checkout with its fetched test card.

## The README as it was

> Everything below its first paragraph, moved whole from the README on 2026-12-22 (its text of
> 2026-12-02). It is history: where it differs from the tables above, they are right. It named
> release 0.1.0 (the manifest says 0.1.1) and the base pin `2a3768f` (now `b1e02a0`). Its
> example runs 300 frames, about three minutes on CPython.

**Status (2026-11-12, release 0.1.0): built (milestone 6 of the PC Engine family).** The five
library cards are row-identical to Beetle PCE and, but for one row of one card, to Mesen2; past
the title, Daimakaimura's cutscene and first stage are identical to both. Save states are the
base board's and cover this machine (a round trip on all five cards). Nothing here was run on a
real console. See [docs/m6-record.md](m6-record.md) for what was built, the judges, the
picture results, the measured base-mode fallback and the U/C entries with their tiers (the
priority labels, C-SGX1, were decided on 2026-11-12), and [CHANGELOG.md](../CHANGELOG.md).
Python floor 3.11 (PyPy supports it); this is a reference board, correct, not fast.

```sh
python -m venv .venv-pypy   # PyPy 3.11 is the platform; CPython works for the tests
.venv-pypy/bin/python -m pip install -e ".[dev]"
.venv-pypy/bin/python -m pytest -q
```

The base board is pinned by its git commit in `pyproject.toml` (`2a3768f`, pcengine-python's
history reset of 03ac699's board, the clean rewrite of 2026-11-19 plus the crop of a display that
starts before the row; on GitHub, so a plain install fetches it; [docs/restart.md](restart.md)
has the repins). Every rung with its command, count and date is in
[docs/status.md](status.md); `docs/start-here.md` says which sockets are used and why a board change was needed.
HuCards are bring-your-own, read in place by path, never committed.

```python
from pcengine_python.cards import card_from_path
from supergrafx_python import SuperGrafx

sg = SuperGrafx(card=card_from_path("Daimakaimura (Japan) (En).sgx"))
system = sg.build()  # the real HuC6280 core on the board
for _ in range(300):
    system.run_frame()
rows = sg.board.capture.last_frame.rows  # 242 rows of 9-bit palette values
```

Save states: `pcengine_python.state.save_state(system)` and `load_state`
([docs/start-here.md](start-here.md) "Save states"). The picture scripts use the base board's
`scripts/` from its checkout (`PCENGINE_PYTHON`, default the sibling `../pcengine-python`) and read
the cards from `"$NO_INTRO_DIR/NEC - PC Engine SuperGrafx"`.
