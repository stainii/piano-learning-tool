# Which libraries show MusicXML and recognise chords?

Research for [issue 4](https://github.com/stainii/piano-learning-tool/issues/4). Checked on 28 December 2026.

How to read this file:

- **Confirmed** means a linked source states it: official docs, source code or a package registry.
- **Inference** means it is our own conclusion.
- We read docs and source code. We ran no library, so nothing here is tested.
- Versions and dates come from the live npm registry, Maven Central, PyPI and GitHub.
- Accuracy figures come from the library authors.

## Recommendation

| Job | First choice | Fallback |
| --- | --- | --- |
| (a) Show, colour, click | `@stringsync/vexml` | OpenSheetMusicDisplay (OSMD) |
| (b) Read, change, write | `@stringsync/mdom` | `musicxml-io` |
| (c) Theory | `@tonaljs/harmony` and `tonal`, plus our own rules | `music21` (Python), only if the first choice fails our tests |

All first choices are TypeScript or JavaScript with permissive licences. `mdom` also has some MPL-2.0 files.

**(a) Use vexml.**
Confirmed: it reports clicks on notes and [colours single notes](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/README.md#pointer-events).
Its [live mode](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/skills/vexml/references/editing.md) follows each edit, and redraws only the affected systems when line breaks stay the same.
Inference: it fits best, because showing and editing share one score model.

**(b) Use mdom.**
Confirmed: vexml [draws an mdom document](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/README.md#notation-and-tablature).
mdom can change a pitch, delete a note, turn a note into a rest, and undo. It [keeps unknown tags when it writes](https://github.com/stringsync/mdom/blob/9d795335cd828dd6309ec81c2ec5015001100314/packages/mdom/README.md).

**(c) Use tonal's packages, and write the note labels ourselves.**
Confirmed: [`Harmony.analyze`](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/harmony/README.md) finds chords and keys over time from timed notes.
[`Key.analyzeChord`](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/key/README.md#keyanalyzechord) then gives the Roman numeral.
We found no function in tonal that labels non-chord notes.

**Main risk (inference).** vexml and mdom are young and depend on one main author. `@tonaljs/harmony` is ten days old and calls itself experimental. Pin exact versions and put each library behind a small interface of our own. A short prototype should come before a final choice.

## (a) Show MusicXML, colour notes, handle clicks

| Library | Licence | Last release | Activity | Language |
| --- | --- | --- | --- | --- |
| [vexml](https://www.npmjs.com/package/@stringsync/vexml) | MIT | 2.10.0, 2026-12-25 | [44 stars](https://github.com/stringsync/vexml), one main author; 1.0.0 came out on 2026-07-02 | TypeScript |
| [OSMD](https://www.npmjs.com/package/opensheetmusicdisplay) | BSD-3-Clause | 3.0.0, 2026-11-21 | [2,061 stars](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay), last push 2026-12-02 | TypeScript |
| [Verovio](https://www.npmjs.com/package/verovio) | LGPL-3.0 | 6.5.0, 2026-12-20 | [1,009 stars](https://github.com/rism-digital/verovio), last push 2026-12-27 | C++, used as WebAssembly |
| [alphaTab](https://www.npmjs.com/package/@coderline/alphatab) | MPL-2.0 | 1.9.0, 2026-10-31 | [2,012 stars](https://github.com/CoderLine/alphaTab), last push 2026-12-28 | TypeScript |
| [VexFlow](https://www.npmjs.com/package/vexflow) | MIT | 5.12.0, 2026-12-17 | [286 stars](https://github.com/vexflow/vexflow), last push 2026-12-22 | TypeScript |

| Library | Colour one note | Click on a note | Redraw after an edit | Main limit |
| --- | --- | --- | --- | --- |
| vexml | [Yes](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/README.md#playback-cursor) | [Yes, and it leads to the note in the score](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/skills/vexml/references/score-inspection.md) | [Built in](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/skills/vexml/references/editing.md) | Young. Draws on [canvas](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/ARCHITECTURE.md), so notes are not page elements that CSS can style |
| OSMD | [Yes, without a new render](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo) | [You convert the click position and ask for the nearest note](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo) | Load the changed MusicXML and render again | [Its README says it is not a full editor](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/3bfed9f002360c06ee036272fb412d4e2d2edb83/README.md#limitations) |
| Verovio | [Yes, through CSS or SVG](https://book.verovio.org/interactive-notation/css-and-svg.html) | Yes, with normal page events on the SVG note (inference). It [keeps the MusicXML note id](https://github.com/rism-digital/verovio/blob/version-6.5.0/src/iomusxmlinput.cpp) | Load and render again | Its [edit functions](https://book.verovio.org/toolkit-reference/toolkit-methods.html) are marked experimental, "not to rely on" |
| alphaTab | [Yes, with a note style](https://github.com/CoderLine/alphaTab/blob/69f44441ab689354ae08790e1ffc11380f2fb670/packages/alphatab/src/model/Note.ts) | [Yes, if `includeNoteBounds` is on](https://github.com/CoderLine/alphaTab/blob/69f44441ab689354ae08790e1ffc11380f2fb670/packages/alphatab/src/AlphaTabApiBase.ts) | [Takes a hint for the first changed bar](https://github.com/CoderLine/alphaTab/blob/69f44441ab689354ae08790e1ffc11380f2fb670/packages/alphatab/src/rendering/IScoreRenderer.ts) | [Reads MusicXML but does not write it](https://github.com/CoderLine/alphaTab/blob/69f44441ab689354ae08790e1ffc11380f2fb670/README.md) |
| VexFlow | Yes, but we build it | We build it | We build it | Low-level drawing. We found no MusicXML reader in its source |

### Is redrawing after an edit workable?

**Yes with vexml, by design (confirmed in docs, not tested).** The view follows every edit, undo and redo. It keeps the cursor and scroll position.

**Probably yes with OSMD and Verovio (inference).** Both would load the whole changed score again. We expect that to be fast enough for a short piece, since edits happen while checking a capture and not while playing. We did not measure it.

While you play, only colours change. None of the first four libraries needs a new layout for that, except possibly alphaTab, where we did not check.

### An accidental trap in vexml

This matters because the app creates its own scores.

- vexml works out missing accidentals only if the file [declares that it leaves them out](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/packages/vexml/inferred-accidentals.ts).
- mdom's [`setPitch`](https://github.com/stringsync/mdom/blob/9d795335cd828dd6309ec81c2ec5015001100314/packages/mdom/note.ts) replaces only the pitch. An old accidental sign stays in the file.
- vexml's own [pitch edit](https://github.com/stringsync/vexml/blob/259a4a11ba2be130e649e19714547e174523076d/packages/vexml/pitch-edit.ts) removes the old sign. It refuses tied notes.

Inference: our code must write the right accidentals, or add that declaration. It must also handle pitch changes on tied notes.

## (b) Read, change and write MusicXML

| Library | Licence | Last release | Activity | Language | Limits |
| --- | --- | --- | --- | --- | --- |
| [mdom](https://www.npmjs.com/package/@stringsync/mdom) | MIT and MPL-2.0 | 0.10.1, 2026-12-19 | [First released 2026-06-21, one author](https://github.com/stringsync/mdom) | TypeScript | Below version 1.0 |
| [musicxml-io](https://www.npmjs.com/package/musicxml-io) | MIT | 0.15.0, 2026-12-16 | [9 stars, one main author](https://github.com/tan-z-tan/musicxml-io) | TypeScript | [README warns that the API is not stable](https://github.com/tan-z-tan/musicxml-io/blob/ba6300250b3ce6c2a7accda2263338a4929f76a2/README.md) |
| [music21j](https://www.npmjs.com/package/music21j) | BSD-3-Clause | 0.25.0, 2026-12-23 | [189 stars](https://github.com/cuthbertLab/music21j) | TypeScript | [Its writer has many open TODOs](https://github.com/cuthbertLab/music21j/blob/daf7aafa50fa0e1404640a6f7d173be6003893fa/src/musicxml/m21ToXml.ts) |
| [Verovio](https://www.npmjs.com/package/verovio) | LGPL-3.0 | 6.5.0, 2026-12-20 | See (a) | C++ / WebAssembly | MusicXML export is new in 6.5.0 and called an [initial implementation](https://github.com/rism-digital/verovio/blob/version-6.5.0/CHANGELOG.md) |
| [Smoosic](https://www.npmjs.com/package/smoosic) | MIT | 2.0.7, 2026-12-17 | [35 stars](https://github.com/Smoosic/Smoosic) | TypeScript | A [full notation editor](https://github.com/Smoosic/Smoosic/blob/master/README.md) with its own score format; more than we need |
| [ProxyMusic](https://repo1.maven.org/maven2/org/audiveris/proxymusic/) | LGPL-3.0 | 4.0.3, 2024-09-20 | [Last push 2024-09-20](https://github.com/Audiveris/proxymusic) | Java 17 | [About 325 classes generated from the MusicXML schema](https://github.com/Audiveris/proxymusic/blob/26030ce2fe88f8e38673a1804ecfcc1947be461b/README.md). It offers no musical edit commands |
| [wmn4j](https://repo1.maven.org/maven2/org/wmn4j/wmn4j/) | MIT | 0.7.8, 2026-10-17 | [17 stars, alpha](https://github.com/otsob/wmn4j) | Java 21 | [Scores cannot be changed in place](https://github.com/otsob/wmn4j/blob/1eea02fe2d5e74bdeb7dbd8fb2dd5c1818d5cc8b/README.md); an edit builds a new object |
| [sheetmusic4j](https://repo1.maven.org/maven2/com/sheetmusic4j/core/) | Apache-2.0 | 0.1.0, 2026-12-21 | [27 stars, repo created July 2026](https://github.com/sheetmusic4j/sheetmusic4j) | Java 21 | Views are for JavaFX, not the browser. It [loses some details](https://github.com/sheetmusic4j/sheetmusic4j/blob/12488cb8d8ed5853ea3d26d1ed29d1158989c4d1/README.md#format-fidelity) when it saves MusicXML |

If the server is Java, it can store MusicXML as text and leave edits to the browser (inference). Then no Java MusicXML library is needed. If Java must edit scores itself, ProxyMusic covers the format most fully, but our own code must do every musical edit.

## (c) Keys, chords, Roman numerals and non-chord notes

"In context" means the library uses the notes and chords around a moment. "By name only" means you hand it notes and it names the chord.

| Library | Licence | Last release | Language | Chords | Keys | Roman numerals | Non-chord notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [@tonaljs/harmony](https://www.npmjs.com/package/@tonaljs/harmony) | MIT | 0.1.1, 2026-12-23 | TypeScript | **In context** | **In context**, also key changes | No, use `tonal` | Counted as less important, not labelled |
| [tonal](https://www.npmjs.com/package/tonal) | MIT | 6.20.1, 2026-12-23 | TypeScript | [By name only](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/chord-detect/README.md) | [One key for a set of notes](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/key/README.md#keydetect) | [Yes, from key, chord and neighbour chords](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/key/README.md#keyanalyzechord) | No |
| [music21j](https://www.npmjs.com/package/music21j) | BSD-3-Clause | 0.25.0, 2026-12-23 | TypeScript | By name only | No key finder found | Builds chords from numerals; we found no function for the reverse | No; [`chordify` "does not yet work"](https://github.com/cuthbertLab/music21j/blob/daf7aafa50fa0e1404640a6f7d173be6003893fa/src/stream.ts) |
| [wmn4j](https://github.com/otsob/wmn4j) | MIT | 0.7.8, 2026-10-17 | Java | No chord finder found | [One key for a passage](https://github.com/otsob/wmn4j/blob/1eea02fe2d5e74bdeb7dbd8fb2dd5c1818d5cc8b/src/main/java/org/wmn4j/analysis/harmony/KSKeyAnalysis.java) | None found | None found |
| [music21](https://pypi.org/project/music21/) | BSD-3-Clause | 10.5.3, 2026-12-22 | Python | From stacked notes | [Yes, also per bar](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/analysis/floatingKey.py) | [Yes, from a chord and key](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/roman.py) | [Tests if a note could be a passing or neighbour note](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/voiceLeading.py) |

music21 is listed because it is the only one here with tests for passing and neighbour notes. Those tests look at three notes in a line. They [do not check whether the note is outside the chord](https://github.com/cuthbertLab/music21/blob/99d87d48f1310883d426e92f441931994313c0a7/music21/voiceLeading.py). Python would add a second runtime for rules we can write ourselves (inference).

### Limits of `@tonaljs/harmony`

All confirmed in its [README](https://github.com/tonaljs/tonal/blob/65ce7d8a9bbf614492af1d4c40a4f98b0108f742/packages/harmony/README.md):

- It is not part of the `tonal` package yet. A minor version may change its API.
- The author reports the right chord root 69.9% of the time on classical scores, and 90.6% on pop songs.
- The author reports the right key 82.3% of the time on classical scores, and 74.0% on pop songs. Most of the pop errors mix up a major key and its relative minor.
- It names chords badly from a melody alone.
- You can give it a fixed key.

The same package has `Harmony.spell`, which picks note names for MIDI numbers, such as C# or Db. That could help with capture ([issue 1](https://github.com/stainii/piano-learning-tool/issues/1)).

Inference: the app already asks for the key before a capture, so pass that key in. This removes one source of errors. Analyse both hands together, because the melody alone is not enough. Some chord names will still be wrong, so the app needs a way to show doubt or to let you correct a chord.

## Gaps our own code must fill

All of this is inference from the tables above.

1. **Non-chord notes.** Compare each note with the chord found at that moment. Then label passing notes, neighbour notes and suspensions by how the line moves. Decide first which notes form one line.
2. **The link between score and theory.** Turn mdom notes into timed events for `@tonaljs/harmony`: join tied notes, handle both staves, and keep a link back to each note.
3. **Doubt.** `Harmony.analyze` returns chords without a score per chord. `Harmony.match` does give scores, so it could flag close calls.
4. **Accidentals and tied notes** when a pitch changes, as described above.
5. **Writing results into the score**, if we want chord symbols printed. mdom can [add a chord symbol](https://github.com/stringsync/mdom/blob/9d795335cd828dd6309ec81c2ec5015001100314/packages/mdom/README.md#crud).
6. **Right and wrong notes.** No library here was checked for matching played notes to the score. We assume that is our own code.

## Considered and dropped

- [abcjs](https://github.com/paulrosen/abcjs) draws ABC notation, not MusicXML.
- [webmscore](https://www.npmjs.com/package/webmscore) had its last release on 2023-01-24.
- [musicxml-interfaces](https://www.npmjs.com/package/musicxml-interfaces) is AGPL-3.0, with its last release on 2022-08-18.
- [teoria](https://www.npmjs.com/package/teoria) had its last release on 2017-07-02.

## Open points

- Does vexml draw the DuckTales test piece well, with two staves and several voices? A prototype must show this.
- Does a file written by mdom open cleanly in MuseScore, and the other way round?
- How good are the chords from `@tonaljs/harmony` on the test piece?
- How long does OSMD take to load and render the test piece again, if we need the fallback?
