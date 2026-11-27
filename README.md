# GESTALT for Digitakt

A master effect chain for the **Elektron Digitakt mk1** (OS 1.53 and 1.54), as an
[elekloader](https://github.com/irpina/elekloader) mod (id `gestalt-dt`, version 1.0): Geiger Counter-style
wave table destruction (**RADS**, in stereo) into an SP-303 Vinyl Sim-style levelling compressor (**PUMP**),
on everything the Digitakt plays, each on its own master page. One package: the two always run in that
order. It takes the place of the Digitakt's stock
compressor: its page, its eight parameters for its settings, and its time in the audio render. It is on
every output: main outs, headphones and USB.

**This is the Digitakt mk1 version.** By Robbie. GPL-2.0-or-later.

![RADS and PUMP, GESTALT's two master pages](docs/gestalt-pages.png)

For the **Digitone mk1**, use [GESTALT for Digitone](https://github.com/ClaidArremer/digitone-gestalt): the
files here do not run on a Digitone, and the Digitone's do not run on a Digitakt. GESTALT replaces
[PUMP for Digitakt](https://github.com/ClaidArremer/digitakt-pump) and GESTALT 0.x: use only one of them.
Kits saved under either load (see [Settings from earlier versions](#settings-from-earlier-versions)).

> Unofficial and unsupported. Elektron, Digitakt and Digitone are trademarks of Elektron Music
> Machines; WMD and Geiger Counter are WMD's. Nothing here is affiliated with or endorsed by them.

## What you need

- A Digitakt mk1 on OS 1.53 or 1.54, and the stock OS file for it.
- elekloader with core 4.1 for the Digitakt (`elemods/core-4.1-os1.54.elemod` or the 1.53 one).

## Install

Add `elemods/gestalt-dt-1.0-os1.54.elemod` (or `gestalt-dt-1.0-os1.53.elemod` for 1.53) in the elekloader
app together with core 4.1, build, and send the firmware to the Digitakt. Leave PUMP for Digitakt out.

## The pages

**FUNC + LFO** opens the master pages: **RADS** first (1/4), where the stock compressor was; FUNC + LFO
again for **PUMP** (2/4), in the order the sound goes through them, then the stock Internal and External
Mixer pages. Both pages look alike: a
little oscilloscope screen on top, and four controls under it,
the name above and the value below. The top knobs (A–D) and the bottom knobs (E–H) both turn them, from
the left: use whichever row is handier.

The screens are drawn as green-screen oscilloscopes (the Digitakt's display is one colour, so it's the
shape: a bulging glass, a scope's dotted grid and a thick trace). The signal goes through RADS first,
then PUMP.

Settings are saved with the project, in each pattern's kit, as the stock compressor's were (or globally,
with SETTINGS > GLOBAL FX/MIX's compressor set to global).

### RADS (1/4)

| Knob | Name | What it does |
|---|---|---|
| A | TABLE | OFF, then the wave table: 512, in 32 families of 16 (see [The tables](#the-tables)). Each change crossfades (about 14 ms). OFF takes RADS out of the chain |
| B | DRIVE | The level into RADS's 8-bit converter, −12 to +51.5 dB (0 dB to start). RADS evens its output back to the dry level |
| C | SRR | Sample rate reduction: 200 Hz up to 48 kHz (OFF) |
| D | MIX | RADS's dry / wet, OFF to 100 %, before PUMP |

The screen shows the wave table's curve, or OFF.

### PUMP (2/4)

| Knob | Name | What it does |
|---|---|---|
| A | COMP | OFF, then how much: threshold, ratio and make-up gain together, so the level stays about the same as it squashes harder. 80 to start |
| B | REL | Release, more is slower: PUMP (fast, breathing) through GLUE to LEVEL (slow, smooth) |
| C | WARM | OFF, then a soft tape-style saturation after the compressor, more as it goes up |
| D | OUT | The chain's output level before the limiter: −32 to +6 dB. Works with COMP OFF too |

Fixed: a fast attack, the ratio set by COMP, and no dry/wet mix (PUMP is always fully in).

The screen shows the last 3 seconds of gain reduction as a scrolling trace: along the top, nothing is
being squashed; the further it dips, the harder PUMP is working (the bottom is 24 dB). OFF with COMP
OFF.

### On both pages

- **Press a knob and turn**: big steps. TABLE 16 tables at a time; OUT 3 dB at a time (−3, 0, +3, +6);
  the others to the next multiple of 8 (79 → 80 → 88).
- **FUNC + turn** snaps: TABLE 16 tables; DRIVE −12, −6, 0, +6, +12, +24, +36, +48 dB; SRR 1k, 2k, 4k,
  8k, 12k, 16k, 24k, OFF; MIX OFF, 25, 50, 75, 100 %; COMP OFF, 32, 64, 80, 96, 127; REL 0, 32, 64, 96,
  127; WARM OFF, 32, 64, 96, 127; OUT −24, −12, −6, −3, 0, +3, +6 dB.
- **FUNC + REC / STOP / PLAY** copies, pastes or clears the page's own settings (PUMP's or RADS's; clear:
  the starting values), with a drop-down saying so. The stock CLEAR (FUNC + held LFO + PLAY) clears them
  too.
- Every change shows the stock drop-down message, e.g. *Release=GLUE 64*, *Drive=+6dB*, *Out=-0.5dB* (the
  cells round OUT to whole dB).
- **SETTINGS > GLOBAL FX/MIX > FX ANIMATION**: untick it for still pages.
- Starting values: COMP 80, REL 64, WARM OFF, OUT 0 dB; TABLE OFF, DRIVE 0 dB, SRR OFF,
  MIX 100 %.

## How the settings are kept

The stock compressor's eight parameters (THR, ATK, REL, MUP, RAT, SCS, SCF, MIX) hold the eight settings
(RAT is kept at AUTO).
They are 8.8 fixed-point words that the firmware stores as they are (its edit only clamps them to each
parameter's range), so the fractions carry extra: COMP and WARM share THR (COMP × 128 + WARM); TABLE is in
ATK (63 a table), with 31 over marking the kit as this version's; SRR is in SCS (2.0 and up, GESTALT's
mark). The render hands the page a smoothed copy of the words that glides to each new value, so the page
reads them only once they have stood still, and works its edits out from its own copy of the kit.

### Settings from earlier versions

- **GESTALT 0.x** kits load as they were, with WARM OFF and the ratio on AUTO.
- **PUMP for Digitakt 1.x** kits keep CMP, REL, OUT and WRM (as WARM; PUMP off: COMP OFF), with the ratio on
  AUTO; RADS starts OFF.
- The first edit on either page writes the kit in this version's layout.

## The tables

RADS's 512 wave tables are its own, GESTALT's, worked out from simple maths in `tools/make_tables.py` (random
families use fixed seeds, so every build is the same). They come in 32 families of 16, each running from mild
to wild, so press-and-turn or FUNC + turn on TABLE (16 at a time) jumps a family. 00–FF lean musical,
00.–FF. lean broken.

| Tables | Family | |
|---|---|---|
| 00–0F | WARM | a soft drive, harder each step |
| 10–1F | SINE FOLD | more folds each step |
| 20–2F | TRI FOLD | the same with straight edges |
| 30–3F | LOPSIDED | even harmonics growing |
| 40–4F | CLIP | hard clipping, rising drive |
| 50–5F | STAIRS | fewer levels each step, 32 down to 1 |
| 60–6F | HARMONICS | the 2nd to the 17th harmonic over the line |
| 70–7F | WRAP | overdriven and wrapped round |
| 80–8F | RECTIFY | from the line to full-wave |
| 90–9F | CROSSOVER | a dead zone round the middle, widening |
| A0–AF | RIPPLE | a sine riding on the line |
| B0–BF | EXPAND | from an expander, through the line, to a compressor |
| C0–CF | DOUBLE FOLD | a sine of a sine |
| D0–DF | PULSE | a comparator with more edges each step |
| E0–EF | BELLS | stacked partials |
| F0–FF | CHIRP | folds that speed up away from the middle |
| 00.–0F. | XOR | bits flipped, more each step |
| 10.–1F. | AND | low bits dropped in uneven patterns |
| 20.–2F. | GRAY | Gray code, blended in |
| 30.–3F. | BIT REVERSE | the low bits reversed, more each step |
| 40.–4F. | DRIFT | smooth random curves round the line |
| 50.–5F. | JUMBLE | random steps, fewer and bigger |
| 60.–6F. | SHATTER | the line with random spikes |
| 70.–7F. | HOLES | bands of silence cut out of a soft drive |
| 80.–8F. | SKEW WRAP | wraps with a sliding fold point |
| 90.–9F. | ARCHES | chains of parabolas |
| A0.–AF. | INTERLEAVE | odd and even values pulled apart |
| B0.–BF. | SINC | a ringing curve, tighter each step |
| C0.–CF. | PARTIALS | a few sines with random phases |
| D0.–DF. | FRACTAL | a triangle fold folded again |
| E0.–EF. | LEAN | stairs that lean |
| F0.–FF. | NOISE | noise fading into a clean sine fold |

RADS was first inspired by WMD's Geiger Counter, but it uses none of WMD's tables.

## Memory and CPU

The Digitakt's mods share 256 KB of RAM. The 512 tables would take 128 KB as they are, so they are packed
(`tools/pack_tables.py`: each table's steps in a Huffman code, 74 KB) and the table TABLE asks for is
unpacked, on the UI side, into a small buffer. The mod takes about 99 KB; the usual build (DIGISEQ, GLIDE,
DH-101, Digi Mono, digihealth, LOST LVLS splash, Direct Jump) leaves about 6.5 KB free.

Both sample loops are in assembly (`src/radsloop.s`, `src/pumploop.s`), checked bit for bit against the C.
Counted per 32-frame block (1,500 a second): about 5,100 instructions with both on, the same as GESTALT;
about 2,100 with PUMP alone and 3,100 with RADS alone. WARM adds about 1,300 while it's on (it runs in C,
with OUT gliding across each block so it never clicks). Each half costs nothing while off. The stock
compressor no longer runs.

## Building

```
python -m elekloader.sdk.build . --stock Digitakt_OS1.54.syx
```

`test/dt_host.c` runs the chain on a computer with the sanitizers (WARM included); `test/unpack_test.c`
checks every packed table against the original. `tools/make_tables.py` makes the tables (and rewrites them
in `src/rads_data.h`); `tools/pack_tables.py` then packs them into `src/rads_pack.h`.

## Credits and licence

GPL-2.0-or-later. The SETTINGS row (`src/pumpdtset.s`) is adapted from irpina's digihealth
(GPL-2.0-or-later). Everything else is new.
