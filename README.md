# DAW Universalis

**Make music with the orbital rhythms of the seven classical planets.**

[![Play the live demo](https://img.shields.io/badge/PLAY-Live_demo-6950b5?style=for-the-badge)](https://aggredicus.github.io/DAW-Universalis/)

**[Launch DAW Universalis →](https://aggredicus.github.io/DAW-Universalis/)**

DAW Universalis (also called **ORBITAL / beat lab** in the interface) is a mobile-friendly, single-file digital audio workstation and step sequencer inspired by *Musica Universalis*, the Music of the Spheres. It transforms astronomical orbital periods into playable pitches and combines them with synthesized Indian-inspired instruments and electronic percussion.

No account, installation, sample downloads, or external audio libraries are required. The current application is v1.5.

## Quick start

1. Open the [live demo](https://aggredicus.github.io/DAW-Universalis/) in a modern browser.
2. Tap **Play** to hear the default **Tabla & strings** pattern, or tap a performance pad to play a single note.
3. Try **Register → Chaldean · audible ascent** to hear the low planets more clearly. The default **+33 octaves** places Venus at approximately 442.457 Hz while preserving the exact orbital frequency ratios.
4. Under **Melodic instruments**, choose a sound for all notes together or assign a different instrument to each planet.
5. Tap colored squares in the step sequencer to add or remove notes and drum hits.
6. Adjust tempo, swing and volume while the pattern loops. Press **Stop** to silence playback.
7. Use **Save project** to keep an editable JSON file or **Export WAV** to create an audio file.

> Start at a comfortable listening volume. Very low pitches may be inaudible on phone speakers; turning up the volume is not the solution. Use the register or individual octave controls instead.

## Performance pads and instruments

The melodic pads follow the traditional Chaldean order: Saturn, Jupiter, Mars, Sun, Venus, Mercury and Moon. Tap or hold a melodic pad to play its note and select its track for editing. Hold several melodic pads simultaneously to play chords, or sustain a drone with one finger while playing another note with a different finger. Release each pad to fade just its note. On desktop, hold multiple note shortcut keys for the same effect (subject to keyboard rollover). Stop silences all held and sequenced notes. The percussion bank provides eleven dedicated drum tracks; each may be reassigned to any of the thirteen percussion sounds.

### Perpetual sustain (latch mode)

Check **Perpetual sustain** above the performance pads. Tap any melodic pad (or press its keyboard shortcut) once to sustain the tone without holding it; tap or press the same note again to release it. Multiple notes can remain latched together. Active pads are highlighted. Uncheck the box to release latched notes and return to normal hold-to-play mode. **Release held notes** releases manual voices without interrupting the sequencer, and **Stop** silences everything. The mode starts off on reload and no active sounds are restored. Changing scale or register, leaving the page, or losing window focus releases held sounds. Instrument changes apply to newly triggered notes; release and retrigger existing drones to hear the new instrument. Percussion and sequencer steps remain one-shot.

### Sustained performance

All 16 melodic instruments support hold-to-play with a short release fade. Plucked and struck sounds use a quieter sustained tail, while winds, reeds and bowed voices sustain more strongly. This is an expressive synthesis feature rather than a physical model of indefinite string vibration. Percussion and programmed sequencer steps remain one-shot hits. You can play sustained chords over the running sequencer; manual performance is not recorded into the grid or captured by the existing pattern-only WAV export. Releasing a pointer, losing focus, or leaving the page clears held notes. A maximum of 12 simultaneous held inputs limits synthesis load.

### Assign instruments

- **Set all melodic instruments:** choose one instrument to apply to all seven planetary tracks and both supplementary scale tracks. Percussion, tuning, volume, octave offsets and sequencer steps are unaffected.
- **Individual selectors:** choose any melodic instrument independently for each note. When different instruments are assigned, the global selector displays **Mixed instruments**.
- **Track editor:** tap a pad or sequencer track name, then use **Instrument**, **Octave offset** (−2 to +2 for melodic notes), and **Track level**. Use **Audition** to hear the selected track.
- **Apply Indian-inspired palette:** restore the predefined mixed melodic instrument assignments.

### Sound library — 29 synthesized voices

| Family | Sounds |
| --- | --- |
| Indian-inspired strings | Sitar, Tanpura, Sarod, Veena, Santoor, Sarangi |
| Indian-inspired winds and reeds | Bansuri, Shehnai, Harmonium |
| Other melodic sounds | Celestial bell, Soft pluck, Sub bass, Pure tone, Glass mallet, Analog synth, Kalimba |
| Indian-inspired percussion | Tabla Na, Tabla Tin, Bayan Ge, Tabla Dha, Dholak, Mridangam, Manjira, Ghatam |
| Electronic percussion | Kick, Snare, Hi-hat, Clap, Shaker |

These voices are generated with Web Audio oscillators, harmonic partials, noise, envelopes and modulation. They are simplified acoustic inspirations, not recordings of real instruments.

## Programming the sequencer

The sequencer repeats a single 16-step bar in 4/4 time. Each step represents one sixteenth note.

- A filled square triggers the corresponding track on that step. Tap it again to remove the hit.
- Each group of four steps represents one beat. Steps 1, 5, 9 and 13 are the quarter-note beats.
- Use **1–8**, **9–16**, or **All** to choose how much of the grid is visible.
- Tap a track name to select and audition it. Use its **M** button to mute or unmute its sequenced hits.
- **Tempo:** 40–220 BPM. **Swing:** 0–60%, alternating the length of neighboring sixteenth notes. **Volume:** master output level.
- **Clear** removes the current pattern after confirmation. Loading another preset replaces the programmed steps but retains your instrument assignments and other settings.

Available presets: **Orbital groove**, **Slow constellation**, **Celestial house**, **Tabla & strings**, and **Empty pattern**.

### Try building your first beat

Load **Empty pattern**, set the tempo to 90 BPM and use the audible ascent register. Activate these steps (counting from 1):

| Track | Steps |
| --- | --- |
| Tabla Dha | 1, 9 |
| Bayan Ge | 3, 11 |
| Tabla Na | 5, 13 |
| Manjira | 7, 15 |
| Saturn | 1 |
| Jupiter | 1, 9 |
| Sun | 5, 13 |
| Venus | 4, 12 |
| Moon | 16 |

Press **Play**, then improvise on Mercury or Mars. Try assigning all the melodic voices to sitar, then change the Moon to bansuri. This is an illustrative original pattern, not a representation of a traditional tala.

### Desktop keyboard shortcuts

| Keys | Action |
| --- | --- |
| 1–7 | Saturn, Jupiter, Mars, Sun, Venus, Mercury, Moon (hold for sustain) |
| Q / W | Supplementary scale II / IV (hold for sustain, when enabled) |
| 8 / 9 / 0 | Kick / Snare / Hi-hat |
| A / S / D / F | Tabla Na / Tabla Tin / Bayan Ge / Tabla Dha |
| G / H / J / K | Dholak / Mridangam / Manjira / Ghatam |
| Space | Start or stop the loop when focus is not on a control |

## The planetary tuning

An octave doubles a frequency. For an orbital period T measured in days, the original pitch is calculated as:

```text
f = 2^N / (T × 86400)
N = 33 (default), or 32 (original register)
```

The Sun uses Earth's sidereal year to represent its apparent annual motion. The Moon uses its sidereal orbit around Earth, and the other five planets use their sidereal solar orbital periods. The order is traditional; these orbital periods are a modern astronomical convention, not a claim that the classical system used heliocentric orbital measurements.

The following values are calculated from the constants in the app (rounded for display). The nearest note and signed cents deviation are relative to twelve-tone equal temperament with A4 = 440 Hz.

| Planet | Period (days) | +33 octaves (Hz) | Nearest note | Cents | Default voice |
| --- | ---: | ---: | --- | ---: | --- |
| ♄ Saturn | 10759.22 | 9.240 | D-1 | +11.9 | Tanpura |
| ♃ Jupiter | 4332.589 | 22.947 | F♯0 | -13.3 | Sarod |
| ♂ Mars | 686.98 | 144.721 | D3 | -25.1 | Veena |
| ☉ Sun | 365.256 | 272.194 | C♯4 | -31.4 | Sitar |
| ♀ Venus | 224.701 | 442.457 | A4 | +9.6 | Bansuri |
| ☿ Mercury | 87.969 | 1130.177 | C♯6 | +33.2 | Santoor |
| ☽ Moon | 27.3217 | 3638.886 | B♭7 | -42.5 | Shehnai |

The pitches are mathematical sonifications, not literal sound recordings from space. The exact frequencies differ from conventional piano tuning; notes sharing a pitch class may still have different microtonal deviations.

### Scale / tuning

| Mode | Notes or behavior |
| --- | --- |
| Exact planetary (default) | Seven distinct orbital pitches; preserves their microtonal relationships under octave transposition |
| Planetary · 12-TET | Rounds each planetary pitch to the nearest equal-tempered note (C♯, D, F♯, A, B♭) |
| D harmonic major | D, E, F♯, G, A, B♭, C♯; adds E and G |
| D double harmonic major | D, E♭, F♯, G, A, B♭, C♯; adds E♭ and G |

The two D scales retain all seven planetary tracks in equal temperament and add two supplementary pads. They are compatible Western pitch collections, not complete models of Indian ragas.

### Register

- **+33 octaves (default):** doubles the original +32 frequencies, placing Venus at approximately 442.457 Hz. Saturn remains below the usual human hearing range; Jupiter is near its lower boundary.
- **Original +32 octaves:** retains the original register, where both Saturn and Jupiter are below the usual human hearing range.
- **Chaldean · audible ascent:** moves the planetary pitches by whole octaves to maintain ascending frequencies, beginning above 30 Hz.
- **One octave · C4–C5:** folds the seven planetary frequencies into one octave for compact melodic playing.

Individual octave offsets multiply or divide each melodic frequency by powers of two. The original register is a new-project default; reopening an existing project preserves its saved register. In the two full D-scale modes, supplementary notes use their own base pitches.

## Save, share and export

| Control | Result |
| --- | --- |
| Local autosave | Keeps the current project in the browser's local storage where available |
| Save project | Downloads an editable JSON project with tuning, tempo, voices, levels, mutes and steps |
| Open project | Imports a previously saved compatible JSON project |
| Export WAV | Renders four repetitions of the current bar plus a release tail as 44.1 kHz, 16-bit mono PCM audio |

The WAV is a mixed audio export, not separate stems or an editable project. Keep the JSON if you want to edit the composition later. Local storage is browser- and origin-specific, so download a backup before changing browsers or clearing site data.

## Run offline or develop locally

Download [index.html](https://github.com/Aggredicus/DAW-Universalis/blob/main/index.html) using GitHub's download/raw file controls, then open the saved HTML in a modern browser. Some mobile file viewers cannot run Web Audio; use a full browser or the hosted demo instead.

Alternatively, clone the repository:

```sh
git clone https://github.com/Aggredicus/DAW-Universalis.git
cd DAW-Universalis
python -m http.server 8000
```

Open http://localhost:8000 in your browser. Python is optional and only used here to serve the file locally; the app itself is HTML, CSS and JavaScript. There is no build step. The hosted page does not require an internet connection for synthesis after loading, but guaranteed offline reopening requires saving the standalone HTML.

### Troubleshooting

- **No audio:** tap Play or a pad to unlock browser audio; check the master and track volume. Try a recent Chrome, Firefox, Edge or Safari version with Web Audio support.
- **Saturn/Jupiter are too quiet:** select audible ascent or raise the octave offsets; a phone speaker cannot reproduce very low fundamentals reliably.
- **A menu does not open:** open the live link in your regular browser rather than a restricted in-app preview; reload if necessary.
- **Changes are missing after an update:** reload the page, check the version label and note that saved settings are restored automatically.
- **Project not restored:** use Open project with a saved JSON file. Private browsing or blocked storage can prevent autosave.

## Repository and contribution

The application lives in `index.html`. GitHub Pages uses the existing [static deployment workflow](https://github.com/Aggredicus/DAW-Universalis/actions/workflows/static.yml), triggered by pushes to `main`.

Issues and pull requests are welcome. Please include your browser, device, application version, reproduction steps and expected behavior when reporting bugs. Avoid sharing private project data.

## License

Distributed under the GNU General Public License, version 3. See [LICENSE](LICENSE) for the full text.
