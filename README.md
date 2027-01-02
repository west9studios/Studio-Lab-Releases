![West 9 Studios — Studio Lab](Screenshots/header.png)

# Studio Lab

**Prepare a whole folder of samples in one pass.** Studio Lab is a free macOS app from West 9 Studios that cleans up, aligns and loudness-normalises drum and sample libraries, then shows you exactly what it did to every file.

[**Download Studio Lab 1.11.16**](https://github.com/west9studios/Studio-Lab-Releases/releases/latest) · macOS 13 or later · 30.3 MB · Free, no account or licence key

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

[**See everything Studio Lab does**](FEATURES.md)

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

- Small fixes and improvements, so everything works as it should.

The full history is in the app under **Help > What's New**.

## Calibration

Version 1.11.16 passed 55 of 55 calibration checks on 2 January 2027. Feature checks on Apple silicon: 499 of 499. Feature checks on Intel: 499 of 499. [Read the calibration report](CALIBRATION.md). Every release is checked against reference signals before it is published, and you can check your own copy at any time with **Help > Check Calibration…**.

## Install

1. Download the DMG from the [latest release](https://github.com/west9studios/Studio-Lab-Releases/releases/latest).
2. Open it and drag **Studio Lab** into **Applications**.
3. Launch the app. If macOS blocks the first launch, open **System Settings > Privacy & Security** and choose **Open Anyway**.

Once installed, Studio Lab checks for new versions when it starts. Choose **Update & Relaunch** when the orange notice appears and the app updates itself. Each release also publishes a `.sha256` file if you want to verify your download.

Version 1.11.16 was released on 2 January 2027. DMG SHA-256: `8f013cdef50c2304d32c9be6605d1026b7b0d09ae799dd580cb8c67441c3cd26`

## More from West 9 Studios

### Apps

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.
- [Code Desk](https://github.com/west9studios/Code-Desk-Releases): lightweight code-editing for your Mac.
- [Wire Desk](https://github.com/west9studios/Wire-Desk-Releases): draw screens as wireframes that people and AIs can build from.
- [Wax Lyrical](https://github.com/west9studios/Wax-Lyrical-Releases): write songs with rhymes, syllables and ideas beside you.

### VST3 plugins

- [SL Groove Accomplice](https://github.com/west9studios/SL-Groove-Accomplice-Releases): patterns, chords and melodies for any instrument, in time with your song.
- [SL Instrument](https://github.com/west9studios/SL-Instrument-Releases): play your own SFZ instruments and SoundFonts where they are, and build new ones.
- [SL Print](https://github.com/west9studios/SL-Print-Releases): reverse, mirror, whip and fold back the notes of any VST3 instrument.
- [SL One Shot](https://github.com/west9studios/SL-One-Shot-Releases): play one-shots from your own folders, and single hits straight out of loops.
- [SL MIDI Pro](https://github.com/west9studios/SL-MIDI-Pro-Releases): preview MIDI files in place, take them apart, extract their voices, and rebuild them into new files.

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
