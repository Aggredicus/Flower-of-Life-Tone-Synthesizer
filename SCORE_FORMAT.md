# Flora score v1

Strict JSON, not JavaScript. Paste into Composer or load a JSON file. Example:

```json
{
  "version": 1,
  "title": "Quiet dawn",
  "bpm": 60,
  "rootHz": 261.625565,
  "pitchMode": "instrument",
  "tracks": [
    {"voice":"bowl","gain":0.6,"pan":-0.2,"notes":[[0,0,4,0.7],[4,7,4,0.6]]},
    {"voice":"cello","gain":0.4,"pan":0.2,"notes":[[0,-12,8,0.55]]}
  ]
}
```

- `version`: required integer 1.
- `title`: required string, <=120 characters.
- `bpm`: 30–240 quarter notes per minute.
- `rootHz`: optional tonic frequency, 20–2000 Hz. Omit to use the current key/Sa.
- `pitchMode`: optional "instrument" (current tuning, default) or "equal" (12 equal semitones, including fractional offsets).
- `tracks`: 1–8 tracks. Each uses a voice ID, optional gain 0–1 (default .7), optional pan -1 to +1 (default 0), and note arrays.
- Each note: `[startBeat, semitoneOffset, durationBeats, velocity]`. Offset −48 to +48, fractional values allowed. Start >=0, duration .05–64 beats, velocity 0–1 (default .7). Max 768 notes, 24 simultaneous notes by nominal note duration, and 180 seconds of scored music before tail.
- Voice IDs: sine, bell, harp, organ, reed, bowl, crystal, gong, chime, flute, bansuri, cello, violin, horn, clarinet, tanpura, sitar, piano, choir. Loaded sample banks use sample1 through sample8; the user must import the matching bank in the current tab.
- A 6-second tail is added for release/reverb. Studio settings, imported samples and exact current tuning choices are not embedded in the JSON.
- Export is 48 kHz stereo 24-bit PCM WAV. Video export remains for automatic scale loops, not multitrack scores.

## Example request for ChatGPT

Compose an original 90-second piece for a contemplative soundscape using Flora score version 1. Use bowl, tanpura, bansuri and cello, a Dorian pitch collection, a gentle tempo and sparse voicing. Return valid JSON only, with exact beat positions, note durations, semitone offsets and velocities. Keep at most 24 simultaneous notes and 768 total notes. Avoid claims of medical effects.

## Sample note naming

Import real recordings from a licensed library. A filename such as cello_C3.wav determines root MIDI 48; if no note token exists, the fallback root is used. The sampler currently has nearest-pitch selection and approximate sustain looping, not a full SFZ implementation.
