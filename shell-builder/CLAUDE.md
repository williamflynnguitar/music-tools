# Shell Voicing Builder

Practice tool for the "Shell Voicings 101" chapter of the Jazz Guitar Technique
Handbook (pp. 45–51). Students construct shell voicings by rule, mobilize the
B and E strings, and see the chord that results. Companion to Box Buddy, which
uses the same engine to generate handouts.

Single self-contained `index.html`, no dependencies, no build step, no browser
storage (quiz streaks live in memory only). Follows the root `CLAUDE.md`
visual conventions.

## What it teaches
- The string roles: roots on E/A, 3rds and 7ths on D/G, extensions on B/E.
- 6R vs 5R (which of 3/7 sits on the D string flips).
- The five structures (p. 50 to-do list), in order: 3-note with root,
  4-note with root, 2-note rootless, 3-note rootless, 4-note rootless.
- Mobilization: B string ±2 frets, E string +2/−1 (we allow +3 so a 6R
  dominant can reach #9), and what each move produces.
- The allowed-extension list per quality (p. 49), with dominants split into
  unaltered and altered.
- The "black diamond" convention: in rootless structures the root is drawn
  as a diamond where it used to be, to be visualized, not played.

## Architecture
- `QUAL` / `DEG` / `nearestFret`: same engine as Box Buddy. Keep them in sync.
- `buildVoicing(state)`: computes the voicing from root, root string,
  quality, structure, and per-string fret offsets from the defaults.
- `degName(offset, quality)`: names a semitone offset above the root in
  context (3 semitones is b3 on minor qualities, #9 otherwise; 8 is #5 on
  dominants and augmented chords, b13 elsewhere; 9 is 6 on 6th chords).
- `nameChord(root, quality, degrees)`: Handbook-style symbols (^7, -7, ø7,
  °7). Climbs 7→9→11→13 where idiomatic (13 needs a 9 except on dominants;
  11 needs a 9 except on minor qualities), 6th chords become 6/9, remaining
  alterations are appended, other naturals go in parentheses.
- `judge(voicing, state)`: one message per mobile string: doubling a middle-
  string tone (warn), extension not on the list (bad), altered dominant
  (ok), the Handbook's b3-on-B 5R shape for ø7/°7 (ok). The readout shows
  the most serious one.
- Reference panel is computed live from the engine (mobilization tables show
  the actual fret and resulting degree for the current chord), so it can't
  drift from the diagram.
- Quiz: random root/root string/quality/structure (3- or 4-note rootless)
  with random legal offsets; four choices, distractors are other legal
  voicings on the same root. "Hard" adds altered dominants, 6th chords and
  minor-major. Dots are unlabeled until answered.

## Through changes (added)
- Third mode: the current structure through the Handbook's practice progressions
  (pp. 86–95) and the leadsheets (pp. 109–123), or a pasted chart. The
  progressions/tunes table and the chord parser are copied from Inversion Drill
  between `===== progressions ===== ` markers — keep byte-identical.
- `buildAt(pc, quality, structure, rs, rf, off)` is `buildVoicing` parameterized
  by explicit root fret; `buildVoicing` still picks the lowest position.
- Voice leading: each root takes 6R or 5R and the octave whose root fret moves
  least from the previous chord (`progVoiceLead`); travelling extra frets is
  accepted when it is the only way to voice a requested alteration
  (`pickOffsets` — e.g. b9 only exists on the 5R B string, so G7b9 goes 5R).
  Alterations in the symbol go to B/E via legal offsets when the structure has
  those strings; unreachable ones stay in the label only.
- Rendered as a slash chart (4-bar systems, symbols above their beats, shell
  diagram with ghost roots above each symbol, 6R/5R + fret tag). `diagram()`
  gained a `W` option that scales the drawing; small sizes drop labels.
- Audio: one-shot strum on click (chart chords and the Build/quiz diagram);
  not a time reference, so no lookahead scheduler.

## Mobilization windows (Sep 2026)
There is no per-quality extension-availability table: what the +/− controls
can reach is emergent from the default B/E-string degree plus the fret
window. The B window is ±2 frets around the root's fret (where the 5th
sits). The 6R dominant's default (13) sits two frets *above* the root's
fret, so its stored offsets run −4..+2 (`v.bDef==='13'` in `move`,
`mobTable`, `pickOffsets`) — with plain ±2-from-default, #11 was
unreachable on 6R dominants entirely. Walk-down: 13→#5→5→#11→11.
Still unreachable, RULED book-faithful (pp. 49–50 verified): natural 11
on 5R minor-family qualities (m7/m6/mMaj7), and #11 on 5R dominants in
structures without the E string — outside the book's printed windows,
leave them be.

## Mobile through-changes (Sep 2026)
`body.prog-on .app` outranks `.app`'s own media query, so it needs its own
narrow-viewport override or phones keep the 300px sidebar. Below 560px the
chart goes one bar per line so two-chord bars keep two full-size shells
side by side and still read as one bar (beat row underneath). The same
treatment lives in Inversion Drill (`.sys`) and Box Buddy (`.chart`,
screen-only so printed handouts keep 4-bar systems).

## Per-chord editor in Through changes (Sep 2026)
Before this, Through changes held one global state: the sidebar Structure
list re-voiced every chord, which is what a student hit in a lesson
("that's changing all of them"). Structure was the *only* voicing control —
there is no inversion or string-set state in this app.

- `progEdit` maps `bar:slot:chordText` → `{struct?, rs?, rf?, off?}`, cleared
  when the progression changes. The chord's own text is in the key, so an
  edit in a typed chart belongs to that chord and drops when it is retyped.
  In memory only, per the no-storage rule.
- **Edits never re-lead the rest of the chart.** `progVoiceLead` still walks
  the automatic chain and `prev` follows the *automatic* pick, so editing one
  chord leaves every other chord where it was (William's ruling; the
  alternative, re-leading downstream, is a "re-lead from here" button if he
  ever wants it).
- A structure or position change re-picks the offsets through `pickOffsets`
  (now taking an explicit structure) and then `snapToOffered`, so an edited
  chord always lands on a note the picker would offer. Choosing a B or E note
  pins struct/rs/rf/off together.
- `extOptions` is the availability engine: the book's windows, then `judge()`,
  then `symbolAllows`, then hand span — four frets or fewer offered, six or
  more never. **Five frets (`span===4`) is offered, RULED 2026-09-12:** William
  played all 18 five-fret cells the generator can reach and kept every one ("I
  can play them all"). There is no `SPAN4_KEEP` whitelist here any more — those
  18 are the complete set over every quality × root string × structure × fret
  1–15, so a whitelist naming all of them was a no-op. Unlike triad-voicings,
  where he cut 21 of 23, nothing is excluded on span alone.

  Two things to carry forward. The ruling is **his** hand: these are grips a
  professional reach accepts, and the students are the other half of the
  audience, so a Ready/stretch caveat or a position floor is the obvious place
  to go if a student can't hold one. And the rule is now span-based rather than
  enumerated, so a **new quality or structure added to `QUAL`/`STRUCT` will have
  its five-fret cells offered automatically** — re-run the enumeration and show
  him the new grips rather than assuming the ruling covers them.

  The 18 as played, all of them in the 4-note rootless structure
  (`quality|rootString|structure|B+E`):

  ```
  6|5|4|R+6        7|6|4|#11+#9     7|5|4|b9+b7      7|5|4|9+b7
  7|5|4|#9+b7      7|5|4|R+13       maj7|5|4|R+13    7sus|5|4|R+13
  m7|6|4|11+9      m7|5|4|R+13      m7|5|4|9+13      m6|6|4|11+9
  m6|5|4|R+6       m6|5|4|9+6       m7b5|6|4|11+9    mMaj7|6|4|11+9
  mMaj7|5|4|R+13   mMaj7|5|4|9+13
  ```
- **Name collision hazard.** The shared progressions block carries its own
  `degName(pc, step, semi)` (a key-transposition helper). Shell Builder's own
  chord-degree namer is therefore called `shellDeg(off, qKey)`: when the block
  arrived in Sep 2026 the two collided, the later declaration won, and every
  B/E-string degree silently became a note letter or "undefined" — which in
  turn made every `judge()` ruling a no-op. Do not rename `shellDeg` back, and
  check for this whenever the block is re-synced into another tool.
- `symbolAllows`: **a plain dominant is open to every extension it can
  reach** — William, Sep 2026: "extensions depend on harmonic context. That's
  what developing a good harmonic concept as a player is all about." An
  explicitly altered symbol takes the altered list only (no natural 9 or 13,
  and no natural 5 once the symbol carries #5/b13).
- `subLabel` is his stand-in rule, **not printed on pp. 45–51**: where the
  structure has a B string but no E string, a 6R B string can't reach b9 so
  b13 stands in ("b13 for b9"), and a 5R B string can't reach b13 so b9 does.
  A 6R B string can't reach #9 either, and the #5 stands in ("#5 for #9",
  2026-09-14). The chart keeps the written symbol.
- **Students choose among what is written (RULED 2026-09-13).** William: "Keep both and
  students will learn to judiciously choose based on what's available to them. They need to
  experience seeing two extensions and picking one to play. Same with Ab7#11. A student needs
  to learn that implies a natural 9 if the 9 is the only thing available to them." This is a
  teaching ruling, so it governs the PICKER, and the generator is deliberately left alone —
  verified byte-identical across all 54 progressions and tunes. Two changes:
  - `symbolAllows` always offers a tension the symbol writes. G9#5 writes two tensions and
    structure 1 has one slot, so no position fits both: the 5th-string root reaches the 9,
    the 6th-string root the #5. The picker used to refuse the written 9 outright (offering
    `R b9 #9` while the engine sounded the 9), so a student never saw the second extension.
    It now offers both, one per position. The Sep 11 ruling still holds for naturals a symbol
    does not write: a 7b9 still withholds an unwritten 9 or 13.
  - `subLabel` suggests a stand-in only when nothing written can sound. G9#5 on the 5th-string
    root reaches its written 9, so "b9 for b13" no longer steers a student to an unwritten
    note. And a #11 chord now teaches its inference: where the #11 is out of reach, **"9 for
    #11"** (or "13 for #11" if only the 13 is), because the lydian dominant a #11 implies
    carries those naturals. The 13 half was my extension of his reasoning, and he kept it
    ("keep the 13 for #11 too").
  The engine keeps sounding whichever written tension the position reaches — G7#5 in one bar
  of I Hear A Rhapsody and G9 in another — which is now the point rather than a defect: the
  student meets the same symbol with two different answers available.
- **The symbol wins, always (RULED 2026-09-12: "written alterations should
  always win").** Every rule below decides only what the chart leaves open. A
  written alteration is voiced if it can be reached and stands in if it cannot;
  nothing — not the minor-resolution default, not the tritone-sub rule —
  overrides a note the transcriber wrote. Mechanically this is three separate
  guards that happen to agree, so check all three when adding a rule: `want`
  scores +6 and outranks every preference, `pinsSixth` suppresses the minor-V
  default when the symbol names its own sixth, and the sub penalty excludes any
  degree in `want`. Verified: `Db7b9` into `Cmaj7` keeps its b9 though it is a
  substitution, `G13` into `Cm7` keeps its natural 13, and the plain versions
  of both take the rule instead.
- **A written alteration must sound, or its stand-in must (RULED 2026-09-12,
  "b13 for b9").** `pickOffsets` used only to *reward* a requested alteration,
  so where one was unreachable every candidate scored zero and the winner fell
  out of 0.1 of fret travel. 22 chords in the library sounded no alteration at
  all: a chart reading `G7b9` was voiced `R b7 3 13` and named **"G13"**, while
  the picker beside it printed `subLabel`'s "b13 for b9". The generator now
  takes that same stand-in — the b13 for an unreachable b9 at 6R, the b9 for an
  unreachable b13 at 5R — so those 17 `7b9` chords now sound and name the b13.
  **"#5 for #9"** joined them on 2026-09-14 ("the rule is sharp 5 for sharp 9"),
  as a third `standIn` pairing and a new `subLabel` line, both on dominants
  only (on Δ7#5 the #5 is the chord's own fifth, not a stand-in). It changes
  no library chart in any structure. The library has two #9 chords, Blue
  Bossa's G7#9, and wherever they land on the 6th-string root the #9 either
  sounds on the E string or there is no B string. It shows when a 7#9 sits on
  the 6th-string root in structure 1 or 3, which a typed chart can do
  (`Cmaj7 | C7#9` in structure 1 lands at 6R 8fr). The picker now labels the
  #5 "#5 for #9", and `pickOffsets` picks it by rule. An edited chord already
  landed on the #5 before, but only by accident: the picker refuses the
  unwritten 13 on an altered symbol, and `snapToOffered`'s tie between the #5
  and the b7 went to whichever came first. An unedited 7#9 on the 6th-string
  root used to sound the 13 unless it was resolving to minor (then the b13
  default already gave it the same note), and now sounds the #5.
  Voice Leading carries all of these rulings. Box Buddy carries the stand-ins
  only and keeps the 13 as every dominant's default, by William's choice for
  a tool aimed at music educators; see both CLAUDE.md files.
  The three `G9#5` in I Hear A Rhapsody and two `Ab7#11` in Stella that
  had no pairing are settled by the "students choose" ruling below.
- **Into a minor chord the sixth defaults to the b13 (RULED 2026-09-12,
  "default to b13 on minor ii-V").** `pickOffsets` takes an `intoMinor` flag
  that `progVoiceLead` derives from the *next sounding chord*, not from the ii
  before it — the b13 earns its place by being the target's own minor third,
  and the natural 13 is that target's major third, so the target decides. The
  rule declines a natural 13, and a symbol naming its own sixth (`13b9`,
  `7b13`) still wins. On an altered dominant that is all it does; nothing
  displaces a natural 5. A plain dominant reaches for the b13 outright (next
  sentences), and on the 5th-string root's 4-note rootless shape that puts the
  b13 on the E string in place of the natural 5: `3 b7 9 b13`, not
  `3 b7 9 5`, on 19 chords in the library (Am7 D7 Gm7 in six of them).
  **RULED 2026-09-14, "Keep the b13"**, after William played both on all 19;
  this sentence used to claim the 5 was never pushed aside. Voice Leading's
  rootless shells follow it; Box Buddy keeps the 5 there under its own 13
  default. Scope: **plain
  dominants too, extended 2026-09-12** on his say-so. That is the one place
  the default overrides "a plain dominant is open to everything" — that ruling
  governs what the picker *offers*, this governs only what the generator
  reaches for first. A plain dominant needs the b13 chosen outright rather
  than merely left standing, because with no requested alteration the choice
  would otherwise fall to a 0.1 tiebreak between the b13 and a doubled b7.
  At the default
  structure the two rulings coincide, so the visible effect is the stand-in;
  the b13 rule does independent work on the 6R 4-note-rootless shape, where the
  B string is free to take either sixth (`D13b9` into major, `D7#5b9` into
  minor).
  **"Resolving" means root down a perfect fifth, not merely "a minor chord
  comes next."** Of the 298 dominant/minor pairs in the library only 169 are a
  real V-i, and altering the rest would have been actively wrong: 33 are
  same-root modal shifts (rhythm changes' `G7` into `Gm7`), and in 24 more —
  `G7` into `Em7` — the natural 13 of the G7 *is* Em7's root, so declining it
  throws away a common tone. Take the "A" Train's `D7#11` into `Dm7` is the
  same trap, and `D13#11` is the sound of those bars. A first pass keyed on the
  target's quality alone changed 24 tunes; keyed on the resolution it changes 7.
  The tritone substitution is deliberately not caught by that test — see below.
- **A tritone substitution takes only natural extensions (RULED 2026-09-12,
  "tritone subs should never use altered extensions. Always natural
  extensions").** A `bII7` is a lydian dominant, and the tensions of the chord
  it stands in for come back as its own natural ones: the b9 of the original is
  the sub's 5th, its #9 the sub's 13th, its b13 the sub's 9th. So a sub draws
  only from the dominant's `allowed` list — 9, #11, 13 — and never from
  `ALT_ONLY` (b9, #9, b5, #5, b13). `#11` counts as natural here because it is
  diatonic to that lydian dominant, which is also why the dominant's own
  `allowed` list already carries it.
  Detection is root motion down a semitone, whatever the target's quality.
  All 29 subs in the library already came out natural, so the rule changed
  nothing — it was emergent from the default offsets rather than stated, and
  nothing held it for a per-chord edit or a new tune. **A written alteration
  still wins** (his ruling, above): a chart spelling `Db7b9` has decided for
  itself. No tune in the library does. If both this and the minor-resolution rule ever read true
  the sub wins, since a `bII7` is not a V of that minor; they cannot both fire
  from the same progression (one is a semitone down, the other a fifth) but the
  precedence keeps the degenerate case — a doubled b7 and no extension at
  all — from being reachable.
- The sounding note is always shown, tagged "as generated", and the E row stays live rather
  than dimming to a dead end — originally because a plain `pickOffsets` could put a natural 13
  under a 7b9 the picker would not offer. The question that raised ("should the automatic
  voicing follow the altered rule too?") is **settled**, and it turned out to be the wrong
  question: see the Sep 2026 rulings above on stand-ins, the minor-resolution b13, tritone subs,
  written tensions and students choosing. At the default structure the generator now builds
  nothing the picker refuses (0 of 1853 chords).
- **Only holdable positions (Sep 2026).** `nearestFret` never goes below the nut, so a
  middle-string note that belongs under fret 0 can only wrap up an octave. Bbm7 from the 5th
  string at fret 1 put its b3 on the 4th string at fret 11 — a ten-fret grip — and the position
  search accepted it because nothing measured the grip. 8 chords in the default chart: both
  cycle presets, All The Things You Are, Donna Lee (three) and Out Of Nowhere (two). Both the
  position search in `progVoiceLead` and the editor's `positionsFor` now skip any root position
  whose shape spans six frets or more — the limit `extOptions` already enforces on B and E — and
  a chord with no compact position anywhere keeps its narrowest rather than none (none do: 1475
  positions offered across every quality, root and structure, 0 unplayable, 0 chords stranded).
  The 8 moved to a compact 6th-string root at fret 6; nothing else in the library moved.
- Editor placement: after the system on a wide screen (a system is one row);
  inside the system, directly after the tapped bar, below 560px, where the
  system stacks one bar per line and "after the system" would be off screen.
  `progNarrow` tracks the breakpoint and a resize re-renders across it.
- Re-rendering anchors on the selected chord's screen position and scrolls
  back by the delta, so opening the editor never slides the chart under a
  thumb. Escape deselects.

## Next
- Extension Quiz variant where the student must *build* a named chord.
- William's keep/cut on the 23 five-fret cells, then fill `SPAN4_KEEP`.

## Doubled 7th (Sep 2026 D-review)
William reviewed all 12 reachable doubled-7th cells (D1–D12). judge() now
treats a mobile-string 7th double (pc match, so 6-chords' 6 counts) as a
first-class option — k:'ok', "doubles the … — a legitimate thickening of
the shell" — with one exception: m7 from 5R (E +3) keeps the caution, per
his "isn't really playable but leave it in". The two cells he ruled
unplayable are removed from the walk instead: °7 and Δ7#5 from 5R cap the
E string at +2 (move, mobTable, pickOffsets). Doubled 3rds keep their
existing caution. The °7 °7-labeled-"13" mislabel is moot — the only
position that produced it is the removed °7 5R E+3. The E reference
table now shows the +3 row where it is walkable (it was always walkable
but never displayed).

## Dominant 7sus (Sep 2026, off-book addition)
`QUAL['7sus']`: third slot holds the **4** (the D/G-string tone that
replaces the 3rd), b7 seventh, `sus:true`. The sus flag gives it the
dominant's 6R B-string default (13, so the −4..+2 walk applies:
13→b13→5→#11→4) and lets `nameChord` climb to 9sus/13sus; 5R defaults are
the usual 9 (B) and 5 (E). `degName` labels 5 semitones "4" (not "11")
when the third slot is a 4. Extras: judge warns when a mobile string adds
the natural 3 ("resolves the sus"); b7 doubles get the blessed message
like dominants; allowed extensions are 9 and 13 only (no altered list —
flag if susb9 should exist). The shared parser (byte-identical with
Inversion Drill) maps sus/sus4 suffixes to '7sus' **only where
`QUAL['7sus']` exists**, so the drill still folds sus into plain 7.
In the quiz it appears in Hard mode. p. 49 has no 7sus row — William
requested the quality; the extension list is mine, awaiting his check.

## Practice strip (Sep 2026)
Carries the shared bottom strip (Metronome and Benchmarks; this page's list is generated from `briefs/benchmarks.md` — edit it there and run `node scripts/benchmarks-sync.js`) — see root `CLAUDE.md`, "Practice strip". Synced from `arpeggios-deck` by `scripts/strip-sync.js`; never hand-edit the copy. Strums are one-shots, not timekeeping, so nothing calls `pfMetronomeStop()`.

## Typed charts: the forgiving reader (Dec 2026)
A student typed his own progression and it did not lay out as he expected.
The shared parser dropped any symbol it could not read without a word
(`Cmi7`, `Cma7`, `CM`, `C△7`, `dm7`, `Dm7,`), read `/` as "the same chord
again" (so `Dm7 / / /` drew four shells in a bar), made `%` repeat the last
chord and not the last bar, lost the 9 of `C6/9`, and ignored line breaks.

- `readChart` / `chartSym`, between `===== chart reader =====` markers, sit
  outside the shared block. **The shared parser is untouched** and still
  byte-identical with Inversion Drill; presets still go through `parseInput`
  and four-bar systems, verified unchanged.
- Rules: commas and semicolons separate like spaces; `||`, `|:`, `:|` are bar
  lines; with no bar line anywhere each chord is a bar; `/` is a beat the
  chord before it holds, and sets the bar's column widths (`Dm7 / / G7` is
  3fr 1fr); `%` alone, or a bar of nothing but slashes, repeats the bar
  before; each typed line is a system, wrapped at four bars; `N.C.` is a rest.
- A symbol that cannot be read stays in its slot, marked, and is named with
  its bar number under the field (`#progMsg`). It is escaped before it
  reaches the page. Voice leading skips it.
- A short format example sits under the field (`#progHelp`).
- Diagram clicks audited for the "no click changes a selector" rule (see
  triad-voicings/CLAUDE.md): Build and quiz diagrams strum; a chord in Through
  changes strums and opens its own editor. None touches a sidebar control.

### Deferred
- Porting the reader to Inversion Drill, Voice Leading and Box Buddy, which
  still drop unread symbols silently.
- A plain triad (`C`, `C/E`) is still read as a 6 chord by the shared parser,
  and the slash-chord bass is ignored.
- The Structure list is one state shared by Build and Through changes.
- Proposal only, not built: merging with Triad Voicings. See
  triad-voicings/CLAUDE.md.
