# Droid Emmoder

_Emmoder_ (pronounced `\ɑ̃.mɔ.de\`) means _to initiate_, _to set in motion_, _to start_ in Swiss-French patois.

A 4-track drum sequencer with algorithmic pattern generation and CV sequencer for the [Droid Universal CV Processor](https://shop.dermannmitdermaschine.de/pages/droid-universal-cv-processor).

It is designed to be the main sequencer of a modular live set, with a focus on improvised minimal / house / techno.

## Features

- **4 drum tracks** (Kick, Snare, HiHat, Clap) with algoquencer
- **16-step pattern programming** with 2 controllers
- **One mute button per track** – unmute lands on the next phrase
- **Global drum mute** (drop) – drums come back on the next phrase
- **Phrase length** (1 to 16 bars) for all quantized changes
- **Stage display** on the Master LED matrix: beat, phrase, mutes, transport
- **Run/Stop** with automatic reset on start
- **Swing**, **accents**, **fills** and **per-track pattern length** (polymeter)
- **Freeze/chaos macro** controlling the repetition of all tracks
- **Groove backup**: save and recall all patterns in one gesture
- **New random pattern** per track with a long press
- **CV sequencer** (motoquencer) with 4 motor faders and "lucky" randomization
- **Bass mute and transposition**, quantized to the phrase
- **Two long LFOs** synced to the bar (1 to 32 bars)
- **Sync outputs**: clock, quarter notes, bar, reset
- **Internal clock**, external 16th-note clock on I1, or **24 PPQN clock** (DAW, MIDI interface) on I2

## Hardware Requirements

- 1 Master
- 1 G8 (gate outputs)
- 1 P10 (potentiometers)
- 4 P2B8 (buttons/LEDs)
- 1 M4 (faders)

## Installation

Copy the `droid.ini` file to an SD card and load it into your Droid Master module.

## User Manual

**Interactive control map:** open [`docs/index.html`](docs/index.html) in a browser (or the GitHub Pages site, once enabled) to see what every button, pot and jack does on each page.

### 1. Connections

**Inputs:**
- **I1**: External clock (optional). Must be **16th notes** (4 pulses per quarter note). When nothing is patched, the internal clock is used
- **I2**: 24 PPQN clock (optional), e.g. from a DAW through a MIDI-to-CV interface. When patched, it has priority over I1
- **I5**: Global reset (optional)

**Outputs:**
- **O1**: Master clock, 16th notes, with swing
- **O2**: Motoquencer CV
- **O3**: Quarter-note clock (no swing)
- **O4**: Bar clock (one trigger every 16 steps)
- **O5**: Reset (from I5 or when pressing Run)
- **O6**: Motoquencer gate
- **O7**: LFO 1 (sine, synced to the bar)
- **O8**: LFO 2 (triangle, synced to the bar)

**G8 gates:**
- **G1.1-G1.4**: Triggers for Kick, Snare, HiHat, Clap
- **G1.5-G1.8**: Accents for Kick, Snare, HiHat, Clap. The gate is high during an accented step: patch it to a VCA, a decay or a level input

### 2. Transport and Clock

- **B5.4**: Run/Stop. The LED blinks on quarter notes while running
- Each start sends a **reset**: all tracks, LFOs and the rest of the rack (via O5) restart on beat 1
- **P1.1**: Internal tempo (ignored when a clock is patched into I1)
- **P4.1**: Swing. Fully left = straight. Turning right delays every second 16th note (up to half a step)
- **P4.2**: Phrase length: 1, 2, 4, 8 or 16 bars. Unmutes, drop returns and bass transposition all wait for the start of the next phrase

**Droid as master clock:** leave I1 unpatched, send O1 (or O3) and O5 to the other modules.

**External clock:** patch a 16th-note clock into I1 and, if available, a reset into I5. Run/Stop still works: it gates the incoming clock. If the external clock already has swing, keep P4.1 fully left.

**DAW clock (24 PPQN):** patch the 24 PPQN clock of your MIDI-to-CV interface into I2 and its start/reset output into I5. The Droid divides it by 6 to get 16th notes. The reset is important: without it, the division may start on the wrong pulse and the groove will be shifted.

### 3. Pages

- **B5.1**: Page 1 – Drums
- **B5.2**: Page 2 – CV sequencer

Mutes, Run/Stop, swing and LFOs work on both pages.

### 4. Drum Sequencer (Page 1)

**Track selection:**
- **B4.1**: Kick
- **B4.3**: Snare
- **B4.5**: HiHat
- **B4.7**: Clap

The corresponding LED lights up to indicate the selected track.

**New random pattern:** long press (1 s) on a track button gives this track a new random pattern. Save the groove first (B5.8 long press) so you can go back.

**Pattern programming:**
- Use buttons **B2.1-B2.8** and **B3.1-B3.8** to program the 16 steps of the selected track
- LEDs indicate active steps for the selected track
- Step distribution:
  - B2: steps 1, 2, 5, 6, 9, 10, 13, 14
  - B3: steps 3, 4, 7, 8, 11, 12, 15, 16

**Per-track settings:**
- **Activity** (density): P1.3 (Kick), P1.5 (Snare), P1.7 (HiHat), P1.9 (Clap)
- **Variation** (randomness): P1.4 (Kick), P1.6 (Snare), P1.8 (HiHat), P1.10 (Clap)

**Freeze/chaos (P1.2):**
Controls how often the random part of the patterns repeats, for all tracks at once.
- Fully right: patterns loop – the groove is "frozen"
- Fully left: patterns change all the time
- Only audible when the variation pots are not at zero

**Performance buttons (Page 1):**
- **B5.5** (hold): **Fill** on Snare, HiHat and Clap (plus a few HiHat rolls). The Kick is not affected
- **B5.6** (hold) + step buttons: edit the **accents** of the selected track
- **B5.7** (hold) + step button N: set the **pattern length** of the selected track to N steps. Example: HiHat on 7 steps against a Kick on 16 steps
- **B5.8**: **Groove backup**
  - Long press (1.5 s): save the current groove
  - Short press: recall the saved groove
  - Stores steps, accents, lengths and random seed of all tracks, plus the motoquencer sequence

### 5. Mutes (all pages)

- **B4.2**: Kick mute
- **B4.4**: Snare mute
- **B4.6**: HiHat mute
- **B4.8**: Clap mute
- **B5.3**: Global mute of all drums (drop)

All mute buttons work the same way:
- First press: the track is **muted immediately**
- Second press: the track **comes back at the start of the next phrase** (P4.2: 1 to 16 bars)
- **LED lit = the track is silent**. After the second press, the LED stays lit until the track actually comes back

Each track keeps its own mute state when the global mute is released.

### 6. CV Sequencer (Page 2)

**Step configuration:**
- **P5.1**: Number of active steps (1-8 steps)

**CV programming:**
- Use the 4 motor faders of the M4 module to set step values
- Use the M4 touch buttons to toggle each step's gate
- Output on **O2** (CV, 2V range, quantized to a scale) and **O6** (gate)

**Fader pages and modes:**
- **B5.7/B5.8**: Faders edit steps 1-4 / steps 5-8
- **B5.5/B5.6**: Faders edit pitch / CV randomization

**Lucky buttons (Page 2):**
Each press changes half of the steps at random.
- **B2.1**: New notes
- **B2.2**: New gates
- **B2.3**: New ratchets
- **P5.2**: Lucky amount (left = subtle, right = strong)

Tip: save the groove (B5.8 long press on Page 1) before using the lucky buttons, so you can go back.

**Bass mute (Page 2):**
- **B2.4**: mutes the gate of the CV sequencer immediately. Press again: the bass comes back at the next phrase
- The LED shows the requested state; the Master display (row 4) shows the real state

**Transposition (Page 2):**
- **B3.1-B3.8**: -12, -5, -2, 0, +3, +5, +7, +12 semitones
- The new transposition is applied at the start of the next phrase. The LED shows the requested value
- B3.4 (0) is the starting position

### 7. Master LED Display

The 4×4 LED matrix of the Master shows the state of the set, readable in the dark:

| Row | LEDs |
|-----|------|
| 1 | Beat in the bar (beat 1 in yellow) |
| 2 | Progress in the phrase (fills up, last quarter in orange) |
| 3 | Kick, Snare, HiHat, Clap |
| 4 | Bass, Drop, Run/Stop, Clock source |

- **Green**: playing / running
- **Red**: muted / stopped
- **Blinking orange**: comes back at the next phrase
- **Clock source**: cyan = I1 or internal clock, blue = I2 (24 PPQN)

Turning P5.1 (Page 2) shows its value on the matrix for a moment.

### 8. Long LFOs (all pages)

Two LFOs synced to the bar, for slow timbre changes (filter, decay, resonance…). They restart on reset.

- **P2.1 / P2.2**: Length of LFO 1 / LFO 2: 1, 2, 4, 8, 16 or 32 bars
- **P3.1 / P3.2**: Depth of LFO 1 / LFO 2 (0 to 10V)
- **O7**: LFO 1 (sine)
- **O8**: LFO 2 (triangle)

### 9. Controller Overview

**Controller 1 (P10):**
- P1.1: Clock speed
- P1.2: Freeze/chaos
- P1.3/4: Activity/Variation Kick
- P1.5/6: Activity/Variation Snare
- P1.7/8: Activity/Variation HiHat
- P1.9/10: Activity/Variation Clap

**Controller 2 (P2B8):**
- P2.1/P2.2: LFO 1/2 length
- B2.1-B2.8: Steps (Page 2: B2.1-B2.3 lucky buttons, B2.4 bass mute)

**Controller 3 (P2B8):**
- P3.1/P3.2: LFO 1/2 depth
- B3.1-B3.8: Steps (Page 2: bass transposition)

**Controller 4 (P2B8 - Tracks):**

| Left column | Right column |
|-------------|--------------|
| B4.1: Kick select | B4.2: Kick mute |
| B4.3: Snare select | B4.4: Snare mute |
| B4.5: HiHat select | B4.6: HiHat mute |
| B4.7: Clap select | B4.8: Clap mute |

- P4.1: Swing
- P4.2: Phrase length
- Long press on a select button: new random pattern

**Controller 5 (P2B8 - Transport & Performance):**
- P5.1: Motoquencer step count
- P5.2: Lucky amount
- B5.1: Page 1 (Drums)
- B5.2: Page 2 (CV)
- B5.3: Global mute
- B5.4: Run/Stop
- B5.5: Fill (Page 1) / Fader mode pitch (Page 2)
- B5.6: Accent edit (Page 1) / Fader mode CV randomization (Page 2)
- B5.7: Length edit (Page 1) / Fader page steps 1-4 (Page 2)
- B5.8: Groove backup (Page 1) / Fader page steps 5-8 (Page 2)

### 10. Usage Tips

**Preparing a set:**
1. Program a basic groove on each track (Page 1)
2. Set accents (hold B5.6) and lengths (hold B5.7)
3. Save the groove (B5.8 long press)

**Live improvisation:**
- Set the phrase length (P4.2) to 8 or 16 bars: every return then lands on a musical phrase
- Build up and break down the track with the mute buttons: watch row 2 of the Master display to know when the next phrase starts
- Global mute (B5.3) for drops: press it again during the break, drums return on the next phrase
- Move the bass with the transposition buttons: the change waits for the phrase
- Out of ideas on a track? Long press its button for a new random pattern
- Turn the variation pots and P1.2 to the left to let the groove evolve, then turn P1.2 right to freeze a good moment
- Use different pattern lengths for hypnotic polymeters
- Use O7/O8 on filters for slow evolutions over 8, 16 or 32 bars
- If the improvisation goes too far: short press on B5.8 to recall the saved groove

## Resources

Find other Droid patches on GitHub by searching for the [droid-eurorack](https://github.com/topics/droid-eurorack) topic.

---

Inspired by [Mathias Kettner](https://dmmdm.de/)'s Droid examples.
