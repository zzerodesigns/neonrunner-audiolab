# Neon Runner Audio Lab

A zero-dependency, single-file procedural synthwave sequencer and WebAudio code exporter built for browser games. Dial in synthwave grooves live in the browser, then copy the generated `const audioSys = { ... };` object directly into any HTML5 Canvas, WebGL, or WebGPU project with zero external audio files or build steps.

---

## Purpose & Concept

Game prototypes and arcade runners often stall on audio asset pipelines—searching for loopable stems, balancing MP3 decode delays, or wiring external audio libraries. **Neon Runner Audio Lab** solves this by treating music as a self-contained, deterministic-friendly JavaScript object powered purely by the browser's native Web Audio API.

Everything inside the lab mirrors the exact runtime object it exports. When you tweak tempo, scale, chord progressions, layer timbres, Space FX wet mix, or game-reactive parameters, `generateCode()` serializes the live state and synthesis methods into a drop-in `audioSys` object ready to run standalone in your game loop.

---

## Technical Specifications

### 1. Sample-Accurate Lookahead Scheduler
- **Architecture**: Uses the Web Audio two-clock lookahead pattern (`lookaheadMs = 25`, `scheduleAheadTime = 0.1`) driven by `setTimeout` and anchored to `AudioContext.currentTime`.
- **Precision**: Every voice (`playBaseNote`, `playBassNote`, `playArpNote`, `playKick`, `playSnare`, `playHiHat`) receives the exact future hardware timestamp `t`, eliminating frame-rate jitter during heavy rendering loops.
- **Live Tempo Changes**: `restartInterval()` adjusts `nextNoteTime` safely against `ctx.currentTime` and the new step duration (`60 / effBpm`), preventing skipped or double-triggered beats when BPM changes live.

### 2. Signal Routing, Master Limiter & Procedural Space FX
- **Protective Master Limiter**: A `DynamicsCompressorNode` (`threshold: -6 dB`, `knee: 0`, `ratio: 20:1`, `attack: 2ms`, `release: 80ms`) sits directly ahead of `masterGain -> ctx.destination` so stacked voices never hard-clip.
- **Zero-Asset Space FX Bus**:
  - **Stereo Convolution Reverb**: Synthesizes a 1.6-second exponentially decaying stereo white-noise impulse response (`decay = 2.8`) in JS at `init()`.
  - **Damped Feedback Delay**: A `DelayNode` (`0.27s`) routed through a `3200 Hz` lowpass filter with `0.32` feedback.
  - **Selective Sends**: `base` (stronger on `pluck` / `pad`) and `arp` (stronger on `glass` / `harp`) feed `fxSendGain`, returned through `fxReturnGain` controlled by `fxMix` (`0.0–1.0`).
- **GC-Free Percussion Noise**: `init()` pre-allocates a single 1.0-second white-noise `AudioBuffer` (`noiseBuffer`) reused across all snare and hi-hat triggers with explicit `noise.stop(t + dur + 0.02)` scheduling.

### 3. Scale & Chord-Progression Engine
- **Chromatic Keys & Modes**: Supports all 12 chromatic keys (`A`–`G#`) across 5 synthwave-oriented scales:
  - `minor` (Natural Minor)
  - `dorian`
  - `phrygian`
  - `harmonicMinor`
  - `minorPentatonic`
- **4-Bar Harmonic Motion**: `generateTune()` rolls a 4-bar chord progression (e.g. `i · VI · iv · v`), deriving:
  - `chordRoots`: 4 dynamic sub-octave bass root frequencies (`playBassNote` follows bar changes).
  - `pattern`: 16-step melodic sequence anchored to chord tones and scale passing notes.
  - `arpPattern`: 16-step upper-octave chord arpeggiation.
  - `drumPattern`: 16-step kick, snare, and hi-hat patterns combining classic 4/4 anchors with Euclidean (`euclidean(steps, pulses, rotate)`) variations.
- **Backward Compatibility**: Retains the original `tracks` array and `currentTrackIdx`, selectable via `useScaleEngine = false` (`Classic Tracks` mode in the UI).

### 4. Four-Layer Synthesis Matrix
Each layer can be toggled independently, randomized (`🎲`), level-balanced, and switched across 6 synthesized timbres:

| Layer | Role | Variants |
| :--- | :--- | :--- |
| **CORE MELODY (`base`)** | Main lead & pads | `saw`, `square`, `sine`, `detuned`, `pluck`, `pad` |
| **SYNTHWAVE BASS (`bass`)** | Chord-root low end | `retro`, `sub`, `warm`, `analog`, `punch`, `dark` |
| **NEON ARPS (`arp`)** | Upper harmonic motion | `triangle`, `sine`, `square`, `glass`, `bit`, `harp` |
| **CYBER DRUMS (`drums`)** | Procedural percussion | `standard`, `heavy`, `glitch`, `lofi`, `vapor`, `trap` |

### 5. Game-State Reactive Hooks
Designed to be called directly from game logic without altering or mutating pattern data:
- `audioSys.setIntensity(level)` (`0.0–1.0`): Dynamically scales effective note density and lowpass filter cutoff brightness across melody, bass, and arp voices.
- `audioSys.setBoostMode(active)` (`boolean`): Engages high-energy overdrive—boosting filter brightness, adding driving off-beat bass/octave arps, lifting effective pacing by 10%, and temporarily activating `arp` and `drums` (restoring prior layer toggles cleanly when disabled).

---

## Game Integration Example

Paste the exported `const audioSys = { ... };` block from the bottom panel into your game script, then wire it to user input and game state:

```js
// Start audio inside a user gesture (click / keydown)
window.addEventListener('pointerdown', () => {
    audioSys.startMusic();
}, { once: true });

// Scale tension dynamically with speed, combo, or enemy proximity
audioSys.setIntensity(playerSpeedRatio); // 0.0 to 1.0

// Trigger overdrive during nitro / fever / boss phases
audioSys.setBoostMode(player.isBoosting);

// Roll a fresh procedural tune between levels
audioSys.generateTune();
```

---

## Architecture & UI Design

- **Single-File Studio (`/index.html`)**: All HTML, CSS, synthesis, sequencer logic, and code generation live in one portable HTML document (only `Orbitron` webfont is referenced externally, with clean system fallbacks).
- **Reflow-Free Visualization**: Step LEDs and the frequency/bar readout queue timestamps during lookahead scheduling and flush on `requestAnimationFrame` synchronized to `ctx.currentTime`, avoiding synchronous DOM layout reflows.
- **Clipboard Export**: `copyCode()` uses `navigator.clipboard.writeText()` with a `document.execCommand('copy')` fallback for sandboxed iframes or older browsers.
