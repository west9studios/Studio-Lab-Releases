![West 9 Studios — Studio Lab](Screenshots/header.png)

# Studio Lab

**Prepare a whole folder of samples in one pass.** Studio Lab is a free macOS app from West 9 Studios that cleans up, aligns and loudness-normalises drum and sample libraries, then shows you exactly what it did to every file.

[**Download Studio Lab 1.11.1**](https://github.com/west9studios/Studio-Lab-Releases/releases/latest) · macOS 13 or later · 26.7 MB · Free, no account or licence key

## What it does

![Studio Lab Mix Check comparing a mix with a target track, band by band](Screenshots/mix-checker.png)

Drop in files or folders, choose your settings, and process the queue. Your original files are never changed; results go into a separate output folder with a full report.

- **Loudness and true-peak control:** normalise every file to a LUFS target without exceeding a true-peak ceiling, checked after rendering. An optional lookahead limiter lets peaky kicks reach the target cleanly.
- **Fast:** several files are processed at once, so large folders finish quickly. Runs natively on Apple silicon and Intel Macs.
- **Cleanup and alignment:** trim leading and trailing silence, align polarity, convert to mono safely, balance stereo and tidy starts and ends.
- **Filtering and tone:** material profiles, high-pass and low-pass filters with selectable slopes, and Body Boost for low-end weight.
- **Pitch and key:** detect the pitch of tonal samples, tune them, and write the note into the filename. Chord stabs, pads and melodic hits are reported as major or minor with a confidence score (test results in the calibration report).
- **Defect scan and repair:** find clicks and clipping on import and repair only the files you choose. Switch it off or set its sensitivity at any time.
- **Musical timing:** set a tempo and grid, trim to length, and stretch short samples while protecting the attack.
- **Attack and decay envelopes:** click-safe, muted or natural fades with a choice of curves, including extreme whipped and ramped shapes.
- **Audition before you commit:** compare Before and After with the arrow keys, and hear a filter on your samples before processing.
- **Reports:** a clear report page for every output folder (before-and-after loudness, true peak, settings used, defect scan results), a detailed spreadsheet for every file, and a length check that flags any sample stretched by more than 10%.
- **Mix check:** compare your arrangement with a target track and see which frequency bands to turn up or down.
- **Hearing and ear tools:** a headphone hearing check, ear training, a spatial awareness test and a speaker and headphone check. These are not medical tests.
- **Built-in Help Center and one-click updates:** a searchable manual and Learn guides are included, and the app tells you when a new version is available and installs it for you.

## See it in action

### Arrange and mix

<table>
  <tr>
    <td width="50%"><img src="Screenshots/lanes.png" alt="Lanes: arrange your samples on a timeline" /></td>
    <td width="50%"><img src="Screenshots/lanes-plugin.png" alt="Your own Audio Unit and VST3 effects on the FX lanes" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Lanes: arrange your samples on a timeline</sub></td>
    <td align="center"><sub>Your own Audio Unit and VST3 effects on the FX lanes</sub></td>
  </tr>
</table>

### Design sounds

<table>
  <tr>
    <td width="50%"><img src="Screenshots/sample-synth.png" alt="Shape a sample with the sample synth" /></td>
    <td width="50%"><img src="Screenshots/multi-sampled-SFZ.png" alt="Build multi-sampled SFZ instruments" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Shape a sample with the sample synth</sub></td>
    <td align="center"><sub>Build multi-sampled SFZ instruments</sub></td>
  </tr>
</table>

### Look after your hearing

<table>
  <tr>
    <td width="50%"><img src="Screenshots/hearing-check-musicians.png" alt="A hearing check by note, for musicians" /></td>
    <td width="50%"><img src="Screenshots/ear-training.png" alt="Ear training: guess the frequency" /></td>
  </tr>
  <tr>
    <td align="center"><sub>A hearing check by note, for musicians</sub></td>
    <td align="center"><sub>Ear training: guess the frequency</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="Screenshots/spatial-awareness-test.png" alt="Spatial Awareness test" /></td>
    <td width="50%"><img src="Screenshots/speaker-headphone-calibration.png" alt="Speaker &amp; Headphone Check" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Spatial Awareness test</sub></td>
    <td align="center"><sub>Speaker &amp; Headphone Check</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="Screenshots/charities.png" alt="Hearing health links and charities we support" /></td>
    <td width="50%"><img src="Screenshots/supported-charities.png" alt="The charities we support" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Hearing health links and charities we support</sub></td>
    <td align="center"><sub>The charities we support</sub></td>
  </tr>
</table>

### Help and checks

<table>
  <tr>
    <td width="50%"><img src="Screenshots/help-center.png" alt="The built-in Help Center" /></td>
    <td width="50%"><img src="Screenshots/software-calibration.png" alt="The full self-test, run inside the app" /></td>
  </tr>
  <tr>
    <td align="center"><sub>The built-in Help Center</sub></td>
    <td align="center"><sub>The full self-test, run inside the app</sub></td>
  </tr>
</table>

## What's new

- Fixed: a preset or instrument chosen in a VST3 plugin's own browser (Kontakt, for example) is now heard straight away while it plays. Before, it often kept the old sound until you closed the plugin's window, touched another control or started playback again. Studio Lab now hears when the plugin says its sound has changed, and also notices a new sound chosen with a click, a key or one of the plugin's own menus, in the Plugin Instrument's window and in the Lanes effect windows. Intel-only effect plugins on Apple silicon are picked up the same way.
- Fixed: an instrument chosen in a plugin's own browser that takes a while to load (a big Kontakt instrument, for example) now starts playing by itself once it is ready, and changes you make inside the plugin's window, such as an instrument's own knobs and menus, are heard while the window is open.
- A plugin's window now disappears the moment you close it, even while a big plugin such as Kontakt is still tidying up behind it, and changes you make inside a plugin's window, even a single step of a pitch or tune control, are now picked up every time.
- Fixed: a sound panned to the right showed no waveform in the Before and After strips (only its left side was drawn). Both sides are drawn now.
- Lanes: each clip now has its own Pan (right-click a clip ▸ Pan), from hard left to hard right, so a mono sound can sit to one side of a busy mix. Other clips are left as they are.
- Groove Accomplice: the chord Ideas now suggest key changes from any chord, even a single one: up or down a 4th or a 5th, to the relative or parallel key, the final-chorus lifts and the film-score shifts. Play each one, or send it to the grid.
- Lanes: a clip's waveform shows what its pan lets through, and its name says when its sound is on one side only, or when its pan leaves it silent.
- Lanes: Boomerang Pan (right-click a clip ▸ Boomerang Pan…). A gate cuts the clip into sound and silence, and the sounding parts step out to the left and right, wider each time until the Pivot, then back in to where the clip started. Mirrored pairs or Ping-pong, with the rate, phrase, width and Pivot all yours to set while it plays.
- Groove Accomplice: the moves to the relative and parallel key now keep each chord's place in the scale, and the parallel key change works (before, it did nothing).
- Smoother editing while a plugin's window is open: a check that ran a second after every change no longer holds up the window.
- Pads: the chord box keeps one size and place. Ticking Chord on this pad, switching the Ideas between their views or changing an option changes what is inside the box, never its size or where it sits. With Chord off, the chord part is shown dimmed.
- Lanes: moving the Track height slider redraws the clips and lines straight away, at the new height, with no second copy of a line.
- Lanes: in FX A–D, Filter and Delay, every track's line is always shown, wherever the pointer is (a line could disappear when the pointer moved to another track).
- Lanes: the FX lanes are back to sends only. + Param and the plugin-control rows under the FX lanes are gone, and projects open without them. Every track's clips line up with its header again.
- Lanes: a clip's pan now shows in a highlighted tag at the top right of the clip (with L only, R only or silent, and Boomerang Pan), instead of in its name.
- Groove Accomplice: the pad pop-up with the chord box and Ideas opens without the pause, and editing the grid while it is open no longer holds everything up.
- Help: the report's column count, the Body Boost description and the number of Lanes tracks are now correct.
- Plugin Instrument: while the audition plays, the plugin's window now shows the notes as you hear them (its keys light up and its displays move), with its own keyboard silent until you stop.
- Plugin windows stay smooth while you work in them. Studio Lab no longer checks a plugin's settings a second time after you turn one of its knobs, once it has already taken that change in. Big plugins such as Kontakt, and Intel Macs, benefit most.
- Groove Accomplice: the chord box now asks what a chord is built on. Fixed note plays exactly the chord you choose, such as A minor, re-pitching every sample to reach it. Sample's note (S) builds the chord on whatever note each sample is, so each keeps its own pitch: the way to turn a folder of differently pitched one-shots into chords. A line under the choice says what it does, the pad's tip says when a chord is an S chord, and the help explains both.
- Vowel chops: a pad keeps its vowel when you program other pads. Auditioning a long vocal used to listen to only the 20 seconds around where it was playing, so each change found a different set of vowels and existing pads could swap to another A or O. The audition now always uses the whole vocal, as processing the files does.
- Groove Accomplice: the Whip's Curve menu now draws each curve beside its name, as the attack and decay curves do, with the chosen one beside the menu.
- Groove Accomplice: the Whip has six textures — Air (the original), Breath, Swish, Brush, Flutter and Hiss — so the air into each hit can be soft, whooshing, grainy, rippling or bright. Its colour still follows the sound.
- Groove Accomplice: the Whip has a row of its own under Step and Swing, so switching it on no longer moves the controls beside it.
- Slots: the controls along the top of the Slots (Master, Mute, Level, the Send switches and the buttons) keep their full size and never squash to a few letters. When the window is too narrow for them, they move onto another row instead.
- Vowel chops: the vowels found are sorted into pools — one each for A, E, I, O and U, numbered in the order they come in the vocal. Right-click a pad, choose the vowel, then the sample from its pool; the pad shows it, such as A3, and plays that one every time.
- Vowel chops: changing a pad no longer waits while the whole vocal is listened to again. The vowels are found once and remembered until the vocal or Sensitivity changes.
- Polyrhythm: Starts on, under Every, picks the pad the polyrhythm starts on (pad 3 starts it on the third step), moving one pad step at a time. Find your slice with Start as before, then nudge the pattern until its hits sit where you want them against the bar. The slice and Every stay the same, and the pattern wraps round the loop.
- Groove Accomplice: the Whip has Tight, for how closely the air hugs each hit, and Curve, for the shape it rises along into the hit.
- Slots: Play Slots, beside Play Lanes, plays the slots you switch to B (Backing) as a backing, looping in time with the Lanes and with the sample you are auditioning, so you can shape a sample or program a pattern against your loops. Each slot’s speaker still plays it on its own.
- Projects: New Project now asks whether to keep the main window’s settings or start clean, and whether to keep the queue. Before, it emptied only the Slots and Lanes, so everything in the main window carried over without asking.
- Groove Accomplice: Whip, beside Step and Swing, adds the air of the stick moving into every hit of a line, the way a drummer’s stroke whips through the air before it lands. It is worked out from your pattern and follows the sound, so there is nothing to set; Air says how much you hear, and any pad can be left out from its right-click.
- Groove Accomplice: key changes are new. Right-click a pad ▸ Key Change starts from home (the Song key from the Lanes, else the part's key, the chord before the pad or the sample's key), suggests where to go with what each move does, and moves the row, the next row too, the rest of the pattern or all of it. Same-kind keys keep each chord's shape; the relative and parallel keys put each chord in its place in the new scale. The changed pads turn blue, and Remove This Key Change puts back exactly what you had.
- Lanes: set the Song key beside the position at the top left, a note and Major or Minor. It is saved with the project. Groove Accomplice's chord box shows it, says when the part you are building is in another key, and Use puts the part into the song key with one click. Nothing changes key on its own.
- Small fixes and improvements, so everything works as it should.

The full history is in the app under **Help > What's New**.

## Calibration

Version 1.11.1 passed 55 of 55 calibration checks on 16 December 2026. Feature checks on Apple silicon: 396 of 396. Feature checks on Intel: 396 of 396. [Read the calibration report](CALIBRATION.md). Every release is checked against reference signals before it is published, and you can check your own copy at any time with **Help > Check Calibration…**.

## Install

1. Download the DMG from the [latest release](https://github.com/west9studios/Studio-Lab-Releases/releases/latest).
2. Open it and drag **Studio Lab** into **Applications**.
3. Launch the app. If macOS blocks the first launch, open **System Settings > Privacy & Security** and choose **Open Anyway**.

Once installed, Studio Lab checks for new versions when it starts. Choose **Update & Relaunch** when the orange notice appears and the app updates itself. Each release also publishes a `.sha256` file if you want to verify your download.

Version 1.11.1 was released on 16 December 2026. DMG SHA-256: `d8b3375faabea657612c36878938672b701183ecd2717c19c37c976bd53bbb8e`

## More from West 9 Studios

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.

## Licence

STUDIO LAB — PLAIN-LANGUAGE LICENCE NOTICE

© 2026 Darren Campbell. All rights reserved.

Studio Lab is free to use. It remains the property of West 9 Studios.

You may not redistribute, resell, modify, or reverse-engineer Studio Lab, or
claim it as your own. No licence key or payment is required to use the app.

Studio Lab is provided “as is”, without any warranty, express or implied.
West 9 Studios is not responsible for loss or damage arising from its use.

OPEN-SOURCE COMPONENTS

Studio Lab includes two open-source components. West 9 Studios does not own
either of them: each belongs to its authors and stays under its own licence.
The restrictions above apply to Studio Lab's own code only. They do not take
away any right that these licences give you.

FFmpeg (https://ffmpeg.org) is included as the separate programs ffmpeg and
ffprobe, licensed under the GNU Lesser General Public License, version 2.1 or
later (LGPL). It belongs to its authors, the FFmpeg developers. You may study,
modify, reverse-engineer, replace and redistribute the included FFmpeg
programs under the terms of their licence. The exact FFmpeg source code used,
and how it was built, are published next to every Studio Lab download.

The Steinberg VST3 SDK (https://github.com/steinbergmedia/vst3sdk) is
compiled into the app and its helper program, so that Studio Lab can run VST3
plug-ins. It is copyright Steinberg Media Technologies GmbH and is licensed
under the MIT License. VST is a registered trademark of Steinberg Media
Technologies GmbH.

The exact versions, copyright notices, full licence texts and the FFmpeg
build details are in “Third-Party Notices.txt”. It is in the disk image and
inside the app. To open it from the app, choose Licence & Privacy in the
Studio Lab menu, then “Open the open-source notices (Acknowledgements)”.

PRIVACY

Studio Lab does not collect or send any personal information, and your audio
files never leave your Mac. West 9 Studios receives nothing from your use of
the app. The only connections the app makes are these:

Updates. When the app starts, and when you press Check Now in Software Update,
it asks GitHub (github.com) whether a newer version exists. The request names
the app and its version number and, like any web request, lets GitHub see your
network address. If you choose to install an update, it is downloaded from
GitHub. GitHub's own privacy policy applies. GitHub counts how many times each
release is downloaded; those counts contain no information about who
downloaded it.

Video Tutorials and Showcase. Only when you open them (Help ▸ Video
Tutorials or Help ▸ Showcase, or the matching pages of the Help Center), the
app contacts YouTube, which is run by Google, to get the list of videos and
their pictures and to check that each video is still available. The last list
is kept on this Mac so it can show at once. If you play a video, YouTube's own
player runs inside the app and may store cookies and collect information, as
it does on any website. YouTube and Google can see your network address, and
their own privacy policies apply. YouTube counts how many times each video is
watched. If you never open the videos, the app never contacts YouTube.

Links and sharing. Links to websites, such as the charity and hearing-advice
pages, open in your browser only when you click them, and that website's own
privacy policy then applies. Presets, music and reports leave your Mac only if
you save, share or send them yourself, for example by email.

If you use the Hearing Test, Ear Training or Spatial Awareness, your results
and scores are kept on this Mac only, so you can compare them over time. They
are never sent anywhere. A report leaves your Mac only if you save or share it
yourself. Delete a hearing check in Results & Reports to remove it.

This is a plain-language notice, not legal advice. It does not replace any
rights or obligations that may apply under the law.
