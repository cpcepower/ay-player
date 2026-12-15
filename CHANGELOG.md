version 202611 — public release: pre-rendered Atari ST songs (.BIN), random playlist fixed

- **Pre-rendered Atari ST songs**: the .BIN rips of the DW_ST_Music corpus play
  directly — DWST (David Whittaker: 2nd era, jingles, customs), JSST (Justin
  Scharvona: Lemmings, Godfather, James Pond 2, Knightmare, Predator 2, Robozone),
  RJST (Richard Joseph: James Pond, Magic Pockets, MegaLoMania) and RHST (Rob Hubbard:
  Goldrunner, Jupiter Probe, Thrust, Thunder Cats, Warhawk, Yolanda). Dedicated
  cartridge per family, switchable clock AY 1 MHz (CPC port) / YM2149 2 MHz (ST native),
  AY pattern track, engines tuned against the 68k disassemblies and the reference
  YM rips (tempo, effect mapping, loops at the exact point).
- **Sub-frame rendering**: Dragons Breath (RJST) plays its 12 engine ticks per VBL
  (600 Hz) instead of one AY state per frame; the kernel/worklet scheduler handles
  fractional rates without drift (50/60 Hz rendering unchanged).
- **Random playlist fixed**: in Random mode the list repositions exactly on the
  current module, at any zoom level, and the draw no longer falls back on the
  current track.
- **IT fix**: Impulse Tracker .it modules load again (LOOP_PINGPONG name collision
  with the XM replayer).
- **MIDI**: GM measures grid under the .mid cartridge, kept during OPL2/OPL3 and
  SoundFont renders; 3-digit line numbers everywhere in the pattern track.
- **Mute a voice**: in the wave panel of multi-voice modules, a direct click on the
  canvas voice mutes it (replaces the mute keycaps, hard to read as soon as the
  voice count climbs).
- Service worker: cache ay-player-202611. Displayed version 202611.

---

build 202611.93 — public release: Furnace legacy format, compact 3-view cycle, small screens

- **Furnace Tracker legacy format**: .fur modules from the old versions now play —
  v33..118 (furParseOld: instruments per family with per-version thresholds,
  PATR s16 patterns) and v119..156 (2023 era: INST instruments and PATR patterns via
  shared walks, INFO thresholds of the range); v48/v99 (2021-2022) with living
  instruments by ear (triggered envelopes, percussions with attack) and clean
  percussions (TheDuccinator v48: descending arp kick and decreasing volume).
- **Listening fixes**: the notes of .fur v48/v99 played 5 octaves too low (note
  space converted to the byte space of the modern format); their instruments stayed
  frozen (loop/release fields read as i32 instead of unsigned bytes); ReferenceError
  crash when loading any ASC module (Effects column); the fixed arpeggio v<112 is
  decoded via calcArp like the reference.
- **Cartridge**: the format info window switches to 800px in normal view and shows
  "Version Furnace vNNN" for all .fur, compressed ones included (Furnace saves
  deflate by default: the format probe now sees the module played by the FUR engine).
- **Compact 3-view cycle (202611.93.101)**: the Compact button chains normal → full
  width → compact (icons and labels of the next action translated FR/EN/ES/DE/IT,
  view memorized in localStorage, C shortcut unchanged).
- **Small screens responsive**: registers, playlist and cartridge scroll INSIDE their
  panels (width 100% + ceilings, overflow-x), never the page anymore — shell and
  controls tightened below 480px.
- **ASC pattern track**: Effects column with fixed 3-character codes (E/G/S/V/N + 2
  hex digits, E-- when inactive), cells aligned on the 13 characters of the other
  formats.
- Service worker: cache ay-player-202611.93. Displayed version 202611.93.103.

---

build 202610.93.100 — public release: pattern track for ALL AY formats

- **Pattern track everywhere**: the "Pattern track" panel (Waves section) shows the
  synthesized track for YM dumps (YM2!/YM3!/YM3b/YM5!/YM6!), PSG, VTX, AYC, VGM,
  MYM and MIDI, in addition to all the trackers (93.99); the track follows playback
  by ear. Fixes: the YM kernel never exposed the track (hidden panel), and loading a
  PT3 then a YM kept the PT3 track displayed (trackView reset in load()).
- **Follow by ear**: registers/notes view, waves, bar and LCD aligned with the audio
  (fixes the ~5 frames desync, the AudioWorklet render head was ahead of the ear).
- **Chips cleaned by the author**: ay8910.js + ym2149.js (envelopes, R15 fall-through
  kept) — IDENTICAL rendering, proven by an oracle on 6667 complete states.
- **Full built-in help (FR/EN/ES/DE/IT)**: all the supported formats documented
  (added IT, DW, CHP, SF2 banks), pattern track documented trackers + AY/YM dumps.
- **All-in-one public build**: 39 scripts + CSS inlined, license notices kept,
  bundle engines validated 40/40 by the oracles (byte-identical dumps, exact tracks).
- Service worker: cache ay-player-202610.93.100. Displayed version 202610.93.100.

---

build 202610.64.0 — AKY decoder (Arkos Tracker 2/3 streamed export)

- NEW format: AKY, the "streamed" export of Arkos Tracker 2 v1.0 / 3 v1.1 — header
  (version+endianness, channels 1-3, 32-bit PSG frequency), linker (duration + 3
  track offsets, loop), tracks (duration + block offset, 3 bytes, duration 0 = 256),
  RegisterBlocks with initial states then differences (NSH/SO/HO/SAH, internal loop
  tags). 14-register pre-render @ 50 Hz, R7 rebuilt every frame, R13 written on
  change/retrig (0xff = no write), intro + loop x2. Strict structural gate (version
  0..7, complete linker walk, targets inside the data).
- No Arkos code integrated: original JS implementation of the published semantics
  (AKY.md doc of GGN's ST port + PlayerAky Stabilized Z80), same method as AKG.
- Validation: 6 binary oracles (interleave_this, just_add_cream, knightmare, m,
  ten_little_endians, you_never_can_tell) — 37/37 (register invariants, manual
  frames cross-checked against the annotation, negative gates, kernel dispatch).
- UI: format label in 3 languages, mention in the help in 3 languages, .aky in the
  picker.
- Service worker: cache ay-player-202610.64.0. Displayed version 202610.64.0.

---

build 202610.63.1 — VLC-style progress bar

- Progress bar: THIN horizontal track (10 px), grey and rounded, fill in a light ->
  dark green gradient (#6ee7a0 -> #2f9e63), small ORANGE oval with a white outline
  (handle) at the end of the fill, percentage value on the RIGHT of the bar (theme
  color, readable in light and dark, on all skins).
- The handle follows playback (folded between 1 and 99 % so it never leaves the track).
- Clicking the bar to move inside the song is UNCHANGED (simple files and chip music).
- Service worker: cache ay-player-202610.63.1 (one forced network reload).

build 202610.63.0 — volume on simple audio + persisted volume

- Volume: the setting now also follows the simple audio files (WAV, MP3, OGG, OGA,
  FLAC) — it only drove the AY/YM engine. A single applyVolume() function routes the
  level to both outputs (Web Audio graph of the chip + <audio> element of the simple file).
- Volume: the level is persisted (localStorage ayplayer.volume) and restored at
  startup (the old forced-to-1.0 setting disappears). Aberrant stored value -> clean
  fallback to 1.0.
- Loading a simple file takes the slider's current level from the first play.
- Service worker: cache ay-player-202610.63.0 (one forced network reload).

# AY Player Changelog

Complete, unified and simplified history of the player. The intermediate technical
versions (202610.x) are grouped by theme; the detailed build-by-build history remains
archived.

## 202610.93.101 – 202611.93 — Furnace legacy format, compact 3 views, responsive (condensed)

- **Legacy Furnace (93.102 – 103)**: the .fur v33..118 (flat format of the 2021-2022
  era) and v119..156 (2023 era, INST/PATR blocks) are accepted and proven by byte-exact
  walks on the corpus; pitch fixes (5 octaves), frozen instruments (loop/release u8)
  and the ASC crash; the cartridge shows the Furnace version for all .fur.
- **Interface (93.101)**: Compact button with a 3-view cycle (normal / full width /
  compact), responsive panels scrolling inside their frames on small screens,
  800px cartridge, ASC effects aligned in columns.


## 202610.64.1 – 202610.93.100 — Amiga/PC players, MIDI/SF2, pattern track (condensed)

- **Amiga / PC modules**: MOD (Amiga ProTracker), FC (Future Composer 1.0–1.4), S3M (Scream
  Tracker 3, Gravis Ultrasound mixing + AdLib OPL2/OPL3), XM (FastTracker II), IT (Impulse
  Tracker), DW (David Whittaker) — offline WAV rendering in slices with a decoding
  percentage; ports st3play/ft2play/it2play (BSD-3, Olav Sørensen / 8bitbubsy), Nuked
  OPL3 (LGPL-2.1), transcription of the NostalgicPlayer C# replayer for DW.
- **MIDI / SF2**: the Standard MIDI File (.mid) renders on the AY chip, OPL2/OPL3 or a
  local SF2 bank (100% JS home-made SoundFont 2 sampler, no FluidSynth/WASM); progressive
  VLC-style rendering: 10 s rendered at open, completion in the background.
- **New formats**: AKS (Arkos Tracker source song: ZIP + XML + home-made DEFLATE),
  SKS (STarKos), ST128/ST1X/ST2 (Soundtrakker 128 and 1.x), GTR (Global Tracker), FTC (Fast
  Tracker ZX), CHP (ChipNSFX, CNGSoft text format), MYM (Oric Atmos), FUR (Furnace
  Tracker), VGM/VGZ AY, TS TurboSound 2 chips.
- **Pattern track (93.99)**: the A/B/C wave viewer shows the pattern track (notes,
  instruments, volumes) following playback to the line — for all the tracker engines (PT3,
  ASC, STC/ST1/ST3, ST128/ST2, STP, PSM, PSC, SQT, GTR, FTC, AKG, AKY, AKS,
  SKS, FUR, TS...).
- **Dumps track + follow by ear (93.100)**: track also synthesized for all the AY/YM
  dumps and MIDI; registers, waves, bar and LCD follow the ear.
- **Quality**: global changelog outside the sources, systematic oracles (byte-exact
  md5, register invariants), service worker and displayed version synchronized on
  every build.


## 202610.62.1 — Public build slimmed down

- The public `index.html` is 38% lighter (702 → 436 KB): the history and design
  comments are removed from the all-in-one build; only the mandatory license notices
  (Megachur, "MODIFIED October 2026", Okumura) and the release header are kept. No
  functional change — the code is identical.
- Service worker cache renamed `ay-player-202610.62.1` (single network reload).

## 202610.62.0 — First public release (cpcepower/ay-player)

- **Public all-in-one build**: a single `index.html` containing the whole player (18
  scripts + CSS inlined, byte for byte identical to the sources), usable by
  double-click on `file://` as well as online (GitHub Pages).
- **Full PWA without binary file**: the 192/512 icons are embedded as data-URIs in
  `ay_player_manifest.json`; the simplified service worker precaches the single page.
- **Single changelog**: the history banners stacked at the top of each file and the
  giant changelog comment of the HTML are replaced by a short header pointing here.
  The "MODIFIED October 2026" license notices and the Megachur blocks are kept.
- **License**: distribution under PolyForm Noncommercial 1.0.0, with THIRD-PARTY.md
  (Megachur, Arnaud Carré/StSound, Okumura/LZH, Arkos Tracker 3, ZXTune, cpc-power).
- Technical state = build 202610.61.18 (see below), sound rendering validated by ear.

## 202610.53 – 202610.61 — Hardware fidelity and interface (condensed)

- **Hardware-accurate chips (57.0)**: `ay.js` (AY-3-8910) and `ym2149.js` (YM2149 @ 2 MHz,
  5-bit DAC) validated against MAME and the GI datasheet; further refined afterwards.
- **Hard envelope fix (61.0–61.3)**: the YM envelopes trigger and restart like the real
  chip (regression introduced by the chips, fixed).
- **Chip suggested by the file (59.0, 61.14)**: a 1 MHz YM5!/YM6! dump suggests AY-3-8910
  (CPC) or 1.7734 MHz → AY (ZX), 2 MHz → YM2149 (Atari ST); manual choice possible
  (Auto by default).
- **R13 state replay (61.17–61.18)**: in a YM dump, R13 is applied only when its value
  changes — fixes silences ("3D Stunt Rider") and a chopped bass ("3DManiaks 2"),
  proven by an audio oracle on the real dumps.
- **A/B/C cut (61.16)**: per-channel mute keycaps (AY Registers and Waves panels),
  at the matrix level, persisted.
- **Interface**: one-line Workbench header, credits under the title, full compact mode,
  50–200 % zoom, reorderable panels (drag or Alt+arrows), ABC/ACB stereo layout,
  Winamp/VLC skin, built-in help, i18n FR/EN/ES.
- **Wave viewer rework (60.0)**: requestAnimationFrame refresh, off-screen static
  layer, pre-generated noise tables.

## 202610.14 – 202610.52 — Web Audio modernization + tracker formats

- **Web Audio / AudioWorklet (14–15, 49)**: migration from the original player, 44.1 kHz
  mixing, dual-mode worklet (blob `file://` compatible) + ScriptProcessor fallback.
- **Split into files (36–41)**: the monolith becomes a kernel + one decoder per
  family; UI and skins extracted from the HTML (ui.js, theme.css).
- **New formats**: VGM (27/36), PSG/AYC/VTX (36), ASC Sound Master (2026276.8 → 36),
  Arkos AKG (30/36), STP + PSM (44), ST3 (48), Pro Tracker PT1/PT2 (49/2026276.28), TurboSound
  (49), ST1 (50), PSC (51), SQT (52).
- **PWA (42–43)**: manifest, service worker, standalone window auto-fit.
- **Compact mode and themes (43–47)**: compact bar, Amstrad/Atari/ZX… theme selector,
  Winamp/VLC skin (52).

## 2026276.6 – 2026276.13 — "Day of the year" era (pre-AAAAMM versioning)

- Local YM player: LZH, fixed YM3b loop, playlist, viewers, AY registers,
  chip choice, i18n, skins — foundations of the current player.

## Before 2026276 — Original Megachur player

- Online YM/AY player of www.cpc-power.com, AY-3-8910 emulation (ay.js), StSound
  playback, LZH decompression — © 2016 Megachur (Yoann Courtois), non-commercial
  freeware.
