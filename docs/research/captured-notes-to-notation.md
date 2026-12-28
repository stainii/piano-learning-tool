# Turning captured notes into notation

Research for [issue 3](https://github.com/stainii/piano-learning-tool/issues/3). Checked on 28 December 2026.

**[C]** means confirmed: I read it in the linked source.
**[I]** means inference: my own reasoning or arithmetic.
No library was run. No real capture was tested.

## Answer

**Yes, it is realistic, if the app keeps the setup strict.** [I]

The hard part of this problem is finding the beat, the time signature and the hands.
This app already knows all three. What remains is rounding, note lengths and spelling.

Use plain rules, not a neural network:

1. Convert each key press to a position in the bar, using the metronome.
2. Group notes that start almost together into chords.
3. Round each start to a small grid. The user picks the shortest note.
4. Allow triplets and swing only where the user turns them on.
5. Take note lengths mostly from the next note's start, not from the key release.
6. Split lengths at bar lines and beats, and add ties and rests.
7. Spell pitches from the key, plus a rule for rising chromatic notes.
8. Write MusicXML.

What to expect [I]:

| Part | Expected result |
| --- | --- |
| Pitch | Correct as played. Only playing mistakes remain. |
| Note starts | Good for eighths and sixteenths at a slow tempo. |
| Note lengths and rests | The weakest part. Expect corrections. |
| Triplets mixed with sixteenths | Unreliable without a user choice. |
| Spelling | Good in the key, weaker for chromatic notes. |

All of this can run in the browser. It needs no Java backend. [I]
The required check after each capture stays necessary.

## What the evidence says

- A 2026 study gave a model the beats in advance. It got 97.3% on note starts and 83.3% on note lengths, on classical piano. [C] ([Wachter et al. 2026](https://arxiv.org/abs/2604.22290))
- The authors say a metronome removes doubt about the grid. They also say that direct rounding of played lengths gives barely readable scores. [C] ([same paper](https://arxiv.org/abs/2604.22290))
- Played lengths vary so much that they cannot give exact note values on their own. Pedal-extended lengths vary widely too. [C] ([Nakamura et al. 2017, section III-B](https://arxiv.org/abs/1703.08144))
- In that study, only 3.5% of notes did not end at one of the next ten note starts. [C] ([same paper](https://arxiv.org/abs/1703.08144)) This supports step 5. [I]

These studies used expressive classical performances. Slow playing to a click, one hand at a time, should be easier. [I]
The figures are therefore a guide, not a forecast for this app.

## Point by point

### Rounding rhythm

The basic method divides the time since the first beat by the beat length, then rounds to the grid.

A coarse grid forgives a lot. This table is my arithmetic. [I]
It assumes random timing errors around the beat, with no fixed delay.
"Spread" is the standard deviation. I have no measured value for this user.

| Tempo (quarter notes) | Room for error, sixteenths only | Wrong at 25 / 40 ms spread | Room for error, sixteenth against triplet | Wrong at 25 / 40 ms spread |
| --- | --- | --- | --- | --- |
| 60 | 125 ms | 0% / 0.2% | 42 ms | 5% / 15% |
| 80 | 94 ms | 0% / 2% | 31 ms | 11% / 22% |
| 100 | 75 ms | 0.3% / 6% | 25 ms | 16% / 27% |

The last column covers a note right next to the sixteenth/triplet boundary, judged alone. Looking at the whole beat helps.

- **Fixed delay:** a constant delay shifts every note the same way. Dorico's manual advises recording quarter notes against the click, then setting a latency correction. [C] ([Dorico help](https://www.steinberg.help/r/dorico-pro/6.2/en/dorico/topics/write_mode/write_mode_midi_recording/write_mode_midi_recording_optimization_c.html)) This app should do the same. [I]
- **Time stamps:** Web MIDI gives each message the time the system received it. [C] ([Web MIDI](https://webaudio.github.io/web-midi-api/)) Use that, not the time the code ran. [I]
- **Early first note:** start recording during the count-in. Otherwise a note just before beat 1 is lost. [I]
- **Pickup bar:** ask for it. Do not guess it. [I]

### Rests

A rest and a short release look the same in MIDI: both are a gap. The app must choose. [I]

- Fill a small gap before the next note. Write a rest only for a large gap.
- One Java library fills gaps up to 15% of the distance to the next start. [C] ([sheetmusic4j source](https://github.com/sheetmusic4j/sheetmusic4j/blob/12488cb8d8ed5853ea3d26d1ed29d1158989c4d1/core/src/main/java/com/sheetmusic4j/core/midi/MidiImporter.java#L231-L250))
- Dorico has a "Fill gaps" option for the same problem. [C] ([Dorico help](https://www.steinberg.help/r/dorico-pro/6.2/en/dorico/topics/project_file_handling/project_file_handling_quantize_options_r.html))
- A larger limit, such as one grid step or half the distance, may suit a learner better. Test this with real captures. [I]

### Note lengths

- Default: a note lasts until the next start in the same hand. [I]
- MuseScore lengthens notes when that needs fewer symbols, and may add a staccato dot. [C] ([simplify source](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_simplify.cpp#L56))
- **Held notes are the hard case.** One hand may hold a note while other fingers move. That needs two voices. [I]
- Simplest first version: one voice per hand. If a key stays down well past the next start, mark the bar for checking. [I]
- One voice per hand cannot show such held notes. Those bars need MuseScore. [I]

### Ties

Once start and length are known, ties follow from fixed rules. [I]

- Split at every bar line.
- Split where a note would hide a strong beat.
- Split lengths that no single note can show, such as five sixteenths.

MusicXML needs two elements: `<tie>` for sound and `<tied>` for the drawn curve. [C] ([tie](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/tie/), [tied](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/tied/))

A wrong length causes most ugly ties. Fix the length and the tie goes away. [I]

### Triplets

- Choose straight or triplet per beat, not per note. All notes in the beat then share one division. [I]
- Tonal's `BeatMap.quantize` works this way, in JavaScript. [C] ([README](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/beat-map/README.md))
- Its defaults allow triplets and try them before sixteenths. A beat with a note on the beat and one sixteenth played 0.02 beat late becomes a triplet. At 60 beats per minute that is 20 ms. [I, worked out from the [source](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/beat-map/index.ts#L259-L321)]
- So pass only straight divisions, `[1, 2, 4]`, unless the user allows triplets. [I]
- Dorico advises switching tuplet detection off when the music has none. [C] ([Dorico help](https://www.steinberg.help/r/dorico-pro/6.2/en/dorico/topics/project_file_handling/project_file_handling_quantize_options_r.html))
- MusicXML stores triplets with `<time-modification>`. [C] ([W3C](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/time-modification/))

### Swing

Swung eighths are usually written as straight eighths with a "Swing" mark. Naive rounding writes triplets or dotted rhythms instead. [I]

- The long-short ratio is not fixed. One study of jazz drummers found almost 3.5:1 at slow tempos and 1:1 at fast ones. [C] ([author's summary](https://acoustics.org/pressroom/httpdocs/137th/friberg.html))
- Slow capture can therefore exaggerate the swing. [I]
- **Best choice: ask the user to capture straight eighths, and store "swing" as a setting.** [I]
- If the user does swing, round each beat to two eighths only. That fails for beats with real triplets or sixteenths. [I]
- MusicXML 4.0 has a `<swing>` element for playback. [C] ([W3C](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/swing/)) I did not check whether MuseScore reads it.

### Chords played slightly apart

- Pianists play chord notes slightly apart. A stressed melody note comes about 30 ms early in studies. [C] ([Goebl 2001](https://iwk.mdw.ac.at/goebl/papers/Goebl_JASA2001_melodyLead.pdf)) Those were skilled pianists. A learner may spread chords more. [I]
- MuseScore bases its grouping on a 40 ms window that can grow by 20 ms. It scales the window in musical time. [C] ([chord source](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_chord.cpp#L357-L455))
- Start with about 50 ms, but always less than half a grid step. Tune it with real captures. [I]
- Group first, then round the group as one. Otherwise chord notes can land on different grid steps. [I]
- Tonal's quantiser treats notes as "together" only within 1/32 beat, or 31 ms at 60 beats per minute. Group chords before calling it. [C for the limit ([source](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/beat-map/index.ts#L215-L216)), I for the advice]
- Rolled chords and grace notes will look like separate short notes. The user must fix them. [I]

### Pedal

- **Best choice: capture without pedal.** [I]
- With pedal, fingers let go early. The key release then says even less about the written length. [I]
- If the pedal is used, store it apart from the notes. Never stretch a note to the pedal release. [I]
- Some tools do stretch notes by default. Partitura uses the pedal for its sounding end time. [C] ([source](https://github.com/CPJKU/partitura/blob/6d0654b808b45d19c37919d48993a4615b0a1436/partitura/performance.py#L107-L125)) Tonal does it only on request. [C] ([README](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/integrations/midi-file/README.md))
- MusicXML has a `<pedal>` element for the marks. [C] ([W3C](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/pedal/)) Leave it out of the first version. [I]

### Pitch spelling (C# or Db)

MIDI gives a key number, not a name. The known key settles all notes in the scale. Chromatic notes need context.

| Method | Reported result | Note |
| --- | --- | --- |
| ps13 (Meredith) | 99.31%, or 99.43% for a variant | 195,972 baroque and classical notes. [C] ([2005 paper](https://archives.ismir.net/ismir2005/paper/000004.pdf)) |
| PKSpell (neural) | 99.87% | Same set, with timing noise. [C] ([2021 paper](https://arxiv.org/abs/2107.14009)) |
| Tonal `Harmony.spell` | 91.0% on Bach to Scriabin piano scores; 95.4% with the key signatures given | The makers' own test. ps13 got 82.4% there without key signatures. [C] ([README](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/harmony/README.md)) |
| Tonal `Harmony.spell` | 99.0% on jazz, pop and folk melodies | Same test, no key given. [C] (same README) |
| `enharmonic` | 99.62% to 99.94% | The maker's own test, on Meredith's set. [C] ([README](https://github.com/alexisdoualle/enharmonic)) |

The 99% figures come mostly from older tonal music. Chromatic music scores lower. [I]

- Start with Tonal's `Harmony.spell` and the user's key. Its rules cover the key and rising chromatic notes. [I]
- It also accepts chord symbols. That fits the app's later chord analysis. [C for the option, I for the fit]
- Ask for the key with major or minor, not only the signature. A minor often needs G#, C major may need Ab. [I]
- In blues-like music, Eb and D# are often both arguable. Offer a one-click "respell" action. [I]
- Ask for key changes too. A single key will misspell a section in another key. [I]

## Existing options

Upkeep was read from GitHub and npm on the check date. [C]

### Usable in the browser

| Option | What it does | Licence and upkeep | Verdict [I] |
| --- | --- | --- | --- |
| [Tonal](https://github.com/tonaljs/tonal) `beat-map`, `harmony` | Rounding per beat, swing removal, spelling | MIT. Active. Both packages are 0.x and [marked experimental](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/beat-map/README.md). | **Best fit.** Pin the version. |
| [enharmonic](https://github.com/alexisdoualle/enharmonic) | Spelling only | Apache-2.0. Started August 2026, version 0.2.2. | Backup. Takes no key signature. |
| [Ableton sheet music extension](https://github.com/madisonrickert/ableton-sheet-music-extension) | Notes to MusicXML with chords and ties, in TypeScript | MIT. Last push July 2026. | Good example for the MusicXML writer. Its grids have no triplets, and spelling is all sharps or all flats. [C] ([grid](https://github.com/madisonrickert/ableton-sheet-music-extension/blob/0c91df56cf15b04fd2e4177b78adb247c72d12f6/src/notation/durations.ts), [writer](https://github.com/madisonrickert/ableton-sheet-music-extension/blob/0c91df56cf15b04fd2e4177b78adb247c72d12f6/src/notation/musicxml.ts)) |
| [Magenta.js](https://github.com/magenta/magenta-js) | Rounds to a fixed grid | Apache-2.0. Last npm release in 2021. | Too little, too old. |
| [@tonejs/midi](https://github.com/Tonejs/Midi) | Reads and writes MIDI files | MIT. Last npm release in 2022. | Does not make notation. |
| [webmscore](https://github.com/LibreScore/webmscore) | MuseScore's core in the browser | GPL. Last release January 2023. | Old. The GPL would affect the app's licence. |

I found no maintained browser library that does the whole job. [I] My search was not exhaustive.

### Usable with a Java backend

| Option | What it does | Licence and upkeep | Verdict [I] |
| --- | --- | --- | --- |
| [sheetmusic4j](https://github.com/sheetmusic4j/sheetmusic4j) | MIDI and MusicXML in and out. Rounds to 1/24 beat, fills small gaps, adds ties and voices. [C] ([source](https://github.com/sheetmusic4j/sheetmusic4j/blob/12488cb8d8ed5853ea3d26d1ed29d1158989c4d1/core/src/main/java/com/sheetmusic4j/core/midi/MidiImporter.java)) | Apache-2.0. Started July 2026, version 0.1.0. | Promising but very young. Its fine grid keeps timing errors, so round first. |
| [ProxyMusic](https://github.com/Audiveris/proxymusic) | Writes MusicXML | LGPL-3.0. Last release 2022, last commit 2024. | Only the last step. |
| [wmn4j](https://github.com/otsob/wmn4j) | Score model for analysis | MIT. Pushed October 2026. | No rounding that I saw in its README. |

A Java backend adds little here. [I]

### Python tools

- **[music21](https://github.com/cuthbertLab/music21)** (BSD-3-Clause, active). It snaps each start to the nearest sixteenth or eighth-triplet by default. [C] ([quantize source](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/stream/base.py#L9377)) That choice is per note, so it can mix both in one beat. [I] It also makes chords, voices, ties and rests. [C] ([import source](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/midi/translate.py#L2055))
- **[partitura](https://github.com/CPJKU/partitura)** (Apache-2.0, active). It has ps13 spelling, but its score import expects rounded times or one fixed unit. [C] ([spelling](https://github.com/CPJKU/partitura/blob/6d0654b808b45d19c37919d48993a4615b0a1436/partitura/musicanalysis/pitch_spelling.py), [import](https://github.com/CPJKU/partitura/blob/6d0654b808b45d19c37919d48993a4615b0a1436/partitura/io/importmidi.py#L387))

Both need a Python process, which neither app design has. They are useful for comparing results during development. [I]

### MuseScore

**MIDI import.** MuseScore is GPL-3.0 and active. Its importer is the most complete rule set I read. It weighs timing error against beat strength, and handles tuplets, voices and swing. [C] ([rounding](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_quant.cpp), [swing](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_swing.cpp)) But it is a poor route for raw captures:

- MuseScore 4 has no import panel, so its options are out of reach. [C] ([handbook](https://musescore.org/en/handbook/4/midi-import), [open issue](https://github.com/musescore/MuseScore/issues/11918)) Swing is off by default. [C] ([source](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_operations.h))
- If the timing looks human, it searches for the beats itself. [C] ([source](https://github.com/musescore/MuseScore/blob/060f3cbeb817ebde8287e2147e4daec065265ad3/src/importexport/midi/internal/midiimport/importmidi_quant.cpp#L455)) That can throw away the grid the app already knows. [I]
- It scored clearly worse than the best research models on expressive piano. [C] ([Beyer and Dai 2024, table 3](https://arxiv.org/abs/2410.00210)) That test gave it no known beats. [I]

So give MuseScore finished MusicXML, not raw MIDI. [I]

**Real-time input.** MuseScore can also take notes to a metronome. It holds to one shortest duration, one staff and one voice, and allows no tuplets. The handbook says these limits keep it accurate. [C] ([handbook](https://handbook.musescore.org/basics/alternative-note-input-methods)) This supports a strict setup. It is also a fallback without any code. [I]

### Research models

| Option | Licence and upkeep | Why not [I] |
| --- | --- | --- |
| [MIDI2ScoreTransformer](https://github.com/TimFelixBeyer/MIDI2ScoreTransformer) | No licence stated. Last push 2024. | No clear right to use it. It ignores the known beats. |
| [PM2S](https://github.com/cheriell/PM2S) | MIT. Last push 2024. | It solves beat finding, which we do not need. |
| [PKSpell](https://github.com/fosfrancesco/pkspell) | MIT. Last push 2022. | A Python model for a small gain in spelling. |
| [midi-to-score](https://github.com/kasper0406/midi-to-score) | MIT. Started December 2026. | Too new, and heavy for this job. |
| Wachter et al. 2026 | I saw no released code in the paper. | Best match on paper, but not available. |

LilyPond's `midi2ly` is not an option. Its own manual advises against it for human playing. [C] ([manual](https://lilypond.org/doc/v2.24/Documentation/usage/invoking-midi2ly))

**ps13 patent note.** The 2005 paper mentions patent applications and asks commercial users to contact the author. [C] ([paper](https://archives.ismir.net/ismir2005/paper/000004.pdf)) Google Patents lists the US application as abandoned. [C] ([listing](https://patents.google.com/patent/US20040216586A1/en)) I did not check the UK one. The recommended method does not need ps13.

## What the user will still have to fix

All of this is inference, most likely first.

1. **Length and rest errors.** A quarter shown as an eighth plus a rest, or a real rest filled in.
2. **Held notes under or over moving notes.** One voice per hand cannot show them.
3. **Triplet and sixteenth mix-ups**, if both are allowed.
4. **Playing mistakes.** Wrong, missing or brushed keys are captured faithfully.
5. **A note one grid step off**, after a hesitation.
6. **Chromatic spelling**, such as D# where the score has Eb.
7. **Grace notes, trills and rolled chords.** They come out as short notes.
8. **Marks that MIDI does not hold:** slurs, fingering, dynamics marks and articulation.

"Change a note" must therefore cover length and spelling, not only pitch.
Without that, the most likely error cannot be fixed in the app. A "rest to note length" action would help too.

## Setup choices that reduce mistakes

All of this is inference unless a source is given above.

| Choice | What it prevents |
| --- | --- |
| Pick the shortest note. Default to eighths, then sixteenths. | False short notes |
| Triplets off by default, switched on per capture or per bar | Triplet mix-ups |
| Capture swing pieces straight, with a swing setting | Triplets and dotted rhythms |
| Slow tempo, around 60 beats per minute | Most rounding errors |
| Latency test once per piano connection | A shift of every note |
| One-bar count-in, recording already on | A lost first note |
| Set pickup, key with major or minor, and key changes | Shifted bars, wrong spelling |
| No pedal, and hold notes for their full length | Wrong lengths and rests |
| Ignore very short, very soft notes, but show them as doubtful | Brushed keys |
| Mark doubtful notes in the check screen | Missed errors |
| Keep the raw MIDI and timing | Playing again when only a setting was wrong |

The last one matters. The app can then round again with another grid, without a new take.

## Suggested first build

1. Tonal for rounding and spelling, behind a small module of our own.
2. Our own code for chord grouping, lengths, rests and ties. The rules are small and easy to test.
3. Our own MusicXML writer, with the Ableton extension as an MIT-licensed example.
4. Test files: short self-made MIDI captures with a known right answer.

## Open points

- The user's real timing spread and chord spread. Record a few bars and measure.
- The best gap limit for rests, and the best chord window.
- Whether one voice per hand is enough for the test piece.
- Whether MuseScore opens the generated MusicXML cleanly, including swing.
- Whether the piano connection adds uneven delay. A latency test cannot correct that.
- Whether Tonal's experimental packages stay stable.
