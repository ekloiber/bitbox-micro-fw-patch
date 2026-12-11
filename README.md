# Bitbox Micro: Gate Record

This fork of
[modularpatcher/bitbox-micro-fw-patch](https://github.com/modularpatcher/bitbox-micro-fw-patch)
turns the Bitbox Micro's input jacks into a looper's foot switches. A gate can
record into a pad, clear it, or do both, with no MIDI controller needed. It can
also put the stock compressor's controls on the Settings screen.

It is unofficial. Nobody at 1010music, or at the original project, wrote or
endorsed this fork's feature, so do not ask either of them for support.

## What It Adds

Three rows at the end of the Settings screen (press TOOLS). Each one is OFF,
or one of the input jacks IN 1 to IN 8.

| Row | What a gate on the chosen jack does |
|---|---|
| **Gate Rec** | Records into the selected pad, if it is empty. A second gate ends the take. |
| **Gate Clr** | Clears the selected pad. The WAV file stays on the card. |
| **Gate Loop** | Clears the selected pad and records into it. One gate records an empty pad, replaces a loaded one with a new take, or ends the take in progress. |

These gates do exactly what MIDI Rec's action notes do (103 record, 104 clear),
so the manual's MIDI Triggered Recording section describes the behaviour. The
pad's own record settings apply: Rec Input, Rec Quant, Length and RecToPlay.
MIDI Rec does not need to be on.

A jack you assign to a row stops triggering its own pad. Every other jack works
exactly as stock. The settings are saved, so they survive power cycles.

## The Compressor, by Menu

`--comp-menu` adds the stock compressor's controls to the Settings screen, right
under the Compressor row, in
real units: **C Thresh** (dB), **C Ratio** (N:1), **C Attack** and **C Release**
(ms), **C Gain** (makeup, dB), **Limiter** (on/off) and **Lim Release** (ms).
Stock's own Compressor row switches it on and off. Inside, the compressor is
reworked to behave like a typical one: it holds its reduction while the signal
is over the threshold, and the limiter after it can be shortened or switched
off. No compressor types and no MIDI. See
[The Compressor, by Menu](SETTINGS.md#the-compressor-by-menu). Not yet tried on
a module.

## Using It as a Looper

1. On the Input screen, set inputs 1 and 2 to AUDIO and connect your source.
   Leave the jack you will gate on in Gate mode, the default.
2. Set **Gate Loop** to that jack.
3. Select an empty pad on the Pads screen and open its record page. Set Rec
   Input to In 1/2, Rec Quant to 1 bar and RecToPlay to ON. Set Length to a
   number of bars, or to Custom to end each take with a gate.
4. Send a gate to record. Send another to replace the loop with a new take.

**Format the card exFAT.** On a FAT32 card, long takes can lose audio while
they record: in testing, 8-bar takes at 130 BPM came out up to 3.9 seconds
short and jumped where audio was missing. The same card formatted exFAT, with
a 128 KB allocation unit, recorded every take to within a few milliseconds.
Keep SD Mode on High Speed; Compatible made it worse. See
[Recording to the Card](SETTINGS.md#recording-to-the-card).

If a loop still rushes or stutters, set the recorded pad's **Sync** to
**None** (the pad's Pos page). See
[Clean Loops with a Custom Length](SETTINGS.md#clean-loops-with-a-custom-length).

## Slicer Pads: Loop Mode and Loop Len on a CV

Built with `--slice-loop`. Both work only on Slicer pads with PlayThru off.

| Control | What it does |
|---|---|
| **Loop Mode** on a CV | Assign EXT 1-8 to Loop Mode. While the CV is at 2.5 V or more, the current slice loops; when it drops, the slice plays out and the pad's own Loop Mode applies again. |
| **Loop Len** | A new row on the Slicer page, after Slice Seq: how much of each slice plays, from its start, 1-100 % (default 100 %). Saved with the preset. |
| **Loop Len** on a CV | Assign EXT 1-8 with Amount +100 %: 0 V leaves the length as set, 5 V takes it down to 1 %. |
| **Loop Hold** | A new on/off row right under Loop Mode (default OFF), saved with the preset. ON: while a slice loops it ignores new triggers, gate releases and slice changes, and keeps its slice until Loop Mode goes off. EXT 1-8 at 2.5 V or more holds, as Loop Mode does. A held loop keeps the envelope its trigger started, so keep Sustain up. |
| **Reverse** | A new on/off row after Loop Len: plays each slice from its end back to its start. Saved with the preset; EXT 1-8 at 2.5 V or more reverses, held. Not with PlayThru yet. |

Changes land at the next restart of the slice, so they stay in time. Use
Loop Mode and Loop Len together for rolls and stutters that open and close
from a CV. Set the jack to CV on the Input screen first. The Amount box
does nothing for Loop Mode. Only EXT sources reach these two targets.

**Sustain on a CV** (same builds): Sustain is a modulation target on Sample
and Clip/Slicer pads, from EXT 1-8, VEL, LFO, PTCH, MODW, MVOL or MPAN.
Sustain = your setting + source x Amount, within 0-100 %; with Amount
+100 %, +5 V adds 100 % and -5 V takes 100 % away. It follows the source
during a held note. The inputs take -5 V to +5 V.

**Reverb Size** (same builds): a **Size** row on the FX screen, after Decay,
25 % to 160 %, saved with the preset. The reverb is Dattorro's plate, whose
delay lines were laid out for 29.8 kHz; the Micro runs them unscaled at 48 kHz,
so stock (100 %) is about 62 % of the plate's design size, and 160 % is the
size it was designed at. Turning Size glides the lines to the new length, so
it sweeps (with a pitch bend in the tail) rather than clicking. The reverb's
buffers grow by 16 KB to make room for 160 %. Size is a modulation target
(right arrow on its row): Size = the row + source x Amount, within 25-160 %;
with Amount +100 %, +5 V adds the whole range. The glide smooths fast CV.

**Delay Beat Sync on a CV** (same builds): the delay's **Beat Sync** row is a
modulation target (right arrow on it, on the FX screen). While a source is high
(value x Amount at 0.5 or more: 2.5 V at Amount +100 %) it flips the row: with
the row OFF a gate turns sync on, with the row ON it turns sync off, for
free-time throws from a synced delay. The delay re-times the moment it flips,
as it does when you change the row by hand.

**Sends on a CV** (same builds): Delay Send and Reverb Send (stock's FX1 and
FX2 Send, renamed; presets still save them as `fx1send` and `fx2send`) get
their own rows on each pad's Main page, after Pan (Sample, Granular,
Multisample, Clip and Slicer pads; stock firmware keeps them off the screen).
They are saved with the preset as before, and are modulation targets from
the same sources: select the row and push the right arrow.
Send = your setting + source x Amount, within 0-100 %, worked out every audio
block. VEL and LFO follow the voice that is playing (on a Sample pad, the
note that started last). With no source assigned the send is stock.

## Building It

You need a Bitbox Micro on firmware 2.3.4, Python 3, a microSD card, and
`MICRO234.zip` from [1010music's downloads page](https://1010music.com/downloads).
Unzip it to get `MICRO.BIN`, then:

```
git clone https://github.com/ekloiber/bitbox-micro-fw-patch.git
cd bitbox-micro-fw-patch
mkdir patched
python3 patch_micro.py MICRO.BIN patched/MICRO.BIN --gate-only
```

On Windows, use `python` instead of `python3`. Copy `patched/MICRO.BIN` to the
root of the card, hold the white right-arrow button and power on. Let go when
it says Erasing.

The builds:

| Flag | What you get | Splash | Fingerprint begins | Tested |
|---|---|---|---|---|
| `--gate-only` | Stock 2.3.4 plus the three rows, nothing else. The rows follow SD Mode on Settings page 2. | `2.3.4-gr3` | `e187b8dc` | Yes, on a module |
| `--gate-only --slice-loop` | Stock 2.3.4 plus the three Gate rows, the Slicer controls, Sustain and send targets, the Delay/Reverb Send rows, the reverb's Size (a modulation target too) and Beat Sync on a CV. | `2.3.4-gs16` | `fbbd8ab1` | Up to gs10; gs11-16 not yet |
| `--gate-only --slice-loop --comp-menu` | All of the above plus the compressor rows under Compressor, the limiter rows and the reworked compressor. | `2.3.4-x19` | `629b9023` | Not yet |
| `--gate-rec` | The original project's full 2.3.10 patch plus the three rows, after Theme on page 3. | `2.3.10-gr3` | `804ba422` | Not yet |
| `--comp-menu` | Stock 2.3.4 plus the compressor and limiter rows under Compressor, and the reworked compressor. | `2.3.4-cm4` | `8f4762fe` | Not yet |
| `--gate-only --comp-menu` | Stock 2.3.4 plus the gate rows and the compressor rows. | `2.3.4-gc4` | `5cb444ca` | Not yet |

Start with `--gate-only`. With no flag, the script builds the original
project's 2.3.10-mod unchanged; its features are documented in the guide pages
in this folder and at the
[original project](https://github.com/modularpatcher/bitbox-micro-fw-patch).

Keep your stock `MICRO.BIN` safe: flashing it is how you go back.

## How It Works, Briefly

The script edits your own copy of stock 2.3.4 and refuses any other file. It
adds the new code to the end of the image and points a few existing
instructions at it. Nothing in the original is removed. A gate on an assigned
jack sends the same internal event that MIDI Rec's action notes send, so the
firmware's own record and clear code does the work.

[Settings](SETTINGS.md#gate-rec-and-gate-clr) has the details and the
hardware test results. [Changelog](CHANGELOG.md) lists each version.

## Rules

- **Never pass a patched image on.** This repository contains no 1010music
  firmware, stock or patched, and must not. Send people here to build their
  own.
- **Assume it affects your warranty.** Flash stock firmware back before you
  send a unit for service.
- **Support:** ask in this fork's GitHub Issues, not upstream and not with
  1010music.

## Licence and Credit

Built on [modularpatcher/bitbox-micro-fw-patch](https://github.com/modularpatcher/bitbox-micro-fw-patch),
which did the groundwork: the patcher, its safety checks, and the Settings
mechanism these rows use. The patcher and this guide are MIT-licensed. See
[LICENSE](LICENSE), which also covers the Airwindows effects in the full build.
The firmware is 1010music's, and no permission over it is granted. Bitbox Micro
is a product of 1010music LLC, named only to say what hardware this runs on.

AI was used to read the firmware and write the patch. Every behaviour listed
as tested was confirmed by hand on a module.
