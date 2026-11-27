# Changelog: GESTALT for Digitakt

**This is the Digitakt mk1 version** (`gestalt-dt`). For the Digitone, see
[GESTALT for Digitone](https://github.com/ClaidArremer/digitone-gestalt).

Each version's files are in `elemods/` (`gestalt-dt-<version>-os1.54.elemod` and `-os1.53`); the newest is
there, older ones are in the history of this repo.

## 1.0 (2026-11-27)

- **RADS and PUMP on two master pages**, each with its own screen: FUNC + LFO opens RADS (1/4), again for
  PUMP (2/4), in the order the sound goes through them, then the mixers.
- **PUMP**: COMP, REL, **WARM** (back from PUMP 1.x: soft saturation after the compressor) and OUT, under
  an oscilloscope-style screen of the last 3 s of gain reduction. RATIO is gone: COMP sets it (as AUTO
  did). The turntable animation and the GR meter are gone.
- **RADS**: TABLE, DRIVE, SRR and MIX (was BLEND), under the same kind of screen, showing the curve.
- Both pages share one look: the screen on top, four controls under it, name above and value below.
- Copy, paste and clear work per page.
- Settings still saved with the project, in the kit: WARM shares COMP's word. GESTALT 0.x and PUMP 1.x kits
  load.
- OUT glides across each block while WARM is on, so turning it doesn't click.
- The bottom knobs (E–H) turn the same four controls as the top ones (A–D).
- Press + turn on OUT goes in 3 dB steps on both sides of 0 dB.
- Fixed: the page could read a setting while the Digitakt was still gliding to it, which made WARM jitter
  as COMP turned, let WARM wrap from 0 to 127, and threw press + turn and FUNC + turn off their steps. It
  now waits for each edit to arrive exactly.


## 0.3 (2026-11-13)

- **GESTALT's own wave tables.** All 512 are new, made from simple maths by `tools/make_tables.py`: 32
  families of 16, each from mild to wild, 00–FF musical (drive, folds, clipping, stairs, harmonics…) and
  00.–FF. broken (bit masks, random curves, holes, noise…). None of WMD's tables are used.
- Packed, the tables take 74 KB (was 85 KB).
- Patterns saved with a table number keep it, but that number now plays the new table.

## 0.2 (2026-11-07)

- RATIO: 8:1 in place of 6:1 (AUTO, 2:1, 3:1, 4:1, 8:1, 10:1, 20:1, LIMIT). Kits saved at 6:1 come back
  at 8:1.

## 0.1 (2026-11-07)

- First version: GESTALT for Digitone 4.5's chain (RADS in stereo into PUMP) on the Digitakt mk1, OS 1.53
  and 1.54, in place of the stock compressor, as PUMP for Digitakt was.
- Settings in the stock compressor's eight parameters, TABLE and SRR in their fractions; kits saved under
  PUMP for Digitakt keep its compressor settings.
- The 512 tables packed to fit the Digitakt's 256 KB for mods, unpacked into a buffer as TABLE asks.
- RATIO in PUMP for Digitakt's eight steps; the page, snaps, drop-downs, copy / paste / clear and views as
  on the Digitone.
