# Development Log — Neon Runner Audio Lab

## Stage 1: v1.0 Baseline (`Neon Runner Audio Extractor`)
- **Initial Concept**: Built as a single-file WebAudio playground to prototype and extract procedural synthwave loops for an arcade runner game.
- **Core Features**:
  - Four synthesis layers (`base`, `bass`, `arp`, `drums`) with 6 waveform/envelope variants each.
  - Three hardcoded 8-note frequency arrays (`tracks`) with probabilistic switching.
  - `setInterval`-based step loop with `bpm`, `density`, and `chaos` parameters.
  - Live `generateCode()` exporter serializing `audioSys` methods and config into a copyable JS object.

---

## Stage 2: Technical Audit & Bottleneck Identification
Reviewing v1.0 against real-world WebGL/WebGPU game loop constraints surfaced several architectural limits and bugs:
1. **Main-Thread Timing Jitter**: `setInterval(() => this.tick(), 60000 / this.bpm)` coupled audio triggers to main-thread timer drift and read `ctx.currentTime` at callback execution time, causing audible stutter at high BPMs or heavy frame drops.
2. **Audio-Thread GC Pressure**: `playSnare()` and `playHiHat()` allocated and filled a brand new `AudioBuffer` on every single drum hit and started buffer sources without calling `.stop()`.
3. **Unprotected Summing Bus**: Voices routed straight to `masterGain -> ctx.destination`, causing digital clipping when multiple layers and high resonance variants stacked.
4. **Static Harmony**: `bass` stayed locked to `track[0] / 2` regardless of melodic contour, and the 3 static 8-note arrays limited replayability.
5. **Layout Thrashing & UI Desync**:
   - `updateVisualizer()` forced synchronous layout reflow (`void el.offsetWidth`) inside the audio tick loop.
   - `#bpm-display` remained stuck at `"300 BPM"` after live slider edits or `randomizeState()`.
   - `syncUI()` omitted the chaos slider and readout.
   - `copyCode()` relied solely on deprecated `document.execCommand('copy')`.

---

## Stage 3: v2.0 Upgrade & Refactor
Upgraded `index.html` while keeping it 100% self-contained with zero external audio assets or runtime dependencies and maintaining full export parity in `generateCode()`.

### Completed Changes
- **Lookahead WebAudio Scheduler**:
  - Replaced `setInterval` with `scheduler()` (`lookaheadMs = 25`, `scheduleAheadTime = 0.1`, `nextNoteTime`, `schedulerTimer` via `setTimeout`).
  - Updated `scheduleNote(step, t)` to pass exact future WebAudio timestamps `t` into every instrument method.
  - Added beat-safe `restartInterval()` clamping so live BPM changes never skip or double-trigger beats.
- **Master Limiter & Procedural Space FX**:
  - Inserted a `DynamicsCompressorNode` master limiter (`-6 dB` threshold, `20:1` ratio, `2ms` attack) before `masterGain`.
  - Built a procedural stereo `ConvolverNode` reverb (1.6s decaying stereo noise IR) and damped `DelayNode` feedback bus (`fxSendGain` / `fxReturnGain`) with selective sends from `base` and `arp` plus a live `SPACE FX` slider.
- **Scale & Chord-Progression Engine**:
  - Added 12 chromatic keys, 5 modes (`minor`, `dorian`, `phrygian`, `harmonicMinor`, `minorPentatonic`), a 4-bar chord progression generator, 16-step `pattern` / `arpPattern` synthesis, and `euclidean()` drum pattern generation.
  - Preserved `tracks` and added a `Classic Tracks` / `Scale Engine` switcher for backward compatibility.
  - Added a `GENERATE NEW TUNE` button that rolls progressions and rhythms seamlessly during live playback.
- **Game-State Reactive Hooks**:
  - Implemented `setIntensity(level)` (`0.0–1.0`) and `setBoostMode(active)` on `audioSys` and included both in `generateCode()`, along with Advanced Settings UI controls for live auditioning.
  - Guarded all UI hooks (`visualize`, `queueVisualizer`, `syncUI`, `generateCode`) inside `audioSys` with `typeof ... === 'function'` checks so exported snippets run safely outside the lab UI.
- **Bug Fixes & Optimization**:
  - Pre-allocated a reusable 1.0-second `noiseBuffer` in `init()` and added explicit `noise.stop(t + dur + 0.02)` in snare/hi-hat voices.
  - Replaced synchronous `offsetWidth` reflow with an `rAF`-driven `queueVisualizer` / `flushVisualizer` queue synchronized to `ctx.currentTime` and added a 16-step LED bar.
  - Fixed `#bpm-display`, `#input-chaos`, `#chaos-val`, and all new controls in `syncUI()` and `updateBPM()`.
  - Upgraded `copyCode()` to async `navigator.clipboard.writeText()` with a `document.execCommand('copy')` fallback.
