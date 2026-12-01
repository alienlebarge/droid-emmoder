# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Droid Emmoder (_pronounced `\ɑ̃.mɔ.de\` meaning "to initiate" in Swiss-French patois_) is a performance sequencer configuration for the [Droid Universal CV Processor](https://shop.dermannmitdermaschine.de/pages/droid-universal-cv-processor). The project contains a single configuration file that defines a 4-track drum sequencer with algorithmic pattern generation capabilities.

**Note**: This is a work-in-progress project inspired by Mathias Kettner's Droid examples.

## Architecture

- **Main Configuration**: `droid.ini` - The primary Droid configuration file containing all circuit definitions and documentation
- **Installation**: Configuration is deployed by copying `droid.ini` to an SD card and loading it into the Droid Master module

## Hardware Requirements

The configuration requires specific Droid hardware modules:
- 1 Master module
- 1 G8 module (gates)
- 1 P10 module (potentiometers)
- 4 P2B8 modules (buttons/LEDs)
- 1 M4 module

### I/O Configuration
- **Inputs**: I1 (16th-note clock, normalized to internal LFO via N1), I2 (24 PPQN clock, priority over I1; detected via N2 = -1), I5 (Reset)
- **Outputs**: O1 (Clock with swing), O2 (CV), O3 (Quarter clock), O4 (Bar clock), O5 (Reset), O6 (Gate), O7/O8 (Bar-synced LFOs)
- **Gates**: G1.1-G1.4 (Kick, Snare, HiHat, Clap triggers), G1.5-G1.8 (accents, same order)

## Configuration Structure

The `droid.ini` file is organized into functional sections:

### Core Components
- **Transport**: Run/Stop (B5.4) gates the clock; each start fires a reset
- **Clock Management**: LFO-based internal clock with external clock input support, swing via `[timing]`, quarter/bar clocks via `[clocktool]`
- **Reset Handling**: Global reset = I5 OR start of transport
- **Page System**: Two-page interface system for different control modes

### Drum Sequencer (Page 1)
- **4 Drum Tracks**: Kick, Snare, HiHat, Clap
- **Algoquencer Circuits**: Each track uses the `algoquencer` circuit for pattern generation
- **16-Step Sequencing**: Step buttons distributed across two P2B8 controllers
- **Mute System**: One mute button per track + global mute + bass mute; mute immediate, unmute on next phrase (`[button]` + `[flipflop]` reset by `_PHRASE`), applied by gating triggers with `[logic]`
- **Phrase**: P4.2 sets 1/2/4/8/16 bars (`[math]` power of 2, `[clocktool]` dividing `_BAR`); all quantized changes use `_PHRASE`
- **Stage display**: Master LED matrix R1-R16 driven by `[compare]` circuits (row 1 beat, row 2 phrase progress, row 3 drum mutes, row 4 bass/drop/run/clock source)
- **Activity/Variation Controls**: Per-track activity and variation potentiometers

### Motoquencer (Page 2)
- **CV Sequencer**: 4-fader CV sequencer with 8 configurable steps
- **Fader Pages**: Steps 1-4 and 5-8 (B5.7/B5.8); fader modes pitch and CV randomization (B5.5/B5.6)
- **Quantized Output**: CV output with 2V range (`cvrange = 0.2`), quantized to a scale (`quantize = 2`)

### Control Mapping
- **P1 (P10)**: Clock speed, freeze/chaos (P1.2 = dejavu), track activity/variation
- **B2/B3 (P2B8)**: 16-step sequencer buttons (odd/even distribution); Page 2: B2.1-B2.3 motoquencer lucky triggers, B2.4 bass mute, B3.1-B3.8 bass transposition (sampled on `_PHRASE`). P2.x = LFO length, P3.x = LFO depth
- **B4 (P2B8)**: Left column track select (Page 1, long press = reroll), right column track mutes (all pages). P4.1 = swing, P4.2 = phrase length
- **B5 (P2B8)**: B5.1/B5.2 pages, B5.3 global mute, B5.4 Run/Stop; B5.5-B5.8 = fill/accent edit/length edit/groove backup (Page 1) or motoquencer controls (Page 2)
- **P5.1 (P2B8)**: Motoquencer step count control (M4 faders are addressed by `motoquencer` via `firstfader`, not `P` registers)
- **Page buttons**: `B5.1` = Page 1 (drums), `B5.2` = Page 2 (CV). `B5.7`/`B5.8` = motoquencer fader pages (steps 1-4 / 5-8).

## File Editing Guidelines

### Configuration Syntax
- Droid configurations use INI-style syntax with circuit blocks
- Circuit definitions start with `[circuit_name]` headers
- Parameters are defined as `parameter = value` pairs
- Internal variables use `_VARIABLE_NAME` convention
- Hardware references use module notation (e.g., `P1.1`, `B2.1`, `G1.1`)
- **Section Separators**: Use `# -------------------------------------------------` format for section headers to ensure proper recognition by code editors (do NOT use `=` symbols as they break editor section folding)
- **Official Documentation**: Follow the Droid Eurorack module documentation at https://shop.dermannmitdermaschine.de/pages/downloads for proper .ini configuration file syntax and circuit specifications
- **Firmware Version**: This configuration targets Droid firmware blue-6 - refer to the blue-6 user manual for the most current circuit specifications
- **Local Resources**: The `doc/` directory contains comprehensive local documentation (not versioned in git):
  - `manual/droid-manual-blue-6.pdf`: Complete user manual
  - `manual/droid-cheatsheet-blue-6.pdf`: Quick reference guide
  - `manual/droid-patch-snippets-blue-6.txt`: Copy-paste examples for all circuits
  - `patches/`: Example configurations including motoquencer variations and sequencer templates
  - `graphics/circuits/`: Visual icons for all available circuits
  - `utilities/editors/`: Syntax highlighting and snippets for various code editors
- **Cloud sessions**: `doc/` is gitignored and absent in cloud/fresh clones. Do not assume it exists; ask the user for the relevant snippet, or read circuit docs from `raw.githubusercontent.com/OliverLSanz/droider/HEAD/circuits/<circuit>.yaml` (blue-7 manual extract; the vendor site is blocked by the proxy). Flag parameters not verified for blue-6

### Common Patterns
- **Signal Routing**: Use `[copy]` circuits for signal distribution
- **Logic Operations**: Use `[logic]` circuits for AND/OR operations; negate an input with `_X * -1 + 1`
- **Page gating**: Use `B5.5 * _PAGE_1` (A * B + C form, cables allowed) instead of a `[logic]` AND; algoquencers use `select = _PAGE_2 * 10 + _ALGO_SELECT` so step buttons are inactive on Page 2
- **Button Groups**: Use `[buttongroup]` for exclusive button selection
- **Algoquencer mute**: `mutebutton` is a toggle and is always active, even with `select`. This patch does not use it: mutes gate the `trigger` output instead, so mute state stays outside the algoquencer
- **Input Normalization**: An unpatched input `I1` reads `N1`. Write the internal clock to `N1` and read `I1`; never detect cable presence with `[compare]` on a pulse signal

## Development Workflow

Since this is a hardware configuration project, there are no traditional build/test/lint commands. Development involves:

1. **Edit Configuration**: Modify `droid.ini` directly - all configuration and inline documentation is contained in this single file. The four drum tracks are identical except for registers: keep them in sync
2. **Update User Manual**: **CRITICAL** - When making changes to `droid.ini`, always update the corresponding user manual in `README.md` to reflect the changes. The README.md contains the French user manual that must be kept in sync with the actual configuration
3. **Reference Examples**: Use `doc/patches/` for inspiration and `doc/manual/droid-patch-snippets-blue-6.txt` for circuit syntax examples
4. **Hardware Testing**: Load configuration onto Droid hardware via SD card
5. **Version Control**: Use git for tracking changes to the configuration

### Documentation Language Requirements

**CRITICAL**: All documentation and comments in this project MUST be written in English:

- **README.md**: The user manual must be written entirely in English
- **droid.ini comments**: All inline comments and documentation within the configuration file must be in English
- **Code comments**: Any additional code comments or documentation must be in English
- **Commit messages**: Git commit messages should be written in English

This ensures consistency and accessibility for the international Droid community.

### Documentation Synchronization

**IMPORTANT**: The `README.md` file contains a comprehensive user manual that mirrors the functionality defined in `droid.ini`. Any changes to the configuration MUST be reflected in the user manual:

- **Hardware connections** (I/O mappings, controller assignments)
- **Control functions** (button mappings, potentiometer functions)
- **Workflow instructions** (page navigation, sequencer operation)
- **Feature descriptions** (mute system, clock management, etc.)

This ensures users always have accurate documentation that matches the actual hardware behavior.

The interactive control map `docs/index.html` must also stay in sync: control labels and descriptions live in the `MODULES` data object at the top of its `<script>`. It is a single self-contained file (no external dependencies) meant for GitHub Pages (`main` branch, `/docs` folder).

### Useful Resources for Development
- **Circuit Reference**: Check `doc/manual/droid-patch-snippets-blue-6.txt` for exact syntax and parameters of any circuit
- **Example Patches**: Browse `doc/patches/` for similar implementations (especially `motoquencer_*.ini` files)
- **Visual Reference**: Use `doc/graphics/circuits/` images to understand circuit functionality
- **Editor Support**: Install syntax highlighting from `doc/utilities/editors/` for better development experience

## Key Variables and Signals

### Global Signals
- `_RUN`, `_START`: Transport state and start trigger
- `_STRAIGHT_CLOCK`: Clock gated by Run (no swing)
- `_CLOCK`: Main clock signal with swing
- `_QUARTER`, `_BAR`, `_PHRASE`: Quarter-note, bar and phrase clocks
- `_DAW`, `_NO_DAW`: 1 when a cable is (not) patched into I2
- `_RESET`: Global reset signal
- `_CLOCK_SPEED`: Internal clock rate control
- `_PAGE_1`, `_PAGE_2`: Page selection system

### Drum Sequencer
- `_ALGO_SELECT`: Current drum track selection (0-3)
- `_KICK_WANT_MUTE`, `_KICK_MUTED`, etc.: Requested and effective mute state per track
- `_GLOBAL_WANT_MUTE`, `_GLOBAL_MUTE`: Requested and effective global mute (B5.3)
- `_DEJAVU`, `_FILL`: Freeze/chaos macro and fill button
- `_GROOVE_LOAD`, `_GROOVE_SAVE`: Groove backup triggers (preset 0)

### Motoquencer
- `_MOTO1_PAGE`: Motoquencer page selection
- `_MOTO1_STEPS`: Active step count
- `_MOTO1_FADERMODE`: Fader operation mode