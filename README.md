# Flora Harmonica — Flower of Life Tone Synthesizer

**[Launch the instrument](https://aggredicus.github.io/Flower-of-Life-Tone-Synthesizer/)** · v1.3.1 Resonance Studio Edition

An interactive, polyphonic browser instrument inspired by Áureo Puerta Carreño's *The Secret Pattern of Music*. Explore pitch-class relationships on a Flower of Life lattice, play chords, audition world scales, and record a complete configured sequence with synthesized audio.

## Quick start

- Open the site above (once GitHub Pages is enabled), or download and open `index.html` in a modern browser.
- Choose **Play** to tap, hold, or slide across cells; multiple touches can create chords. Choose **Pan** to move or pinch-zoom without triggering notes.
- Select a scale or colored interval ray, set tempo, duration, root, tuning, and voice, then press **Auto play**.
- Choose **Record one loop → Export video** for square, vertical, or landscape video with synthesized audio. Use **Panic** to silence all notes.

## Resonance Studio (v1.3)

The live instrument and one-loop video exporter now share an audio engine based on Web Audio. **19 acoustic-inspired modeled voices** include the five original sounds and singing bowls, crystal bowls, gong, chimes, flute, bansuri, cello, violin, horn, clarinet, tanpura, sitar, piano and wordless choir. These are additive timbre models, not recordings or claims of orchestral realism.

The studio provides 19 sound controls: attack, decay, sustain and release multipliers; spectral tilt, vibrato depth, partial detune, body resonance strength/frequency, filter cutoff/Q, saturation drive, low/high shelf EQ, room mix/decay, stereo pan width, compression threshold/ratio. Custom partials accept up to 16 ratio:amplitude:decay tuples; zero decay means a sustained partial. Per-note settings affect newly triggered notes; mixer settings update the live graph. A 4096-point FFT shows mixed-output spectrum, approximate harmonic magnitudes around the last live note, and peak/RMS in dBFS. These are not isolated spectral measurements or true-peak/LUFS measurements.

Signal path: partial or sample sources → envelope → low-pass → body resonator → stereo pan → master level → 4× oversampled saturation → EQ → dry/convolution room mix → compressor → soft peak shaper → output gain/analyzer. The deterministic synthetic room response is not an acoustic room recording. The emergency Panic control stops score playback and mutes the live output; the next note reopens it. Automatic playback uses short release times for rhythmic articulation. A short end fade keeps offline scale audio within its configured loop length, at the cost of truncated room tails.

### Real recorded instruments

Download appropriately licensed recordings, e.g. [VSCO 2 Community Edition](https://versilian-studios.com/vsco-community/) or [Versilian Community Sample Library](https://github.com/sgossner/VCSL), both CC0. Extract the WAV samples and import a group of pitches for one instrument at a time. Prefer filenames such as `cello_C3.wav`, `cello_G3.wav`; use fallback MIDI root for files without a note name. The sampler chooses the nearest recorded pitch and adjusts playback rate to the requested frequency. Optional middle-section looping is approximate; it does not use authentic loop markers or articulations. Browser decoding support varies. Sample imports stay in memory in this tab; no recording data is sent to a server, and no samples are bundled. Limits: eight banks, 96 files/100 MB compressed input per bank, 128 MB total decoded sample memory. For genuinely orchestral realism, a complete multisampled library, velocity layers, round robins, articulation switching and carefully prepared loops are still needed.

### ChatGPT composition workflow

Open Composer → Copy AI prompt. Ask ChatGPT for original music in the Flora score format, paste the JSON into Composer, then Play score, Save JSON, or Export WAV (48 kHz stereo, 24-bit PCM). No API key is needed: this is an explicit import/export workflow, not a live ChatGPT connection. An original four-track example, Still water, is included. Scores use the same engine as manual notes; they are rendered offline before playback, with a six-second or longer release/room tail. A score file contains note and mix data, not sample recordings or studio presets.

See [score format and examples](SCORE_FORMAT.md). Composition for relaxation or meditation is a creative use, not a medical treatment or a claim of therapeutic efficacy.

### Verification status

The v1.3 source passed JavaScript syntax validation and 1,055 deterministic assertions against a modeled Web Audio API, including all 19 models, partial validation, bounded transfer curves, sample pitch selection, score bounds, loop frame length and WAV headers. Actual browser decoding, acoustic playback, CPU usage, recording codecs, and subjective instrument realism remain unverified in the network-isolated test environment. No independent listener or CI audio rendering was used.

## Two-handed modal performance (v1.2)

Use **Performance view** to hide the settings sidebar and give the playing surface more room. The large hexagonal pads on the left are modifiers, not pitches.

- **Click to toggle** checked: tap a modifier to latch it; tap it again (or Notes) to return to ordinary note playing. Unchecked: keep the left-thumb pad pressed while triggering roots with the right hand; releasing restores the prior selection.
- The Favorites bank includes Major, Phrygian dominant, Aeolian, Dorian, Lydian and Mixolydian. Browse banks/pages for the full existing scale library, 12 mother sequences, 25 chord shapes, 13 interval shapes and scale-degree chords. The Selected preset pad uses the current automatic-performance dropdown.
- A scale modifier plays its interval sequence from the touched root. The sequence normally completes after a tap. Enable **Repeat while held** to repeat while the right-hand pointer remains down. Moving to another root retriggers; different pointers can play independently, subject to the existing 32-voice cap. The tempo, note length, direction, cycles and gate controls apply.
- Chord and interval modifiers play their notes together until the right-hand pointer is released. Scale-degree shapes are generated by stacking alternate degrees of the current automatic scale, then are transposable from the tapped note; they are not restricted to the original tonic.
- **Geometry** displays the triangular dual graph of hexagonal cell centers. Tap a center for one note, an edge for its two endpoints or a triangle interior for its three vertices. At low zoom, the geometry selection automatically zooms in; if manually zoomed below the hit-testing threshold, only note centers are available.
- **Flower winding** retains the original note assignments. **Tonnetz** changes the geometry-only note assignment to (7q + 3r) mod 12: adjacent directions are fifths, minor thirds and major thirds, and its triangular faces are major/minor triads. The original 12 colored winding rays are suppressed in Tonnetz mode because they no longer represent the same pitch classes.
- **Program a sequence** accepts 1–32 comma-separated semitone offsets in the range −36 to +36, including fractional offsets. Choose whether to play them in sequence or together as a chord, then Assign custom pad. This permits custom pitch-class subsets and voicings beyond the supplied chord catalog.
- Root-triggered frequencies are computed as the touched root's frequency times the selected interval ratio. Extreme frequencies are octave-folded into 20–8000 Hz; highlights use the closest corresponding lattice pitch class, so octaves and microtones can share a cell. The original one-loop video exporter still records the automatic-performance dropdown, not a live improvisation.
- **Stop**, **Panic**, switching into Pan, and relevant settings changes cancel active triggered sequences. A complete one-shot continues when the triggering finger lifts; repeating sequences and sustained chords stop on release.

### Verification status

JavaScript syntax, scale/triad mathematics, and a simulated DOM/touch/audio integration were checked during development. A real-browser multi-touch, audible playback, and video-export regression pass on physical hardware remains outstanding.

## Features

- 3,601 playable lattice positions and 12 radial interval sequences.
- 136 presets, including seven diatonic modes, all ten Hindustani thaats, 72 Carnatic melakarta parent scales, and selected Japanese, Chinese and Arabic pitch collections.
- Eight tuning choices: 12-TET, 5-limit just intonation, Pythagorean, quarter-comma meantone, two fixed svara ratio models, custom śruti choices, and experimental 22 equal divisions.
- A separate rational 22-śruti ladder, Sargam labels and adjustable Sa frequency.
- Polyphonic synthesized voices, tempo and note length, register, direction, sustain, and automatic playback.
- 1080p-class video recording using Canvas, Web Audio and MediaRecorder, with MP4 or WebM depending on browser support.
- Self-contained HTML, CSS and JavaScript. No build step, API key, microphone, or external runtime dependencies.

## Musical geometry

Winding n contains 12n hexagonal cells; the cumulative number of noncentral cells is 6n(n+1). With 24 windings and one virtual central root, the lattice has 3,601 positions. The chromatic pitch class on a radial path is (p + ks) mod 12, with signed interval s between -5 and +6 semitones. Its pitch-class cycle has length 12/gcd(12, |s|), with unison repeating after one step. For fifths, -5 is equivalent to +7 modulo 12.

The alternate tuning models assign frequencies to pitch classes without changing the geometry; microtonal pitches may share a visual cell. Register folding keeps the winding playable within an audible pitch range.

## Musical references and limitations

- [The Secret Pattern of Music](https://thesecretpatternofmusic.com/) — geometric inspiration.
- [22-śruti ratio ladder](https://oeis.org/A319727) — one theoretical reconstruction.
- [Hindustani thaats](https://musicsheets.in/thaats)
- [Melakarta parent scales](https://www.cloudatelier.live/tools/raga-scales)
- [Hirajoshi scale form](https://worldscalesatlas.com/scales/hirajoshi/)
- [MaqamWorld](https://www.maqamworld.com/en/maqam.php)

Fixed pitch collections are educational abstractions, not complete raga or maqam performance practices. Equal 22 divisions is experimental, not a claim about traditional Indian tuning. Video recording duration can differ slightly from the mathematical loop duration because of browser encoding and frame boundaries. Codec support and touch/audio performance vary by device.

## Hosting

GitHub Pages: Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. The `.nojekyll` file permits direct static hosting. No GitHub Actions workflow is required for branch-based publishing.

## Development

The current release is entirely contained in `index.html`. Test playback, panning, multi-touch, tuning changes, panic, automatic transport and exported audio/video before releasing changes. The v1.2 modal controls extend the original v1.1 browser prototype without external runtime dependencies.

### Mobile landscape (v1.3.1)
On narrow touch devices, portrait shows a rotate screen. Turn the device or choose **Enter landscape fullscreen** to request native landscape locking. Browser support varies; enable device auto-rotate if the lock is denied. **Continue in portrait (accessibility)** bypasses the rotate screen. Landscape opens in performance view with a scrollable thumb rail and **Settings** toggle. Rotating back to the portrait gate stops active playback/recording. Desktop layouts are unchanged. Canvas sizing and orientation transitions passed 21 simulated assertions; physical-device/browser verification remains outstanding.
