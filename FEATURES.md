# Studio Lab: everything it does

Studio Lab is a free macOS app from West 9 Studios for preparing samples, making music from them, and looking after your hearing. This is the full list of its features, as of version 1.11.16. It runs on macOS 13 or later, on Apple silicon and Intel Macs.

Your original files are never changed. The manual for everything here is in the app, under **Help**.

## Queue & Preview

- **Loading Files & Folders.** Drop in audio files or whole folders, subfolders included. Your originals are never changed.
- **Selecting & Removing Queue Items.** Choose which files to work on, remove them from the queue, or send unwanted results to the Trash.
- **A/B Preview.** Compare every original with its result, side by side, with the arrow keys.
- **Waveform Zoom & Pan.** Zoom the Before and After waveforms together, from the whole file to 64 times closer.
- **Filter Audition.** Hear your samples through your filters and plugins, or exactly as they will be processed, before you process anything.
- **Collapsible Panels.** Fold away the settings you are not using. A folded panel still shows what it is set to.
- **Keyboard Shortcuts.** Browse, compare, process and arrange without the mouse, with a printable keyboard map.

## Export & Loudness

- **Export Format.** Mono or stereo, 8 to 32-bit, 8 to 48 kHz, with dither.
- **Loudness Target & True-Peak Ceiling.** Bring every file to the same loudness (LUFS) without going over a true-peak ceiling, checked after it is written.
- **Master Output Reading (LUFS & True Peak).** A live loudness and true-peak reading of everything you are hearing, top right of the main window and of the Lanes window.
- **Lookahead Limiter (peak-limited files).** Lets peaky material still reach the LUFS target by holding its peaks with a lookahead limiter.
- **Lookahead Compressor.** Evens out each finished sample's level before loudness, catching every peak cleanly.
- **Process Queue, Parallel Workers & ETA.** Process the whole queue, or just the files you've selected; watch the estimated time remaining, then see how long it took.
- **Filename Tags.** Choose which details are added to the names of processed files.
- **Problem Files, Long Files & Stereo-Only Scope.** What happens to files that can’t or shouldn’t be processed — and why a batch never stops for one of them.
- **DJ Mix Mastering.** Finish a whole DJ mix like a mastered record: loud enough to sit beside commercial music, safely under the ceiling, and the same level as the rest of your mixes.

## EQ & Filtering

- **Material EQ Profiles.** One-click settings for kicks, snares, hats, bass, toms and more.
- **High-Pass / Low-Pass Filters & Slopes.** Your own high-pass and low-pass, from gentle (6 dB per octave) to very steep (96).

## Cleanup & Alignment

- **Mono Conversion.** Folds stereo to mono without the sound cancelling itself out.
- **Align Polarity.** Flips samples that start upside down, so layered kicks and snares add up instead of cancelling.
- **Trim Leading Silence & Zero-Crossing Start.** Removes dead air before the hit and starts the file at a clean zero crossing.
- **Tail Silence Trim.** Cuts the quiet tail once the sample falls below −60, −70 or −80 dB.
- **Reverse.** Plays the sample backwards, before its fades, so a normal attack makes a swell.
- **Balance L/R.** Centres a stereo sample that leans to one side.
- **Slices (find, play, take turns, export).** Finds every hit or note in a loop or long recording. Play the slices from the pads, or export each as its own sample.
  - Finds hits, notes or phrases, and marks each one on the waveform
  - Markers and the start and end of any slice can be moved by hand, and are remembered
  - Single slice: try every snare in a loop while the pattern plays
  - Take turns: a different slice on each hit, in your order
  - Kit: put your chosen slices on the pads you want
  - Slices play chords and melodies, each from its own note

## Pitch & Tuning

- **Pitch Detection & Tuning.** Keep the pitch, tune to the nearest note, or move everything to a note you choose.
- **Major / Minor Detection.** Tells you the key of every sample, or its single note, and how sure it is.
- **Pitch Tags & Note-Name Convention.** Adds the note to the file name, numbered the way your DAW counts octaves.
- **Sample Synth.** Make a one-shot sample from nothing: a kick, snare, rim, clap, hat, ride, cymbal, percussion hit, tom, timbale, shaker, tambourine, or a single note of a keyboard, guitar, bass, string, flute, trumpet or sax. Load your Sample Analyzer profile and every change is judged against your own library as you make it.
  - More than a hundred presets of classic drum machine and urban sounds
- **Arp, Gliss & Strum.** Play a chord as an arpeggio, turn each note into a run, or strum it.
- **Bass Tone.** Play a clean, pitched low tone with the groove: under every hit, or instead of the sample as a bass line.
- **Synth.** A synth of its own that Groove Accomplice plays beside the sample: chords, held notes and pads, in analogue, wavetable or FM style.
- **Instrument.** Plays your own SoundFonts and SFZ instruments with Groove Accomplice: real recorded notes, so chords, pads and held notes sound like the instrument they came from.
  - Build your own multisampled instrument from your recordings
- **Synth & Instrument FX.** Nine effects — ring mod, bit crusher, chorus, flanger, phaser, delay, reverb, convolution and spectral freeze — that the Synth and the Instrument play through. The sample stays dry.

## Analysis & Diagnostics

- **Defect Scan & Repair (per file).** Finds clicks and clipping in every file as you import it. You choose which to repair.
- **Defect Scan Settings (On/Off & Sensitivity).** Switch the defect scan and repair off, and choose how small a click has to be before it is flagged.
- **Defect Diagnostics Mode.** Checks each finished file for clipping, DC offset, cancelling stereo and other faults, and can fix the safe ones.
- **Hard-Clip Spikes.** Trims stray spikes that would hold the whole sample back from its loudness target.
- **Sample Type & Drum Detection.** Labels each sample as a kick, snare, hat and so on, from its name and its sound.
- **Sine Purity (Kick / Sub / Bass).** Scores how clean the low end of a kick, sub or bass is.

## Tone Shaping

- **Body Boost.** Adds low-end weight and punch using a chosen profile and depth.
- **Plugin Chain (Audio Units and VST3).** Run up to three of your own effect plugins on every sample, without losing your loudness target, timing or length.
  - Head & Body: different plugins and filters for the hit and its tail
  - Plugin windows with live sound and bypass

## Musical Timing & Stretch

- **Tempo, Feel & Sample Target Length.** Set a tempo and feel, and samples come out at exact musical lengths. Folders of loops can be brought to one tempo.
  - Lengths from 1/128 to 8 bars, straight, triplet or dotted
  - Loops brought to your tempo without changing pitch, or tidied at their own
  - Fill the length by playing back out of the tail instead of stretching
  - Mirror: forwards, then backwards
- **Stretch Shorter Samples.** Stretches samples that are shorter than the target length, without changing their pitch.
- **Transient-Protected Stretch.** Keeps the punch of the hit untouched while only the rest is stretched.
- **Groove Accomplice.** Program beats, chords and melodies on one grid of pads, up to 128 steps, and hear them on your own sounds.
  - Eight patterns, A to H, each with its own pads, chords and feel
  - How long a hit lasts and how far apart the pads are, set apart: a 1/16 hit on a 1/4 triplet grid
  - Straight, triplet and dotted grids, swing, and early or late timing on every pad
  - Velocity, pitch, length and direction on every pad, with Humanise and Vary
  - Repeat on any pad, from 1/4 to 1/64: rolls, or one held chord made into a rhythm
  - Chords on the pads: triads to 13ths, inversions, open and closed hands, strum
  - A scale guide, chord ideas, and about 230 progressions from soul, R&B, trap, garage and house
  - Key changes from any pad, and back again
  - Melody Assistant: writes melodies between your chords, step by step
  - The Whip: the breath of a drumstick before each hit
  - A pattern library, and import of drums, melodies and chords from MIDI files
  - Ghosts: see the patterns your other sounds were made from while you write the next
- **Vowel Chops.** Turn a vocal or acapella into vowel chops — A, E, I, O and U — and play them from the Groove Accomplice pads.
  - Finds the vowels in a vocal by listening to it
  - See each one light up on the waveform as it plays, and trim it by hand
- **Slots — build a song starter.** Thirty-two slots that loop your processed files in time, as backing while you find and shape the next sound.
  - Auditions wait for the next bar, beat or phrase, so they land in time
  - Export every slot as a stem from bar 1, with the mix
  - Projects keep the sounds, the arrangement and every setting, with auto-save and one-click backup
- **Lanes — arrange the Slots on a timeline.** Arrange your sounds on a timeline of 64 tracks, in a window of its own.
  - Move, split, stretch, fade, reverse and pitch clips
  - Slice to Rhythm: rebuild a loop to a rhythm you choose
  - Markers and loop range from single keys, even with the window closed
  - Boomerang Pan and per-clip pan
  - A master filter and pitch, and a filter and delay on every track, with automation
- **Lanes — FX lanes & sends.** Four FX lanes at the top of the Lanes window; each track sends a copy of its sound to them along lines you draw.
- **Lanes — Track Filter & Delay.** Every track has its own DJ filter, with five characters, and its own echo — Stereo, Ping-pong or Tape — both with automation lines.
- **Lanes — Mix Check.** Judge the arrangement’s mix against a finished track, or a whole library of them: seven frequency bands with a light each, and a mark on the ruler wherever the mix goes over the ceiling or runs loud. Judge a single track, such as your kick, against a Sample Analyzer profile of that kind of sound.
  - Tells you which clip to turn up or down, and by how much
- **Tools — Ducker & Tremolo.** A panel of small volume effects: a Ducker for musical pumping, and a Tremolo whose speed an LFO can move.

## Envelope Shaping

- **Attack & Decay Envelopes.** Fades with twelve curve shapes, and movement in time with your tempo.
  - Vamp: a reversed lead-in that sucks into the hit
  - Stutter gate, and two LFOs for volume, filter, pan and sample start
  - Pitch bends and glides, on every note if you like
  - Transient layer: a click or burst of noise for snap
  - Feel offset: a whole sound early or late, for the Dilla feel

## Reports & Output

- **Processing Report (web page and spreadsheet).** A readable report page for each output folder, plus a spreadsheet with every measurement (44 columns).
- **Length Check.** Shows how a folder's samples fit each note length, and lists any that were stretched a long way.
- **Output Management.** Show, trash or purge results without touching your originals.

## Presets & App

- **Workspaces.** Tell Studio Lab what you are here to do, and it opens the panels for that job.
- **Presets.** Save your whole setup and load it again. Share it, or offer it to other users with your name on it.
  - Undo for the whole main window, up to 100 steps
- **Help Tips.** Short explanations beside the controls. Switch them off when you no longer need them.
- **Help Center.** A searchable manual: every function, every term and every report column explained.
- **AI Window.** Ask an AI about your pattern, your mix or Studio Lab itself, in a window beside your work.
  - Send a pattern, sound, mix or whole session to an AI you already use, and paste its answer back as pads or settings
- **Video Tutorials.** Watch the Studio Lab tutorials from West9 Studios' YouTube channel without leaving the app.
- **Hearing Health & Charities.** Trusted advice on looking after your hearing, and the charities West 9 Studios supports, with a Donate button for each.
- **Hearing Test.** A pure-tone hearing check on your own headphones, done the way an audiologist does it, with four tests (Quick, Standard, Audio Engineer, Musician), your audiogram, a history of every check and a report you can share. It is not a medical test.
- **Ear Training.** Guess the frequency: name the band of a pure tone, or the band boosted or cut in your own music, with best scores and a chart of the bands you find hardest.
- **Spatial Awareness.** A test of where you hear sound: a short burst is placed round your head over headphones, and you click where you heard it, seen from above or from the side.
- **Ear Neutraliser.** A short run of brown, pink and white noise at a low level that resets your sense of tonal balance, or a silent rest timer for tired ears.
- **Speaker & Headphone Check.** Find which pitches your speakers or headphones can actually play, from 20 Hz to 20 kHz, so you know where to trust what you hear.
- **Listening Breaks.** A gentle suggestion to take a break after an hour (or the time you choose) of listening.
- **Software Update.** Studio Lab tells you when a newer version is available and can install it for you.
- **Check Calibration.** Confirms that this copy of Studio Lab measures and reports loudness accurately on your Mac.
- **About, Shout-outs and Licence.** The version you are running, how to get in touch, the shout-outs and the licence.
- **Closing & Quitting.** Closing the window quits Studio Lab, and you're asked first if anything would be lost.
- **Uninstall.** Removes the app with its presets and temporary files. Your audio is never touched.

## When each arrived

The version each feature first appeared in. Most have grown a good deal since.

- **1.11:** Workspaces; AI Window; Hearing Test; Ear Training; Spatial Awareness; Ear Neutraliser; Speaker & Headphone Check; Listening Breaks.
- **1.10:** Video Tutorials; Hearing Health & Charities.
- **1.9:** Master Output Reading (LUFS & True Peak); Lookahead Compressor; DJ Mix Mastering; Slices (find, play, take turns, export); Groove Accomplice; Vowel Chops; Slots — build a song starter; Lanes — arrange the Slots on a timeline; Lanes — FX lanes & sends; Lanes — Track Filter & Delay; Lanes — Mix Check; Sample Synth; Arp, Gliss & Strum; Bass Tone; Synth; Instrument; Synth & Instrument FX; Tools — Ducker & Tremolo.
- **1.8:** Collapsible Panels; Filename Tags; Problem Files, Long Files & Stereo-Only Scope; Major / Minor Detection; Plugin Chain (Audio Units and VST3).
- **1.7:** Lookahead Limiter (peak-limited files); Processing Report (web page and spreadsheet); Check Calibration.
- **1.6:** Keyboard Shortcuts; Defect Scan Settings (On/Off & Sensitivity); Software Update; About, Shout-outs and Licence; Closing & Quitting.
- **1.4:** Filter Audition.
- **1.1:** Help Center.
- **1.0:** Loading Files & Folders; Selecting & Removing Queue Items; A/B Preview; Waveform Zoom & Pan; Export Format; Loudness Target & True-Peak Ceiling; Process Queue, Parallel Workers & ETA; Material EQ Profiles; High-Pass / Low-Pass Filters & Slopes; Mono Conversion; Align Polarity; Trim Leading Silence & Zero-Crossing Start; Tail Silence Trim; Reverse; Balance L/R; Pitch Detection & Tuning; Pitch Tags & Note-Name Convention; Defect Scan & Repair (per file); Defect Diagnostics Mode; Hard-Clip Spikes; Sample Type & Drum Detection; Sine Purity (Kick / Sub / Bass); Body Boost; Tempo, Feel & Sample Target Length; Stretch Shorter Samples; Transient-Protected Stretch; Attack & Decay Envelopes; Length Check; Output Management; Presets; Help Tips; Uninstall.

[Back to Studio Lab](README.md)
