### Audio: the Audio Studio, the game mixer and sound in scenes (v0.1.80)

Sound and music are made inside the project and play through the engine's own mixer (`src/audio/`; research:
`docs/specs/Audio Engine, Studio and Interactive Music Feature Research.pdf`). Source files (wav, mp3, ogg, flac) are only
imported; the game never ships them.
- **Sound projects** (`.tsound`, JSON with the sample data inside, usually `Assets/Audio/`): a pool of samples (48 kHz float,
  imported and resampled), a channel rack (samplers playing a sample by key, one-shot for drums; two-oscillator synths with a
  filter, envelopes and glide), patterns (notes on channels: the step sequencer and the piano roll are two views of them), the
  playlist (tracks of audio and pattern clips in beats, with gain, pan, pitch, offset, fades and crossfades), the mixer (inserts
  with volume, pan, routing and up to 8 effects each: eq, compressor, limiter, delay, chorus, distortion, filter, reverb, gain;
  automation on volumes, pans, filter cutoffs and effect parameters), the output (bus, volume, loop points, tail, codec, a target
  loudness, 3D settings) and interactive music (below). Samples never change: every edit makes a new one, so undo is exact.
- **The Audio Studio tab** (Window > Audio Studio, double-click a `.tsound`, or Studio on an Audio Source; a tab beside Scene /
  Game, laid out like a DAW): toolbar (New / Open / Save, pattern or song mode, play, stop, record, tempo, time signature, snap,
  Select / Draw / Slice / Delete tools, loop, undo / redo, master meter); browser (the pool, patterns, project sounds; Import,
  drag samples and patterns onto the playlist or files from the Files panel); playlist (waveforms, drag to move, edges to trim,
  corner handles to fade, Ctrl-drag copies, right-click deletes, Shift-drag on the ruler sets the loop, M / S / R per track);
  bottom tabs: clip details (+ crossfade with the next clip), channel rack, piano roll, mixer (strips with meters, effects and
  their parameters), sample editor (select a range: crop, cut, silence, fades, reverse, normalize, -16 LUFS, gain, trim
  silence, mono / stereo, time stretch, pitch shift, tune to a note, copy, slice at hits or evenly into a pattern, analyze),
  music, output (bake preview, export wav). Recording takes the default input onto the armed track at the playhead (10 minutes at
  most). Space plays, Ctrl+Z / Ctrl+Y undo and redo, Ctrl+S saves. The studio plays through the game mixer, so it sounds as the
  game will.
- **Interactive music** (a project with music enabled): layers (groups of tracks that fade in over an intensity range 0..1),
  segments (named bar ranges, looping or not), transitions between segments (`now`, `beat`, `bar` or `end` of the segment, a
  crossfade in beats, an optional stinger) and cues (named beats scripts hear as events). Layers bake as separate stems.
- **The game mixer**: WASAPI shared mode, 48 kHz float stereo in 256-frame blocks on its own thread; 64 real voices (the rest go
  virtual and keep time); buses master, music, sfx, ambience, voice (ducks music and ambience) and ui; snapshots that move bus
  levels together (default, pause, underwater, interior, or a script's own); a limiter on the master; momentary and short-term
  loudness meters. 3D voices are heard from the main camera: distance roll-off (inverse, linear or log), equal-power panning,
  Doppler, cones, occlusion (a ray to the listener through the physics world muffles and quiets a voice behind walls) and the
  reverb of the Audio Zone the listener is in (a feedback delay network; presets room, hall, cave, street, alley, forest, plain,
  underwater, interior, tunnel, cathedral). The editor pauses the game's sounds with Pause and stops them with Stop.
- **Audio Source component** (`audio_source`; Create > Audio > Audio Source, Inspector > Add Component; MCP `update_entity
  audio_source={...}`, null removes; keys `sound`, `enabled`, `playOnStart`, `loop` -1 the sound's own | 0 | 1, `volumeDb`,
  `pitch` semitones, `bus` "" the sound's own, `spatial`, `minDist` / `maxDist` (-1 the sound's own), `reverbSend`,
  `occlusion`, `priority`): plays at the entity and follows it. `sound` is a project path to a `.tsound` or a wav / mp3 / ogg /
  flac (the editor decodes those; a build bakes them too).
- **Audio Zone component** (`audio_zone`; Create > Audio > Audio Zone; keys `enabled`, `shape` sphere | box, `radius`, `size`,
  `fade` (m of blending inside the edge), `reverb` (a preset), `wet` (-1 the preset's), `ambience` (a looping bed),
  `ambienceDb`, `snapshot`, `priority`): while the listener is inside, its reverb wins (highest priority, blended at the edge),
  its ambience fades in and its snapshot applies.
- **Builds** (step "1c. audio" of the game build): every `.tsound` in Assets and every sound a scene names are baked to `.taudio`
  (48 kHz PCM16 or IMA ADPCM stems, plus only what the game plays with: bus, volume, loop, 3D settings, music segments, layers
  and cues; no samples, patterns or mixer). Bakes are cached in `Library/BakedAudio`. The build log prints how many sounds were
  baked and their size against the projects and sources. Artifact: `builtin.audio_studio`.
