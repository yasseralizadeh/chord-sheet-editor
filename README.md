# Chord Sheet Editor

Write guitar chord sheets for Persian and English songs and poems, then print them or save them as PDF.

Each bar is split into equal time slots (8 in 4/4), so a word typed under a slot is sung on that beat. The chord sits above the slot where it changes, and the strum pattern runs under every bar. Farsi sheets read right to left; English sheets read left to right.

**Open the editor:** https://yasseralizadeh.github.io/chord-sheet-editor/

It runs entirely in the browser. Nothing is uploaded, and the single `index.html` file also works offline.

## Features

- Farsi (RTL) and English (LTR) sheets, one working song per language
- Time signatures 4/4, 3/4, 2/4 and 6/8, with a strum pattern you set by tapping the arrows
- Chord autocomplete, chord diagrams, transpose ±1 semitone, capo
- `*` after a chord (`G*`) for a vocal entry a couple of strums late, drawn as a dotted lead-in
- ⊛ marks a finger-picking set at the end of a line; ×N repeats a line
- dim. (fade out) or cresc. hairpins next to a line's repeat count
- Right hand: strokes ↓ ↑ ⊓ V and ⊓V together (pinch); a p i m a finger pattern under the strum pattern in the header, and an optional p i m a row per line (on or off for every bar of the line at once), which starts as a copy of the header pattern and can then be changed for that bar
- Left hand per bar: an optional 6-string tab with fret numbers, on the same time slots as the lyrics
- Copy a bar and paste it onto another bar: chords, words, strums and picking
- Tap any strum arrow to change it for that bar only
- No fixed sections: label any line Intro, Verse, Chorus, Bridge, Solo or Outro by dragging the label from the Signs panel
- Line tools: + line above / below, New page here, Duplicate, Delete; Rows: hide or show a line's strokes, chords or lyrics (nothing is deleted)
- Empty chord and lyric rows take no room on paper
- Signs panel: drag string numbers, barre (C, C½ with fret), techniques (H, P, slide, vibrato, harmonic, P.M.), dynamics, fermata, repeats, segno, coda, D.C./D.S./Fine onto the sheet; they snap to the nearest slot
- Colour by hand: right hand in blue (strums, ⊓ down / V up pick strokes, accents, p i m a), left hand in red (chords, frets, string numbers, barre); words in black
- Accents: Shift+click a strum (or press and hold on a phone) to make it bold, in the pattern for every bar or in one bar
- Words that carry across a slot or barline stay joined (Persian letters keep their connected forms)
- Grey out unused slots at the end of a line, so a poem's next line starts on the next row
- Long songs flow onto extra Letter-size pages, numbered at the bottom
- Undo and redo (Ctrl/⌘+Z, Ctrl/⌘+Shift+Z)
- Save poems in the browser, or export and import song files (.json)
- Works on laptops and phones; on phones an on-screen key bar replaces Tab and Enter

## Keys

| Key | Action |
| --- | --- |
| Space (at the end of a word, or in an empty slot) | Next slot |
| Tab | Next slot; the word continues (letters stay joined) |
| Shift+Space | A real space inside a slot |
| Enter | Next line |
| Backspace in an empty slot | Previous slot |
| Ctrl/⌘+Z, Ctrl/⌘+Shift+Z | Undo, redo |
| Shift+click a strum arrow | Accent on/off |

## Examples

- [Hafez, ghazal 1 (Farsi, 4/4)](examples/hafez-ghazal-1.pdf)
- [Amazing Grace (English, 3/4)](examples/amazing-grace.pdf)

Both texts are in the public domain.

## Building

`index.html` is generated from `src/editor.src.html` with the fonts embedded:

```
python3 tools/build.py
```

## Fonts

[Vazirmatn](https://github.com/rastikerdar/vazirmatn), [Lalezar](https://github.com/BornaIz/Lalezar) and [Barlow Condensed](https://github.com/jpt/barlow) are used under the SIL Open Font License 1.1.

---

© YasserAlizadeh
