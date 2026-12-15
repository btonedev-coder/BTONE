# BTONE Effects Collection for Reaper

Professional audio effects plugins developed by **BTONE** (Bryan Durán Badilla), designed for Reaper and installable via **ReaPack**.

All plugins are native JSFX (EEL2): zero-latency processing, resizable custom GUIs and full parameter automation.

## 📦 Plugins Included

### Guitar & Multi-FX

| Plugin | Type | Description |
|--------|------|-------------|
| **BTONE - Tronboard** | Multi-FX Pedalboard | 12 serial slots and 46 effects across 6 categories (Dynamics, Drive, Amps, Cabs, Modulation, Delay/Reverb) |
| **BTONE - SplitBoard MultiFX** | Multi-FX / Parallel Rig | 10 serial slots plus 2 parallel paths of 4 slots, 46 effects, 10 preset banks and blend/duck/spread |
| **BTONE 73 DRIVE** | Overdrive / Preamp | Neve 1073-style preamp with transformer emulation, tilt EQ, soft clipping, Hi-Gain & Bright switches |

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
Proprietary - Free for personal use. Contact for commercial licensing.

---

## 👨‍💻 Author
**BTONE** — Bryan Durán Badilla  
📧 bryandev1986@gmail.com | bduranb1986@gmail.com

---

## 🔄 Updates
When installed via ReaPack, updates appear automatically in **Extensions → ReaPack → Update packages**.

---

*Made with ❤️ for engineers and guitarists who demand professional tone in Reaper*
