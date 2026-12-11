# Changelog

Changes to the Bitbox Micro firmware patch, newest first. Each entry describes
something you would notice: what the module does differently once it is
flashed, what the patcher does differently to your files, or what changed in
the guide you are reading. None of them covers how any of it is built.

## 2.3.4-gs16 / x19 / c19 (fork, --slice-loop) — December 2026

- New: the delay's **Beat Sync** is a modulation target, in flip mode. While
  a source is at 2.5 V or more (value x Amount at 0.5), Beat Sync is the
  opposite of its row: OFF becomes synced, ON becomes free time. The delay
  re-times at the next block, using stock's own re-timing.
- Not yet tried on a module.

## 2.3.4-gs15 / x18 / c18 (fork, --slice-loop) — November 2026

- New: the reverb's **Size** is a modulation target. Push the right arrow on
  its row on the FX screen. Size = the row + source x Amount, within
  25-160 %; with Amount +100 %, +5 V adds the whole range (135 points) and
  -5 V takes it away. Changes glide as before, so fast CV is smoothed and
  moving Size bends the tail's pitch.
- Not yet tried on a module.

## 2.3.4-gs14 / x17 / c17 (fork, --slice-loop) — November 2026

- New: **Size** on the FX screen, after Decay: 25-160 % of the reverb's
  room, saved with the preset (`revsize`). 100 % is stock. The plate's twelve
  delay lines are scaled together and glide to a new size a block at a time.
  Its short lines' buffers double (+16 KB) so it can reach 160 %, the size
  Dattorro designed it at; the output taps stay where stock has them.
- Not yet tried on a module.

## 2.3.4-x16 / c16 / cm4 / gc4 (fork, --comp-menu) — November 2026

- **Lim Release** goes down to 1 ms (it stopped at 10 ms). Very short
  releases distort low notes, like a soft clipper.
- Not yet tried on a module.

## 2.3.4-x15 / c15 / cm3 / gc3 (fork, --comp-menu) — November 2026

- Fixed: **Lim Release** could not be adjusted. It now has C Release's range,
  0 to 1000 ms (below 10 ms acts as 10 ms), which the Settings knob handles.
- Not yet tried on a module.

## 2.3.4-x14 / c14 / cm2 / gc2 (fork, --comp-menu) — November 2026

- New: **Limiter** (On/Off) and **Lim Release** rows after
  C Gain. Stock's limiter after the makeup gain was always on with a fixed
  750 ms release, which ducked the whole mix after every peak over 0 dBFS.
- Changed: the compressor now behaves like a typical one. It holds its
  reduction while the signal stays over the threshold (stock released as soon
  as the attack ended), Attack and Release are smoothing times, and it reacts
  to peaks every 8 samples instead of a 128-sample RMS once a block. A slow
  attack now brings transients forward.
- Not yet tried on a module.

## 2.3.4-xs13 / 2.3.4-cs13 (fork, --comp-menu with --slice-loop) — November 2026

- `--comp-menu` now goes with `--slice-loop`, so one image has the gate rows,
  the Slicer and send features and the compressor's controls: `2.3.4-xs13`
  (with `--gate-only` too) or `2.3.4-cs13`.
- The compressor's five rows (C Thresh, C Ratio, C Attack, C Release, C Gain)
  now sit right under stock's Compressor row on the Settings screen. The rows
  after it move down. This applies to `2.3.4-cm1` and `2.3.4-gc1` too.
- Not yet tried on a module.

## 2.3.4-gs13 (fork, test build) — November 2026

- The send rows are renamed **Delay Send** and **Reverb Send** (they were FX1
  Send and FX2 Send), on the Main page and in the modulation screens. Presets
  are unaffected: they still save `fx1send` and `fx2send`.
- Not yet tried on a module.

## 2.3.4-gs12 (fork, test build) — November 2026

- New: **FX1 Send and FX2 Send rows on the Main page** (after Pan) of Sample,
  Granular, Multisample, Clip and Slicer pads. Stock firmware stores and saves
  each pad's sends but has no row for them, so gs11's modulation could not be
  reached. Select a row and push the right arrow to modulate it.
- Not yet tried on a module.

## 2.3.4-gs11 (fork, test build) — November 2026

- New: **FX1 Send and FX2 Send are modulation targets** on Sample and
  Clip/Slicer pads (delay and reverb), from EXT 1-8, VEL, LFO, PTCH, MODW,
  MVOL or MPAN. Send = the pad's setting + source x Amount, within 0-100 %,
  as Sustain does; with Amount +100 %, +5 V adds the whole send.
- Not yet tried on a module.

## 2.3.4-gs10 (fork, test build) — November 2026

- New: **Loop Hold is a modulation target**, like Loop Mode. Assign EXT 1-8 to
  it: while the CV is at 2.5 V or more the loop is held, as if Loop Hold were
  ON; below that the row's own setting decides. The Amount box is ignored.
- Loop Hold (gs9) confirmed on a module. A held loop keeps the envelope its
  trigger started, so with a low Sustain it fades after the first pass:
  triggers during a hold are ignored and do not restart it.
- The diagnostic builds (SL_DIAG) are gone.
- Not yet tried on a module.

## 2.3.4-gs9 (fork, test build) — November 2026

- Fixed: with Loop Hold ON, a new trigger during a held loop silenced the pad
  until Loop Hold was turned off. The trigger is now ignored completely, so
  the held slice keeps looping.
- Not yet tried on a module.

## 2.3.4-gs8 (fork, test build) — November 2026

- New, only with `--slice-loop`: a pad with its own **MIDI In** channel
  ignores the MIDI Pads channel. Its Pad Note, and its default note (C2-G2),
  no longer trigger or release it from another channel; it plays only from
  its own MIDI In channel. Pads with MIDI In set to None behave as stock. If a
  pad's MIDI In is the MIDI Pads channel, it still answers to its Pad Note.
- Not yet tried on a module.

## 2.3.4-gs7 (fork, test build) — November 2026

- Loop Hold is now a setting: a **Loop Hold** row (ON/OFF, default OFF) right
  under Loop Mode on the Slicer page, saved with the preset. ON holds a
  looping slice until Loop Mode turns off, as gs6 always did; OFF loops as
  stock, so a new trigger or slice change still takes over.
- Not yet tried on a module.

## 2.3.4-gs6 (fork, test build) — November 2026

- Changed, only with `--slice-loop`: a looping slice is **held until Loop
  Mode turns off**. While a Slicer pad (PlayThru off) loops, it ignores new
  notes and gates, and gate releases, and keeps the same slice even if Slice,
  its CV or Slice Seq would pick another. When Loop Mode (its setting, or its
  CV) goes off, the slice plays to its end and stops; the next trigger then
  works as normal.
- In Gate launch mode a loop no longer ends when the gate falls: only Loop
  Mode ends it.
- Not yet tried on a module.

## 2.3.4-gs5 (fork, test build) — November 2026

- Fixed: Sustain ignored EXT 1-8 in gs4 (LFO and the other internal sources
  worked). A slot set to an EXT source was cleared again straight after.
- Confirmed on a module: Sustain from EXT and from LFO, on Sample and Slicer
  pads, and Loop Len's 0-5 V fix.

## 2.3.4-gs4 (fork, test build) — November 2026

- New, only with `--slice-loop`: **Sustain is a modulation target** on Sample
  and Clip/Slicer pads, from any source: EXT 1-8, VEL, LFO, PTCH, MODW, MVOL
  and MPAN. Sustain = your setting + source x Amount, kept within 0-100 %.
  With Amount +100 %, +5 V adds 100 % and -5 V takes 100 % away. It follows
  the source live, during a held note.
- Fixed: Loop Len reached its full Amount at 2.5 V, not 5 V. 0-5 V now spans
  the whole Amount, as intended.
- Not yet tried on a module.

## 2.3.4-gs3 (fork, test build) — November 2026

- New, only with `--slice-loop`: **Reverse** on the Slicer page, after Loop
  Len. ON plays each slice from its end back to its start. Saved with the
  preset, and a modulation target: EXT 1-8 at 2.5 V or more reverses, held,
  like Loop Mode. Taken at each start or restart of a slice. Works with Loop
  Len (the shortened slice plays backwards) and Loop Mode.
- Not with PlayThru yet: a PlayThru pad plays forwards as before.
- A test build: the card is read ahead forwards only, so a slice that has not
  played yet may drop out when reversed. Not yet tried on a module.

## 2.3.4-gs2 (fork, experimental) — November 2026

- New, only with `--slice-loop`: **Loop Len** on the Slicer page, after Slice
  Seq. It sets how much of each slice plays, from its start: 1 to 100 %,
  default 100 %, saved with the preset. Each restart of a looping slice plays
  that length, so short settings give rolls and stutters.
- Loop Len is a modulation target. Assign EXT 1-8 with Amount +100 %: 0 V
  leaves the length as set, 5 V takes it down to 1 % (2.5 V until gs4). A change lands at the
  next restart. Slicer with PlayThru is unchanged.
- Loop Mode on a CV (gs1) is unchanged. Confirmed on a module in Trigger and
  Gate launch modes.
- Confirmed on a module: Loop Len by hand and by CV, with Sync on and off,
  saved with the preset, and together with Loop Mode on a CV.

## 2.3.4-gs1 (fork, experimental) — November 2026

- New, only with `--slice-loop`: Loop Mode on a Slicer pad takes a CV. Assign
  EXT 1-8 to Loop Mode as you would any other target. While that CV is at
  2.5 V or more, the current slice loops; when it drops, the slice plays out
  and the pad's own Loop Mode setting applies again. The Amount box is
  ignored. Slicer with PlayThru, and Clip pads, are unchanged.
- 2.3.4-gs0 was a probe: Loop Mode got its modulation boxes, but a CV did
  nothing.
- Confirmed on a module, in Trigger and Gate launch modes.
## 2.3.4-cm1 / 2.3.4-gc1 (fork, --comp-menu) — November 2026

- New: `--comp-menu` puts the stock compressor's Threshold, Ratio, Attack,
  Release and Gain on the Settings screen, in dB, N:1 and ms. Stock only: no
  compressor types and no MIDI. See
  [Settings](SETTINGS.md#the-compressor-by-menu).
- With `--gate-only` as well, one image has both features (`2.3.4-gc1`).
- Every other build is unchanged, byte for byte.
- Not yet confirmed on a module.

## Guide update (fork) — November 2026

- New: [Recording to the Card](SETTINGS.md#recording-to-the-card). Format the
  card exFAT: on FAT32, long takes can lose seconds of audio while recording,
  which sounds like stutter or drift. Stock 2.3.4 does this too. No firmware
  change.

## 2.3.10-gr3 / 2.3.4-gr3 (fork) — October 2026

- New: Gate Loop, a third row. One gate clears the selected pad and then
  records into it: an empty pad records, a loaded pad is replaced by a new
  take, and a gate during a take ends it. See
  [Settings](SETTINGS.md#gate-rec-and-gate-clr). Confirmed on a module with
  `--gate-only`, with fixed and Custom lengths.
- Gate Rec and Gate Clr are unchanged.
- Guide: a take with a Custom length can rush towards its end on playback.
  Set the pad's Sync to None for a clean loop. See
  [Clean Loops with a Custom Length](SETTINGS.md#clean-loops-with-a-custom-length).

## 2.3.10-gr2 / 2.3.4-gr2 (fork) — October 2026

- Fixed: with gr1 flashed, gates on any input stopped triggering their pads,
  even with Gate Rec and Gate Clr OFF. gr2 leaves every other gate exactly as
  stock.
- New `--gate-only`: stock 2.3.4 with Gate Rec and Gate Clr added and none of
  the patch's other changes, for testing the gate controls on their own. Its
  rows sit on Settings page 2, after SD Mode. Splash: `2.3.4-gr2`.
- `--gate-rec` adds the same rows to the full 2.3.10 set, on page 3 beside
  Theme. Splash: `2.3.10-gr2`.
- Confirmed on a module with `--gate-only`: record, stop, clear and re-record
  from gates all work, with MIDI Rec OFF. `--gate-rec` not yet tried.

## 2.3.10-gr1 (fork, --gate-rec) — October 2026

- New in this fork, and only with `--gate-rec`: Gate Rec and Gate Clr on the
  Settings screen. A gate on the chosen jack records into, or clears, the
  selected pad, as MIDI Rec's notes 103 and 104 do. See
  [Settings](SETTINGS.md#gate-rec-and-gate-clr).
- Builds without `--gate-rec` are unchanged: same image, same fingerprint as
  2.3.10-mod.

## 2.3.10-mod — October 2026

- Loops that really follow your tempo, 24 Live Flip modes to re-cut a loop live, and
  turntablist skills.
- Clip modes lock a Clip pad's loop to the clock:
  - Vinyl speeds up and slows down like a turntable, so the pitch rises and
    falls with the tempo.
  - Jungle stretches like an early-'90s sampler, in a Modern or Old Skool
    flavour.
  - Key Lock stretches smoothly with no skips, keeping transients intact.
  - Manual sets a pad's own tempo, off the clock, for slow junglist stretches.
  - In Jungle and Key Lock the pitch is free: sequence notes into the pad and
    the loop plays them, in time.
- Live Flip modes: 24 ways to re-cut a loop live from one encoder, always in time:
  repeats, reshuffles, chops, reverse swells and harmonies. The chops find
  where the sound changes, so vocals and chords work as well as breaks.
- Hold buttons: Pull Up, Power Down, Brake, Baby Scratch, Roll, Pitch Roll
  and Freeze. Let go and the loop drops back in time.
- Three Airwindows compressors beside the stock one: Logical4, VariMu and
  Thunder. Auto makeup gain is improved, with a new Hot setting.
- Themes: pick one of five, or roll your own in the theme maker, which shows
  how readable each colour is.
- The Character chain and compressor settings survive a power-off.
- Preset BPM runs from 1 to 255, up from 40 to 250.
- Lighter on the CPU, same sound.
- Everything from 2.3.9-mod is unchanged and still there.

## 2.3.9-mod — October 2026

- Sixteen Airwindows effects on the master bus, and a pop-up that shows what
  every CC in the patch just did.
- The Character chain: four effect slots across the whole mix, each with an
  Amount, a Tone and four effects. Ports of Chris Johnson's Airwindows
  plugins, described in depth on
  [the Airwindows site](https://www.airwindows.com/).
  - Destruction, lo-fi and breakage: Pockey2, DeRez3, Ring Mod, Fracture2.
  - Overdrive, warm tube to dirty harmonics: Tube2, Drive, Mackity, Huge.
  - Colour, consoles, tape and a transformer: Channel9, IronOxide5, ToTape8,
    Coils2.
  - Saturation, smooth weight and density: PurestDrive, Spiral2, Density3,
    Mojo.
- Pop-ups: every patch CC shows what it changed, in real units. The clock gets
  them too.
- A CPU bar along the bottom of the screen, and a new OSD row that picks the
  pop-ups, the bar, both or neither.
- Preset BPM: set a preset's tempo on the module and save it with the preset.
  With Clk Loss on HOLD, it also captures a clock's tempo.
- Auto makeup for the compressor on CC 46, so the peaks stay level as you
  compress harder.
- Keep CCs, a Settings row that puts your per-pad CCs back after a preset load.
- Fixed: MIDI notes could change compressor, EQ or delay settings.
- Fixed in the guide: the EQ comes before the compressor, not after it.
- Everything from 2.3.8-mod is unchanged and still there.

## 2.3.8-mod — October 2026

- Three new rows on the module's own Settings screen, the first additions that
  are not on a CC.
- Flip UI turns the screen, touch, buttons and knobs over together, for a
  module mounted upside down.
- Clk Loss keeps the last tempo when the clock drops out, instead of falling
  back to 120. Beat-synced delays and LFOs stay where they were, through preset
  changes, until a clock returns.
- ProgChange gains NEW ONLY, which ignores a Program Change for the preset
  already loaded. A sequencer that resends the same request every pattern no
  longer reloads the preset and swallows its first notes.
- All three are on page 2 of TOOLS, Settings, and the module saves them with its
  own settings. A new settings page in the guide covers each one.
- Everything from 2.3.7-mod is unchanged and still there.

## 2.3.7-mod — September 2026

- A master EQ and filter, which the module has never had. Ten algorithms: a DJ filter, a dual
  cut, a band pass, a three-band mixer EQ, tone and filter together, a tilt, a
  notch, a peak, a phaser, and a formant filter.
- The installation and user guide has been completely redeveloped, hopefully
  making it easier to take in, and easier to reach just the part you need.
- Every control is neutral at its centre in every mode, so three centred knobs
  is an EQ doing nothing at all, and the mode dial can be swept without hearing
  it.
- Sixteen of the encoder pushes do something. A kill takes a range out of the
  mix, an open lets a band stop acting, a slam forces a control to its maximum.
  All of them momentary, and letting go hands back the knob's own position
  without a jump.
- A master bypass on CC 57 takes the whole thing out, and puts it back.
- Nine CCs, 50 to 57 and 59, on MIDI channel 1 beside the compressor.
- Everything from 2.3.6-mod is unchanged and still there.

## 2.3.6-mod — September 2026

- The module's master bus compressor is now reachable over MIDI. All five
  parameters that were previously fixed and invisible are on the table:
  Threshold, Ratio, Attack, Release and Makeup gain.
- It arrives configured as a glue compressor, close to a classic SSL-style bus
  compressor recipe — 2:1 ratio, a slow 30 ms attack, a 300 ms release — ready
  to use with no setup, and adjustable from there.
- The compressor answers on MIDI channel 1 only, on CC 40 through 45: the five
  parameters, plus on/off on CC 40. The rest of the patch is per-pad, on each
  pad's own channel. That is deliberate, so a stray message from elsewhere in a
  rack cannot move it by accident.
- Everything from 2.3.5-mod is unchanged and still there.

## 2.3.5-mod — August 2026

- Per-pad Delay send and Reverb send, so each pad can sit in its own place in
  the mix rather than sharing one blend across the whole preset.
- Per-pad Reverse.
- Per-pad Envelope Sustain, later extended to reach Clip and Slicer pads as
  well as the sample-based ones.
- Per-pad Loop Mode and Loop Crossfade.
- Five granular controls that had no way to be touched before: Density, Grain
  Size, Window, Scatter and Pan Random.
- Global delay Beat Sync, Ping-Pong, Filter and Filter Width, shared across the
  whole preset.
- LFO Wave, Beat Sync and Retrigger, reaching every pad type — Sample,
  Multi-Sample, Clip, Slicer and Granular — not only the ones that had them at
  first.
- Per-pad stop for long clips, one pad at a time. Stopping a pad now releases
  the voice rather than cutting it dead.
- The whole control set was regrouped onto a cleaner CC map, so some numbers
  moved even where the control itself did not change.
- The splash screen stopped crediting 1010music on a patched image.
- The patcher stopped being able to overwrite a user's own stock firmware
  file.
- The Scatter control's threshold now reads on the scale people actually
  think in, rather than an internal one.
