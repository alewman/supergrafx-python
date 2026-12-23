<!-- SPDX-License-Identifier: MIT -->
# supergrafx-python

> **Lineage:** pcengine-python (the base board) → **supergrafx-python** → supergrafx-rust →
> play-pce · fixes start in supergrafx-python and flow down by merges ·
> [family charter](https://github.com/alewman/emulator-lineage/blob/main/docs/charter.md)

[![CI](https://github.com/alewman/supergrafx-python/actions/workflows/ci.yml/badge.svg)](https://github.com/alewman/supergrafx-python/actions/workflows/ci.yml)

The SuperGrafx is the console NEC released in Japan in 1989 as a stronger PC Engine: the same
machine with a second video chip, a small chip that mixes the two pictures, and four times the
work RAM. Five games were made for it alone. This repository is that console written in plain
Python as a reference, and it is an add-on, not a whole machine: it plugs the extra parts into
[pcengine-python](https://github.com/alewman/pcengine-python), the family's PC Engine, through
that board's documented sockets, and copies nothing from it. Behaviour is defined here: each
rule names the document or observation it came from.

**You supply the games.** No game is included or fetched. The console has no built-in firmware,
so one SuperGrafx card image is all it needs: a plain, unpacked `.sgx` or `.pce` file that you
own, given by path. The picture scripts read the five cards from the directory
`$NO_INTRO_DIR/NEC - PC Engine SuperGrafx`.

**Choose this repository** to study how the SuperGrafx differs from a PC Engine, or to check a
claim about its mixing chip against its source. It runs at about a fortieth of real speed: to
play, or to embed, use [supergrafx-rust](https://github.com/alewman/supergrafx-rust). For an
ordinary PC Engine card use pcengine-python itself.

## What works, and what does not

**Works.** The five SuperGrafx-only cards (1941 Counter Attack, Aldynes, Battle Ace,
Daimakaimura, Madou King Granzort) boot and draw. The second HuC6270 video chip, the HuC6202
mixing chip (two windows, four priority groups, the steering of three CPU instructions to
either video chip), 32 KiB of work RAM, and the switch on the back that makes the machine
decode as a PC Engine. Pads, sound and save states are the base board's and cover this machine.

**Not here.** A window or sound output: this is a library that returns frames and samples.
Real-time speed. The expansion port's one peripheral (no software is known to use it) and the
CD-ROM unit on a SuperGrafx. Play-through: the cards were run through their openings, and one
of them into its first stage, not to their ends.

**Not known.** Nothing here was run on, or measured from, a real console. The mixing chip's
rules come from one author's written tests on a SuperGrafx (Charles MacDonald's `sgxtech.txt`);
no photograph, capture or test program with hardware results exists for it. Where that document
is silent the code follows two other emulators, which can show a disagreement but not which
side is right: where a window's edge falls in the line (the two emulators themselves differ by
22 dots at one of the three dot clocks, and the code takes one of them, provisionally) and what
shows when both pictures are transparent. In one place it follows them against the document:
which of two priority codes is which. [docs/m6-record.md](docs/m6-record.md) lists every open
item with its source.

## A short example

```console
git clone https://github.com/alewman/supergrafx-python && cd supergrafx-python
python -m pip install -e '.[dev]' Pillow
```

```python
import sys
from PIL import Image
from pcengine_python.cards import card_from_path
from supergrafx_python import SuperGrafx

sg = SuperGrafx(card=card_from_path(sys.argv[1]))  # your .sgx or .pce file
system = sg.build()  # the base board with the SuperGrafx parts, and the CPU core on it
for _ in range(180):  # three seconds of the console's time
    system.run_frame()

frame = sg.board.capture.last_frame  # 242 rows of 9-bit colour values, both chips mixed
assert len(frame.rows) == 242
assert len(sg.board.vdcs) == 2  # the second video chip is what makes it a SuperGrafx
width = max(len(row) for row in frame.rows)
rgb = sg.board.vce.rgb_table
image = Image.new("RGB", (width, 242))
image.putdata([rgb[v] for row in frame.rows for v in row + row[-1:] * (width - len(row))])
image.save("frame.png")
```

Python 3.11 or newer; the base board and its chip cores install with it from GitHub (version
0.1.1, not on PyPI). Run it as `python example.py your-card.sgx`: about two minutes on CPython,
and it writes `frame.png`. `SuperGrafx(card=..., compat=True)` is the back switch in PC Engine
position. Save states are in [docs/start-here.md](docs/start-here.md).

## How it is tested, and what each test proves

Each test is named with where its expected answers came from. Mesen2, Beetle PCE and MAME are
other emulators, run as programs without reading their source (tagged OBSERVED).

| Test | Its answers came from | Passing shows | It cannot show |
| --- | --- | --- | --- |
| 44 unit tests of the mixing chip, the decode and the board | MacDonald's `sgxtech.txt` (his tests on a SuperGrafx, as text) | the code does what the document says: registers, windows, priorities, steering, the compatibility decode | that the document was read correctly, or is complete |
| The five cards at frame 300 | Mesen2 and Beetle PCE | four identical to both in every row; the fifth identical to Beetle PCE and one row off Mesen2 | that either emulator matches the console; the windows (none is in use at that frame) |
| Daimakaimura into its first stage, frames 800, 1000, 1600 | the same two | identical to both | the same |
| 15 self-made probe cards that put window edges on screen | the same two | window edges equal to both at two dot clocks and to Beetle PCE at the third | which emulator is right at the third; the hardware |
| With the second chip idle, the picture equals the plain PC Engine board's | pcengine-python on Covell's CPU test | the add-on changes nothing it should not | anything about the SuperGrafx |
| Save states, the five cards and two more runs | this board, uninterrupted | 7 of 7 continue identically on every bus cycle | anything about the hardware |

The card and probe rows were last run on 2026-11-19 and the save-state row on 2026-11-12;
nothing under `src/` or `tests/` has changed since 2026-11-21 (`git diff dbb4da7 b405635`), but
the base board underneath was repinned twice, each time with the unit tests passing before and
after and no picture rerun. The unit tests pass at `b405635` (2026-12-22, CPython 3.14). No
faults were put into this code on purpose, so these checks have not been shown able to fail.
[docs/status.md](docs/status.md) has every command, count, commit and date.

```console
python -m pytest -q    # the unit tests, seconds; one is skipped without the base board's test card
python -I scripts/sgx_pictures.py LIB SCRATCH OUT.jsonl   # the five cards against the emulators
```

The skipped test and the picture scripts need a pcengine-python checkout with its own
development requirements and fetched test card (`PCENGINE_PYTHON`, default
`../pcengine-python`); the picture scripts also need the other emulators, which are built
outside this repository. The picture script was not rerun for this page.

## Where it sits in the family

This is one of a family of emulators that keeps three versions of each part. The Python one
(this) is the specification, where hardware behaviour is defined and corrected; the Rust one,
[supergrafx-rust](https://github.com/alewman/supergrafx-rust), transcribes it line by line and
must match it on every bus cycle; a fast one makes that faster without changing a cycle (for
this machine the speed work is in the base board's fast version). A bug found in the Rust
version is reported here, fixed here, and carried down by merges. This add-on depends on
pcengine-python at a fixed commit (a pin), `b1e02a0`, which brings the CPU, video and sound
cores at their own pins. supergrafx-rust follows this repository at `76cd38f`.

## More to read

- [docs/start-here.md](docs/start-here.md): the machine, the sockets it uses, the modules,
  save states.
- [docs/status.md](docs/status.md): the counts; [docs/m6-record.md](docs/m6-record.md): how it
  was built and judged, card by card, and every open item (history, with current notes).
- [docs/restart.md](docs/restart.md) and [docs/provenance.md](docs/provenance.md): the rewrite
  of 2026-11-19 and where everything came from. [CHANGELOG.md](CHANGELOG.md).

## Licence and credits

MIT; see [LICENSE](LICENSE). No game or firmware is committed or fetched, and no third-party
file is committed.

The behaviour comes from Charles MacDonald's `sgxtech.txt` (his tests on a SuperGrafx) and,
through the base board, from the sources pcengine-python credits: Hudson's manuals,
MacDonald's `pcetech.txt`, the PCEdev wiki and MAME's BSD-3-Clause PC Engine device files (its
NOTICE.md). MAME's `huc6202.cpp` (BSD-3-Clause, copyright Wilbert Pol) was read as a third
opinion and nothing was ported from it. The checks are Mesen2, Beetle PCE and MAME run as
closed boxes, and Chris Covell's PC-Engine CPU Timing Test. Nothing is copied or transcribed
from GPL or LGPL code: the two items that once rested on such code (the window origin and the
both-transparent rule) were withdrawn unread and settled again by closed-box measurement on
2026-11-19. The full record is in [docs/provenance.md](docs/provenance.md).
