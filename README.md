# BTONE Effects Collection for Reaper

Professional audio effects plugins developed by **BTONE** (Bryan Durán Badilla), designed for Reaper, released as **free and open-source software** under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**, and installable via **ReaPack**.

21 native JSFX (EEL2) plugins and racks: zero-latency processing, custom GUIs and full parameter automation. All of them are libre software: you can use, study, share, modify and redistribute them under the terms of the GPLv3. Only **BTONE 73 DRIVE** uses external GUI images (installed automatically by ReaPack); every other plugin is a single self-contained `.jsfx` file with a procedural GUI.

## 📦 Plugins Included

### Guitar & Multi-FX

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - Tronboard** | Multi-FX Pedalboard | 12 serial slots and 46 effects across 6 categories (Dynamics, Drive, Amps, Cabs, Modulation, Delay/Reverb) |
| **BTONE - SplitBoard MultiFX** | Multi-FX / Parallel Rig | 10 serial slots plus 2 parallel paths of 4 slots, 46 effects, 10 preset banks and blend/duck/spread |
| **BTONE 73 DRIVE** | Overdrive / Preamp | Neve 1073-style preamp with transformer emulation, tilt EQ, soft clipping, Hi-Gain & Bright switches |

### Modular Racks & Multi-FX

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - Modular FX Rack** | 4-Bay Multi-FX Rack | Four reorderable bays with 43 effects (12 modulation, 11 delay, 12 reverb/space, 8 utility), per-bay bypass, tempo sync and 8 factory presets + user slot |
| **BTONE - RackLab** | Modular Console Rack | Seven reorderable slots and 29 modules (SSL, API, Neve, FET-76, Pultec, LA-2A, EL8, dbx, tape, Fairchild), preset chains, A/B compare and 1x/2x/4x oversampling |

### Console Strips & EQ

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - 80 Series** | Channel Strip | British console strip: preamp, 84-style EQ, diode-bridge compressor, gate/expander and TMT |
| **BTONE - B4000 E** | Channel Strip | SSL 4000 E-style console strip with preamp, filters, dynamics, expander/gate and 4-band EQ (Black/Brown modes) |
| **BTONE - Classic Console** | Channel Strip | Modular analog console strip with preamp, 4-band EQ and compressor/limiter (SSL, Neve, API, Trident, Helios) |
| **BTONE - Pultec EQP-1B** | Passive Tube EQ | Pultec-style low boost/attenuation and high boost/attenuation with bandwidth control |

### Compressors & Dynamics

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - API 2500 Bus Compressor** | Bus Compressor | VCA bus compressor with feedback/feedforward modes, Thrust, variable release and L/R link |
| **BTONE - BUS-4000** | Bus Compressor | SSL-style VCA glue compressor with fixed attack/release curves, SC filter and mix |
| **BTONE - BUS-4000 Dual** | Dual-Mono Bus Compressor | BUS-4000 with independent left/right settings and optional stereo link |
| **BTONE - dbx 160 Compressor / Limiter** | Compressor / Limiter | dbx 160-style VCA compressor with RMS detection, over-easy curve and ST/DUO/M-S modes |
| **BTONE - dbx 902 De-Esser** | De-Esser | dbx 902-style de-esser with frequency/range controls and broadband or HF-only detection |
| **BTONE - Distressor (EL8 Emulation)** | Compressor | Distressor-style VCA compressor with opto/nuke ratios, detector modes and Dist 2/Dist 3 saturation |
| **BTONE - Fairchild 670** | Vari-Mu Compressor | Fairchild 670-style stereo limiter/compressor with six time constants and lat/vert operation |
| **BTONE - FET-76** | FET Compressor | 1176-style FET compressor with four ratios plus all-buttons mode and 2x oversampling |
| **BTONE - Neve 33609** | Compressor / Limiter | Neve 33609-style diode-bridge stereo compressor/limiter with separate comp and limiter sections |
| **BTONE - Teletonex B-2A** | Optical Compressor | LA-2A-style optical tube compressor/limiter with compress/limit modes and program-dependent release |
| **BTONE - Darkchild-67** | Compressor / Vari-Mu | Fairchild 670-style stereo compressor with feedback topology, program-dependent release and tube coloration |

### Tape & Saturation

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - Stuber A800** | Tape Machine Emulation | Studer A800-style reel-to-reel tape emulation with magnetic hysteresis, bias, HF cal, low bump, wow & flutter, three tape formulas, 15/30 IPS and six presets |

---

## 🚀 Installation via ReaPack (Recommended)

### 1. Add the Repository
1. Open **Reaper**
2. Go to **Extensions → ReaPack → Import a repository**
3. Paste this URL:
   ```
   https://raw.githubusercontent.com/btonedev-coder/BTONE/main/index.xml
   ```
4. Click **OK**

### 2. Install Plugins
1. Open **Extensions → ReaPack → Browse packages**
2. Search for **"BTONE"**
3. Right-click each plugin → **Install**
4. Restart Reaper (or re-scan FX)

> **BTONE 73 DRIVE** uses external GUI image files. ReaPack downloads and installs them automatically (declared via `provides:` in the JSFX header), so no manual steps are needed. If you update from an older version, run **Extensions → ReaPack → Synchronize packages**.
>
> All other plugins (including **Modular FX Rack**, **RackLab** and **Stuber A800**) are single self-contained `.jsfx` files with procedural GUIs and need no extra assets.

### 3. Use in Your Projects
- **FX Browser** → Search "BTONE"
- Drag to any track

---

## 📁 Manual Installation (Alternative)

If you prefer not to use ReaPack:

1. Download this repository as ZIP
2. Extract to your Reaper **Effects** folder:
   - **Windows**: `%APPDATA%\REAPER\Effects\`
   - **macOS**: `~/Library/Application Support/REAPER/Effects/`
   - **Linux**: `~/.config/REAPER/Effects/`
3. Restart Reaper or **Options → Preferences → Plug-ins → ReScan**

---

## 🎛️ Plugin Details

### BTONE - Tronboard
**Category:** Multi-FX / Amp Modeler  
**Slots:** 12 serial slots (6 pre, 6 post)  
**Effects:** 46 modules across 6 categories:
- **Dyn & Tuner:** Compressor, Gate, Auto-Wah, Cry Wah, Tuner, Octaver
- **Drive & Boost:** Booster, TS808, Klon, Blues Driver, Super OD, Distortion, Rat, Fuzz, Muff, **73 Drive**
- **Amplifiers:** 10 amp models (Fender, Bassman, Tweed, Vox, Plexi, JCM800, Orange, Mesa, 5150, JC-120)
- **Cabinets:** 5 cab sims (1x12, 2x12, 4x10, 4x12 GB, 4x12 V30)
- **EQ & Mod:** 5-band EQ, Parametric EQ, Chorus, Flanger, Phaser, Tremolo, Rotary
- **Delay & Rev:** Digital Delay, Analog Delay, Tape Echo, Space Echo, Hall/Plate/Spring/Shimmer Reverb

**Features:**
- Drag-to-reorder slots
- Per-slot bypass
- 10 user preset banks with rename
- Neon/TRON-style GUI with real-time meters
- Full parameter automation

### BTONE - SplitBoard MultiFX
**Category:** Multi-FX / Amp Modeler  
**Slots:** 18 total
- **Serial chain:** 10 pre-FX slots (two rows)
- **Path A — Dry / Modulation:** 4 slots
- **Path B — Parallel Stereo Ambience:** 4 slots

**Effects:** 46 modules across 6 categories:
- **Dyn & Tuner:** Compressor, Gate, Auto-Wah, Cry Wah, Tuner, Octaver
- **Drive & Boost:** Booster, TS808, Klon, Blues Driver, Super OD, Distortion, Rat, Fuzz, Muff, **73 Drive**
- **Amplifiers:** 10 amp models (Fender, Bassman, Tweed, Vox, Plexi, JCM800, Orange, Mesa, 5150, JC-120)
- **Cabinets:** 5 cab sims (1x12, 2x12, 4x10, 4x12 GB, 4x12 V30)
- **EQ & Mod:** 5-band EQ, Parametric EQ, Chorus, Flanger, Phaser, Tremolo, Rotary
- **Delay & Rev:** Digital Delay, Analog Delay, Tape Echo, Space Echo, Hall/Plate/Spring/Shimmer Reverb

**Features:**
- 10 serial slots feeding two independent parallel paths
- Independent Path A/B level and pan with parallel blend fader
- Stereo spread (mid/side width) and phase invert on Path B
- Ducking of the parallel reverb while the dry signal plays
- Optional low-pass filter on the parallel return
- 10 factory preset banks with Save / New Preset / Load / Rename
- Per-slot bypass and dual input/output meters
- Neon/TRON-style GUI with real-time meters

### BTONE 73 DRIVE
**Category:** Overdrive / Preamp  
**Controls:**
- **INPUT** (-18 to +18 dB)
- **DRIVE** (0-100, exponential curve up to 42 dB + Hi-Gain boost)
- **TONE** (Tilt EQ at 850 Hz)
- **OUTPUT** (0-100)
- **XFORMER** (Transformer saturation 0-100)
- **SOFT CLIP** (Asymmetric soft clipping 0-100)
- **HI GAIN** (Toggle: +10 dB drive)
- **BRIGHT** (Toggle: 5.2 kHz presence boost)
- **BYPASS** (Footswitch with LED)

**Signal Chain:**
`Input Gain → Transformer (HP→Body→HF) → Preamp Saturation → DC Block → Tilt EQ → Bright Boost → Soft Clip → Output LP → Level`

### BTONE - Modular FX Rack
**Category:** Multi-FX / Modular Rack  
**Layout:** 4 reorderable bays, each with effect selector, bypass, up to 9 parameters, SYNC and FLAGS controls  
**Presets:** 8 factory presets + 1 user preset slot (`Custom User Rig`)  

**Effects (43):**
- **Modulation (12):** Chorus (Analog / BBD / Dimension), Flanger, Phaser, Tremolo, Vibrato, Auto-Pan, Rotary Speaker, Ring Mod, Pitch Shifter / Doubler, Uni-Vibe, Harmonic Tremolo, Barberpole Flanger / Phaser
- **Delay & Time (11):** Tape Echo, Analog / BBD Delay, Digital Delay, Ping-Pong, Slapback, Multi-Tap, Reverse Delay, Pitch / Granular Delay, Modulated Delay, Ducking Delay, Freeze / Loop Delay
- **Reverb & Space (12):** Plate, Spring, Hall, Room, Chamber, Cathedral, Shimmer, Granular / Cloud, Reverse, Gated, Convolution / IR, Ambient / Freeze Reverb
- **Utility (8):** Pre-Delay, Stereo Width / Imager, Mid-Side Processor, Ducker / Sidechain Envelope, High-Cut / Low-Cut (Tilt EQ), Freeze / Hold, Dry / Wet Mix & Kill-Dry, Tempo Sync (Straight / Dotted / Triplet)

**Features:**
- Click any bay title to change the effect, reorder bays or swap bay positions
- Per-bay bypass, 8 color themes and 4 panel layouts
- 8 factory presets: Vintage Studio Rig, Warm Tape Slap, Jet Stream Flange, Liquid 12-Stage, Cathedral Shimmer, Dub Space Echo, 80s Dimension & Plate, Clean Init Rack
- Tempo sync for modulation and delay effects
- Full parameter automation (`slider1`–`slider61`)
- Zero-latency JSFX with no external assets

### BTONE - RackLab
**Category:** Modular Console Rack  
**Slots:** 7 reorderable module slots (drag & drop or right-click to move, replace or remove)  

**Modules (29):**
- **SSL Series:** E-Series Brown EQ, E-Series Black EQ, 9000-Series Pink EQ, SSL Compressor, BUS-4000 Stereo Bus Comp, SSL Gate / Expander, Master Output
- **API 500 Series:** 512C Preamp, 550A 3-Band EQ, 550B 4-Band EQ, 560 Graphic EQ, 565 Filter Bank, 525 Compressor, 527 Compressor, API Master Output
- **Neve Series:** 1073 Preamp, 1073 EQ, 1081 EQ, 2264 Compressor, 88RS Gate / Expander, Neve Master Output
- **Vintage FET / Tube / Tape:** FET-76 (1176), Pultec EQP-1B, Teletronix LA-2A, EL8 Distressor, dbx 902 De-Esser, dbx 160 Compressor / Limiter, Studer A800 Tape Deck, Fairchild 670 Vari-Mu

**Features:**
- Preset chains: Default SSL Strip, API 500 Console Rack, Neve Console Rack, 1073 + 1176 Vocal Strip, Pultec + 1176 Mastering Strip, Teletronix LA-2A + Pultec Chain, BUS-4000 Master Glue Chain, EL8 Distressor Drum / Mix, dbx 902 + LA-2A Vocal Chain, dbx 160 + 1073 Punch Chain, Studer A800 + 1073 Mastering, Fairchild 670 + Pultec Mastering, Vocal Presence, Drum Bus Punch, Mix Bus Polish (plus Reset All Flat)
- A/B comparison, mono/stereo operation and global bypass
- 1x / 2x / 4x oversampling
- Stereo sidechain key inputs (`Key L` / `Key R`)
- Rack state saved with the project via `@serialize`
- Procedural GUI with no external assets

### BTONE - Stuber A800
**Category:** Tape Machine Emulation  
**Controls:** Input Drive (-12 to +18 dB), Bias (-50% to +50%), HF Cal (-6 to +6 dB), Low Bump (0 to +6 dB), Wow & Flutter (0–100%), Output Trim (-18 to +18 dB), Tape Formula, Tape Speed, Bypass, Monitor Mode, Auto Gain, Preset, Power, Oversampling, VU Calibration and Tape Hiss.  
**Tape formulas:** Ampex 456, BASF 900, Quantegy GP9  
**Tape speeds:** 15 IPS, 30 IPS  
**Oversampling:** 1x, 2x, 4x  

**Presets (6):** Studio Master 30 IPS, Warm Mix Bus 15 IPS, Punchy Drum Bus 15 IPS, Clean Mastering GP9, Hot Analog Drive 456, Vintage Flutter Deck  

**Features:**
- Magnetic hysteresis core, pre/de-emphasis, head bump resonance, gap loss low-pass, transformer saturation and soft tape compression
- Stereo wow & flutter with transport inertia and program-dependent modulation
- Input/Tape monitoring, automatic gain compensation and calibrated VU metering (-18 / -14 dBFS)
- 100% procedural vector GUI with animated reels, VU meters and machined knobs — zero external image assets
- Full parameter automation

### BTONE - 80 Series
**Category:** British Console Channel Strip  
**Sections:**
- **Preamp:** gain (-80 to +10 dB), THD saturation trim, -20 dB pad and unity bypass
- **EQ:** 84-style HF shelf, sweepable mid, low shelf and HPF (50-300 Hz)
- **Compressor:** threshold, 1.5:1 to 6:1 ratio, makeup, five recovery settings, SC HPF and fast attack
- **Gate / Expander:** threshold, range, hysteresis, recovery, expander and inverse modes
- **TMT:** 72 console channels for unit-to-unit variance
- **Output:** fader, mute and polarity invert

### BTONE - Classic Console
**Category:** Channel Strip  
**Controls:** preamp model (SSL 4000 E, Neve 1073, API 512C, Trident A-Range, Helios 69), 4-band EQ with SSL/Neve/API/Trident/Helios voicings, compressor/limiter, routing matrix and soft clipper.

### BTONE - B4000 E
**Category:** British Console Channel Strip  
**Sections:**
- **Preamp:** line/mic gain, Flip, XFMR transformer saturation, -20 dB pad and polarity invert
- **Dynamics:** soft-knee VCA compressor and Expander/Gate with GR LEDs and stereo link
- **Filters:** HPF/LPF with sidechain routing
- **EQ:** 4-band parametric EQ with Black (242) and Brown (02) circuit modes
- **Output:** calibrated output fader

### BTONE - API 2500 Bus Compressor
**Category:** Stereo Bus Compressor  
**Controls:** threshold, attack (0.03-30 ms), 1.5:1 to 10:1 ratio, release (0.05-2 s plus VAR), knee, Thrust (NORM/MED/LOUD), feedback/feedforward type, 0-100% L/R link, link filter shape, auto/manual makeup, mix, VU source and headroom trim.

### BTONE - BUS-4000
**Category:** Bus Compressor  
**Controls:** threshold, attack (0.1-30 ms), release (0.3 s / 0.6 s / 1.2 s / AUTO), 2:1 / 4:1 / 10:1 ratio, makeup, sidechain HPF (30-185 Hz), mix, bypass and power.

### BTONE - BUS-4000 Dual
**Category:** Dual-Mono Bus Compressor  
Same compressor engine as the BUS-4000 with fully independent left/right threshold, attack, release, ratio, makeup, SC filter and mix, plus stereo link or dual-mono operation.

### BTONE - dbx 160 Compressor / Limiter
**Category:** Compressor / Limiter  
**Controls:** threshold, 0-8 compression ratio, output gain, input gain, wet mix, collapse (over-compression), analog noise and 100 Hz sidechain HPF per channel.  
**Modes:** Stereo Link, Dual Mono and Mid/Side.

### BTONE - dbx 902 De-Esser
**Category:** De-Esser  
**Controls:** frequency (800 Hz - 8 kHz), range (0-20 dB), de-esser in/bypass and broadband or HF-only detection.

### BTONE - Distressor (EL8 Emulation)
**Category:** Compressor  
**Controls:** input, attack, release, output and mix, with 1:1 to 20:1 plus Opto and NUKE ratios.  
**Detector modes:** Flat, HP, Band Emphasis, HP + Band.  
**Audio modes:** Clean, HP, Dist 2, HP + Dist 2, Dist 3, HP + Dist 3.  
**DSP:** 2x oversampling, high-resolution mode and LED gain-reduction metering.

### BTONE - Fairchild 670
**Category:** Vari-Mu Compressor / Limiter  
**Controls (per channel):** input gain, threshold, six time constants, DC threshold/balance and meter mode (GR, input, output).  
**Global:** Left/Right or Lat/Vert operation, AGC stereo link, limiter in/bypass and power.

### BTONE - FET-76
**Category:** FET Compressor  
**Controls:** input, output, attack, release, 4:1 / 8:1 / 12:1 / 20:1 and all-buttons ratio, meter (GR, +8, +4, off) and zero calibration.  
**DSP:** 2x oversampling with soft saturation.

### BTONE - Neve 33609
**Category:** Compressor / Limiter  
**Per channel:** independent compressor (threshold, 1.5:1 to 6:1 ratio, recovery, gain, slow/fast attack) and limiter (threshold, recovery, slow/fast attack).  
**Global:** dual mono or stereo link, bypass and power.

### BTONE - Pultec EQP-1B
**Category:** Passive Tube EQ  
**Controls:** low boost and attenuation (20/30/60/100 Hz), high boost with bandwidth, high frequency (3-16 kHz), high attenuation with frequency select, input/output gain and tube drive.

### BTONE - Teletonex B-2A
**Category:** Optical Compressor  
**Controls:** gain, peak reduction, compress/limit mode, gain-reduction / +10 / +4 metering and R37 gain strap trim.  
**DSP:** 2x oversampling with program-dependent optical release.

### BTONE - Darkchild-67
**Category:** Compressor / Vari-Mu  
**Channels:** Dual mono, stereo linked, Left/Right and Lat/Vert (Mid/Side)  
**Controls (per channel):** Input Gain, Threshold, Time Constant (1-6), DC Bias (knee)  
**Global:** AGC Mode, Link Mode, Sidechain HPF, Dry/Wet Mix

**DSP:**
- Feedback (vari-mu) topology like the real Fairchild 670
- Peak detector with two-stage program-dependent release
- Smooth-knee progressive gain reduction curve (no hard threshold)
- 6386 tube coloration with bias shifting as gain reduction increases (even harmonics grow with compression)
- Input/output transformers with soft cubic saturation
- Mid/Side and stereo-linked operation for mastering and bus work

---

## 🔧 Requirements
- **Reaper** v6.0+ (JSFX support)
- **ReaPack** (for auto-updates)

---

## 📄 License

Copyright (C) 2026 Bryan Durán Badilla (BTONE).

This project is **free and open-source software** released under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). The complete license text is available in the [`LICENSE`](LICENSE) file.

You are free to:

- **Use** the plugins for any purpose, including commercial use.
- **Study** the source code and adapt it to your needs.
- **Share** the plugins with others.
- **Modify** the plugins and distribute your improved versions.

These freedoms are protected by copyleft: if you distribute the plugins or a modified version, you must do so under the same GPLv3-or-later license and make the corresponding source code available. The software is provided **without any warranty**, without even the implied warranty of merchantability or fitness for a particular purpose. See the `LICENSE` file for the full terms.

Each plugin file includes the GPLv3 notice and the SPDX identifier `GPL-3.0-or-later` in its header.

---

## 👨‍💻 Author
**BTONE** — Bryan Durán Badilla  
📧 bryandev1986@gmail.com | bduranb1986@gmail.com

---

## 🔄 Updates
When installed via ReaPack, updates appear automatically in **Extensions → ReaPack → Update packages**.

---

*Made with ❤️ for engineers and guitarists who demand professional tone in Reaper*
