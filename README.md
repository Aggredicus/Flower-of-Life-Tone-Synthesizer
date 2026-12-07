# Flora Harmonica — Flower of Life Tone Synthesizer

**[Launch the instrument](https://aggredicus.github.io/Flower-of-Life-Tone-Synthesizer/)** · v1.1 World Music Edition

An interactive, polyphonic browser instrument inspired by Áureo Puerta Carreño's *The Secret Pattern of Music*. Explore pitch-class relationships on a Flower of Life lattice, play chords, audition world scales, and record a complete configured sequence with synthesized audio.

## Quick start

- Open the site above (once GitHub Pages is enabled), or download and open `index.html` in a modern browser.
- Choose **Play** to tap, hold, or slide across cells; multiple touches can create chords. Choose **Pan** to move or pinch-zoom without triggering notes.
- Select a scale or colored interval ray, set tempo, duration, root, tuning, and voice, then press **Auto play**.
- Choose **Record one loop → Export video** for square, vertical, or landscape video with synthesized audio. Use **Panic** to silence all notes.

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

The current release is entirely contained in `index.html`. Test playback, panning, multi-touch, tuning changes, panic, automatic transport and exported audio/video before releasing changes. The original v1.1 browser prototype was imported unchanged.
