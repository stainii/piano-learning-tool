# Piano Learning Tool

A piano teacher that listens while you play. It reads the notes from a digital piano over MIDI and links music theory to what you are playing.

**Status: planning.** There is no code yet. The plan lives in this repo's GitHub issues.

## The idea

1. **Read along:** play a score. The app explains the harmony and gives feedback on notes, rhythm and dynamics.
2. **Improvise:** get scales, chord tones and small exercises that fit the piece.
3. **Write together:** play an idea. The app notates it and suggests a continuation, a bass line or other chords.

## First design (a proposal, not decided)

| Part | Job |
|---|---|
| MIDI input | Reads notes, velocity and pedal |
| Score | Loads and shows a MusicXML file |
| Follower | Matches what you play to a place in the score |
| Theory engine | Finds key, chords and non-chord notes with fixed rules |
| Teacher | A language model that explains and suggests |
| Sketchbook | Stores your ideas and exports them |

The theory engine supplies the facts. The language model explains them.
