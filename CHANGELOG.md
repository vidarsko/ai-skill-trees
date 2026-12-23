# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The website pins a tag rather than tracking `main`, so a release here is what makes a change
visible at aiskilltrees.com.

## [0.52.0] - 2026-12-23

### Added

- **The test generator, too, tips students in an old thread that a fresh chat for each session
  works best** (`oldThread`), also for the tests in learning mode. `test-generator.json` 2.3.0 →
  2.4.0.

### Changed

- **The tip is warmer:** it now opens with a hello. The wording is the same in both instructions, so
  it moved to `shared.json` (1.4.3 → 1.5.0). `practice-tutor.json` 2.4.0 → 2.4.1.

## [0.51.0] - 2026-12-23

### Added

- **The practice tutor tells students who carry on in an old thread that it pays to start a new
  chat for each session** (`oldThread`). Many students paste every new instruction into the same
  thread. It says so in one sentence, in its first message.
  `practice-tutor.json` 2.3.0 → 2.4.0.

## [0.50.3] - 2026-12-23

### Changed

- **The goal card in learning mode says what to do with a concept or a fact:** "A2) Explain" or
  "A2) Recall" above the name, so "Can you do this?" makes sense. Skills already have a verb in their
  name and are unchanged. In all 41 languages, translated by AI.

## [0.50.2] - 2026-12-23

### Changed

- **The instruction can be read in learning mode again.** The eye is back under the copy button, on
  goals and tests, so students can see what they paste.
- **"If not:" is a proper heading**, and the last of the three figures looks like the "I know this"
  button instead of an orange box.
- **The button between the map and learning mode stands next to the menu button**, in both views, so
  it no longer floats alone when the zoom buttons are hidden.

### Fixed

- **The progress bar is level with the icons on each side**, in learning mode and in the menu.

## [0.50.1] - 2026-12-23

### Added

- **A small arrow with "Click" points at the copy button in learning mode** until it is pressed. Of
  the three illustrated steps, only the first is a button. In all 41 languages, translated by AI.

### Changed

- **The session is explained with a figure instead of a paragraph:** one line per round, with the
  same dots and squares as the row at the top.

### Fixed

- **The first test in learning mode has the difficulty choice too.** It was left out in 0.50.0.
- **The buttons at the bottom no longer cover the text in learning mode** on phones and narrow
  windows. The text now scrolls above them.

## [0.50.0] - 2026-12-23

### Changed

- **Learning mode explains itself, one screen at a time.** The five-step guide is gone. Each screen
  shows only what the student needs right then: a welcome with the first three goals, then one goal
  with "Can you do this?" (opens the description), three illustrated steps for practising with an
  AI, and "I can do this!".
- **Progress appears when it first means something.** Ticking off the first goal brings the biggest
  celebration, where the bar for the whole course and the row for the session fill and move to the
  top. Later goals get a small burst, and the next screen comes at once.
- **A session is still nine goals, but the student sees three at first.** The full session appears,
  with an explanation, once the first test is done. Each new session opens with its nine goals.
- The first test has no difficulty choice; it is medium. The choice appears from the second test.
- Learning mode no longer has a button for reading the instruction. It can still be read in the
  map. The zoom buttons are hidden there.
- Students already under way keep their place. New interface strings in all 41 languages,
  translated by AI and not read by native speakers.

## [0.49.2] - 2026-12-22

### Changed

- **All tests in learning mode start at medium difficulty.** The short test after every third goal
  started at easy. A difficulty the student has chosen is still remembered.

### Fixed

- **The sketch shown before skipping a test follows one curve until the first test.** The line "With
  tests" lay above "Without tests" from the start, as if a test helped before it was taken.

## [0.49.1] - 2026-12-22

### Changed

- **The guide in learning mode waits three seconds before it opens**, so the student sees the screen
  before the guide dims it. It stays away if the student has already ticked something off, opened a
  window or left learning mode. "?" still opens it at once.

## [0.49.0] - 2026-12-22

### Added

- **Learning mode: one learning goal at a time.** A button beside "Show the whole tree" replaces
  the map with a single goal, and ticking it off brings the next one. The whole tree at once can be
  too much to take in; this shows only what to do now. No path is stored. The next goal is worked
  out each time: the highest one in the tree that is not ticked off, one level at a time across the
  topics (`comparePathOrder` in `engine.js`). Goals ticked off in the map are therefore accounted
  for. The tree reopens where the student left off, in the same browser.
- **Tests along the way.** After every third goal there is a short test on those three, and after
  every ninth a longer one with five tasks, built from every goal mastered so far. The student
  chooses the difficulty, and the choice is remembered. The instruction carries a four-character
  code that the AI is told to give only once the student has shown they can do it. This is a soft
  lock: the code is readable in the instruction, and the test can be skipped after a short note on
  why recalling helps.
- **A guide and some encouragement.** A five-step guide opens when nothing is ticked off yet, and
  sits behind "?" otherwise. Passing a test brings a short celebration, without movement for those
  who have asked for less of it. A progress bar shows the whole course.
- New sections in the instructions, used only in learning mode: `pathPosition` and `pathCovered` in
  the practice tutor (2.3.0), which say how far the student has come and that a tick is their own
  judgement, and `pathGate` in the test generator (2.3.0), which holds the code. Instructions copied
  from the map do not contain them.
- The interface strings (`path.*`) in all 41 languages. They are translated by AI and not read by
  native speakers.

### Changed

- **"Easy" in Test is now very easy** (`difficultyEasy`): one goal and one step per task, the
  simplest numbers and no traps. This applies to the ordinary test window too.

## [0.48.1] - 2026-12-21

### Fixed

- **A word wider than the card no longer pushes the tick out of it.** A long word such as
  "Gjennomsnittsakselerasjon" had nowhere to break, so it ran past the text column. The step that
  narrows a card to its text then measured the overflow and locked the text to that width, and the
  tick was pushed past the card's edge (512 cards across the catalogue). Such a word is now split
  with a hyphen: by the browser's own hyphenation for the page language, or, where the browser has
  no dictionary for it, at syllable breaks the engine inserts as soft hyphens. Only cards that need
  it are affected, and narrowing a card can no longer make its text wider than the room it has.
- **The PDF shows the hyphen where a word is split, on the right line.** Chrome counts the drawn
  hyphen as part of the letter after the break, which put that letter on the line above.

## [0.48.0] - 2026-12-21

### Changed

- **Controls are symbols everywhere, not only in the detail panel.** Every window now closes with
  the ring and cross the detail panel has, instead of "✕ Close". Wherever an instruction is copied
  (the detail panel, the four cards under "Make a resource", Test and Motivation), the same two
  icon buttons stand: two sheets to copy (filled) and an eye to show it. Show opens the instruction
  in a field under the card, and the field follows the choices. "Copy all" in the list of learning
  goals is the copy icon, and it no longer appears in the lesson planner, where it made no sense; and "Download PDF" is an arrow into a tray (a clock while the PDF is made,
  a warning triangle if it fails). The text is the tooltip and accessible name.
- **Less text on the cards.** Difficulty in Test and the screen type for a simulation are symbols
  only. The line explaining the chosen difficulty, task form or lesson type is gone; the
  explanation is each button's tooltip, and a «?» beside "Lesson type", "Difficulty",
  "Task form", "Use" and "Way of working" explains every option. The explanations for "Use" and
  "Way of working" are new strings in all 41 languages: `make.diagnostic.purposeHints`,
  `make.diagnostic.workflowHints` and `make.simulation.workflowHints`. A card's description sits behind a «?» beside its title,
  and on Test and Motivation in the window's «?». "For:", "The test covers:" and the paper and
  orientation under the print preview are gone. Back in "Make a resource" is the round arrow from
  the top of the page.
- **Status is the same ring everywhere.** Search shows the ring with a tick or padlock instead of
  "✓ Mastered", "◇ Ready to learn" or "⊘ Needs first: A1"; that sentence is the tooltip. The list of
  learning goals shows the padlock too.
- **Help texts show the copy icon** where they used to name the button ("press «Copy the
  instruction»"), in all 41 languages, through the placeholder `{copyIcon}` in `exam.help`,
  `motivation.help` and `make.help`.

### Fixed

- **A «?» bubble stays inside its window** also when the «?» is far to the left.

### Removed

- 26 strings no longer used, from all 41 language files: `close`, `badges`, `aids.multipleNote`,
  `detail.mastered`, `detail.available`, `lesson.button`, `lesson.title`, `lesson.minutesAria`,
  `lesson.selectedOne`, `lesson.selectedMany`, `make.copy`, `make.forOne`, `make.forMany`,
  `make.forLabel`, `make.htmlAfter`, `make.lesson.after`, `make.lesson.shorter`,
  `make.lesson.longer`, `exam.desc`, `exam.none`, `exam.noneHint`, `exam.covers`,
  `exam.coversOne`, `exam.coversLabel`, `exam.countAria` and `print.caption`.

## [0.47.1] - 2026-12-20

### Fixed

- **The top of the menu no longer disappears above the screen on iPhone.** The menu's height
  limit used `100vh`, which in Safari on iPhone is taller than the visible screen, and it
  subtracted too little for the menu button below it. The menu grew past the top edge, hiding
  the progress row ("3/44" and the bar). The limit now uses `100dvh` and leaves room for the
  button, so a long menu scrolls inside itself instead.

## [0.47.0] - 2026-12-20

### Changed

- **The tick has three states.** A goal whose prerequisites are not yet mastered shows a grey
  padlock in the ring; one that is ready to learn shows the grey tick; a mastered goal shows the
  green tick. The same icon is on the card and in the detail panel. A locked goal can still be
  marked as mastered by pressing the padlock.
- **The detail panel has less text.** The status line ("Available — prerequisites are met") and
  "Mark as mastered" are gone: the icon says the same. The tick stands first on the line under the
  title, followed by the type label, both larger and the same height. The title is larger, and
  "✕ Close" is a ring with a cross beside it.
- **Copying and showing the instruction are icon buttons.** A filled button with two sheets copies
  the instruction (a tick when copied), and an eye in a ring shows it (struck through while shown).
  The text is the tooltip and accessible name.
- **Safety is built like Help.** Each point has a small drawing beside it, and every text is
  shorter, in all 41 languages.

## [0.46.0] - 2026-12-18

### Changed

- **The top line of a tree is three buttons instead of a sentence.** A round arrow back to the
  tree catalogue, the subject name in a pill that opens "About the course", and a round warning
  triangle that opens "Safety". The arrow and triangle are the menu's low-poly icons in a ring of
  their colour. The three always take the same width, set by a typical phone, so the line looks
  the same on a phone and a large screen. The subject name is centred and gets the largest text
  that fits, on one line or on two when that allows larger text. A dark line separates the row
  from the tree.
- **"Make your own tree: aiskilltrees.com" only appears in a downloaded tree**, where it is the
  only way back to the method. There the arrow goes to `https://aiskilltrees.com/trees/`.
- **"About the course" has the subject name as its title**, above the facts.
- **The menu no longer has "← All trees" or a close cross.** Back is the arrow at the top of the
  page, and the menu closes on a click outside it, on Esc or on the menu button.
- **Progress in the menu reads "3/44"** above the bar, with the list of empty rings to the left
  and the list of green ticks to the right (the "clear all" and "mark all" icons). The full
  sentence is the row's tooltip and accessible name.

## [0.45.2] - 2026-12-10

### Changed

- **Multiple-choice tests no longer put the right answer in the same place every time.** With
  closed or mixed tasks, the test generator now tells the AI to spread the correct answers across
  the option positions, so no letter is right more often than the others and the student cannot
  guess from a pattern. `test-generator.json` 2.2.0 → 2.2.1 (`formatClosed`, `formatMixed`).

## [0.45.1] - 2026-12-10

### Changed

- **Prerequisites are listed below "Show the instruction" and "Copy the instruction"** in a
  node's panel, not above them. In trees where a goal has many prerequisites, the buttons were
  far down and you had to scroll to reach them.

## [0.45.0] - 2026-12-08

### Changed

- **Diagnostic questions: the teacher chooses how many.** A new choice on the card, "Number of
  questions", with 1, 3, 5 and 10 as buttons and a stepper for anything from 1 to 20; three by
  default. The purposes no longer fix the number themselves. With several questions, a goal gets
  a second question only when it tests a different misconception.
- **The follow-up for each wrong answer is always included**, and its switch is gone from the
  card. Module `diagnostic-questions.json` 0.2.0: conditions `diagCountOne` and `diagCountMany`
  replace `diagFollowUp`. In the language files, `make.diagnostic.countLabel` is new and
  `extrasLabel` and `followUp` are removed.

## [0.44.0] - 2026-12-08

### Added

- **Diagnostic questions**, a fourth card under "Make a resource", next to the lesson plan, the
  mini tree and the simulation. The teacher copies an instruction that makes an AI chat write
  multiple-choice questions for the selected goals after Craig Barton's method (*How I Wish I'd
  Taught Maths*, 2018): every wrong option stands for exactly one misconception, so the whole
  class can answer at once and the teacher sees what they think. Barton's five rules are fixed
  in the instruction, with rule 1 spelt out as both clear (the question cannot be misread) and
  unambiguous (exactly one option is correct). The teacher chooses the use (prerequisites before
  the lesson, a hinge question during it, or an exit ticket), the form (text or an HTML file for
  the projector), whether the AI asks about the class first, and whether each wrong answer comes
  with a follow-up. The defaults are during the lesson, text, straight away and follow-up on.
  New module `prompts/diagnostic-questions.json` (0.1.0), manifest 3.2.0, twelve new conditions
  (`diagHinge` … `diagFollowUp`), and the card's strings in all 41 language files.

## [0.43.0] - 2026-11-20

### Added

- **38 new language files**, so a tree written in any of these languages shows its buttons,
  panels and the AI instruction's language layer in that language instead of English:
  Albanian (`sq`), Armenian (`hy`), Azerbaijani (`az`), Belarusian (`be`), Bosnian (`bs`),
  Bulgarian (`bg`), Croatian (`hr`), Czech (`cs`), Danish (`da`), Dutch (`nl`), Estonian (`et`),
  Finnish (`fi`), French (`fr`), Georgian (`ka`), German (`de`), Greek (`el`), Hungarian (`hu`),
  Icelandic (`is`), Italian (`it`), Kazakh (`kk`), Kyrgyz (`ky`), Latvian (`lv`), Lithuanian
  (`lt`), Macedonian (`mk`), Maltese (`mt`), Montenegrin (`cnr`), Polish (`pl`), Portuguese
  (`pt`, European), Romanian (`ro`), Russian (`ru`), Serbian (`sr`, Cyrillic), Slovak (`sk`),
  Slovenian (`sl`), Spanish (`es`), Tajik (`tg`), Turkish (`tr`), Ukrainian (`uk`) and Uzbek
  (`uz`). Each file's lead-ins ("The pupil can:") are worded so the skill descriptions written in
  that language read grammatically after them. All address the learner informally. They were
  written with AI for the maths trees of the ETUCE member countries and have not yet been read
  by native speakers.

### Fixed

- **The learner word gets a capital letter by the language's own rules.** Georgian has no
  capital letters, and `toUpperCase()` turned the first letter into Mtavruli; it is now left as
  it is. Turkish and Azerbaijani get İ, not I, for a word beginning with i.

## [0.42.1] - 2026-11-14

### Fixed

- **The «?» explanation stays on screen on a phone.** The bubble was placed with its right edge
  under the button and was wider than the space to the left of it, so on a narrow screen the
  start of every line was cut off, in every window with a «?». It is now moved in so it stays
  inside the screen, and the arrow still points at the button.
- **A window's heading and buttons no longer push the window past the edge on a phone.** In
  “Lesson plans” the heading, «?», “Copy all” and “Close” did not fit on one line, and the
  window grew wider than the screen. On narrow screens the buttons now go on a line of their own.

## [0.42.0] - 2026-11-13

### Changed

- **The Test window shows only the learning goals that are selected.** Until now it showed every
  goal in the tree as a small tag, with the mastered ones highlighted, which was a lot to take in
  before choosing anything. Now it shows only the selected ones, which at the start are the ones
  marked as mastered. A new icon in front of them (tags in three rows) shows all the goals, with
  the select-all buttons, so more can be added; pressing it again goes back. A goal deselected in
  the short list stays as a faint tag rather than vanishing, so nothing moves under the pointer.
  With nothing selected, the window says “No learning goals selected” in red.
  New strings `exam.showAll` and `exam.showSelected` in all three language files.

## [0.41.2] - 2026-11-11

### Fixed

- **A learning goal gets the same code (A1, B3 …) in every browser.** The codes follow the map,
  row by row and left to right, and the map came from the measured size of the cards. That size
  depends on the font, the browser and the zoom, so the same tree could number its goals
  differently on an iPad than on a PC: in Mathematics 2P, WebKit at 2× gave 11 of 104 goals a
  different code than Chrome. The codes could also change once while a page loaded, when the font
  arrived and the tree was drawn again. Now the search for a tidier layout works with the standard
  card size, and the codes are sorted by level, grid row and position, not by the compacted
  height. The drawing still uses the measured sizes. Tested in Chromium, Firefox and WebKit at
  1×, 1.25× and 2× and in a narrow window: the codes are identical in all of them, and they no
  longer change when the font arrives. **Codes change once in most trees** (19 of 66 in
  Profag:KI-matematikk, 52 of 104 in Mathematics 2P), and then stay put.

## [0.41.1] - 2026-11-11

### Changed

- **"Show the whole tree" takes you back again.** The first press remembers the zoom and position
  and shows the whole tree; the next press returns to where you were. The arrows point outwards
  or inwards to say which, and the label changes too (new string `restoreView`). Zooming in the
  meantime forgets the old view, since you have chosen a new one; dragging the map does not. The
  0 key does the same as the button. Asked for by Olav Elnan, who found it hard to get back.

## [0.41.0] - 2026-11-11

### Changed

- **The mini tree is laid out like Nina Haugerud's "ready for the test" files** (`mini-tree.json`
  0.2.0). The model now groups the selected goals into a few themes it names itself, each a row of
  three level cards, with the tree in a left panel and the workspace on the right. Each round of
  three problems is checked together, shows the answer and an explanation, and then locks, and the
  mixed practice test is open from the start. 0.1.0 drew one card per goal with the tree's arrows,
  which reproduced the goals' wording instead of making something to practise in. The tree still
  sets the order: goals that build on each other share a theme, earlier goals sit at the lower
  levels, and the themes others build on come first. Section ids and conditions are unchanged. The
  picker's "Levels per learning goal" is now "Levels per theme".

## [0.40.3] - 2026-11-11

### Fixed

- **"Edit the tree" in the menu sits on one line with its icon**, like the other items. An older
  rule gave the link `display: block`, which overrode the new row layout and put the text under
  the icon. Only on sites that name an editor (`aist-editor`), so it was not seen locally.

## [0.40.2] - 2026-11-11

### Fixed

- **"Old downloaded trees still import" installs the browser without the system packages when
  they cannot be fetched.** On 0.40.0 and 0.40.1 the check never reached the engine: the runner
  could not resolve Ubuntu's package mirror (`Temporary failure resolving
  'azure.archive.ubuntu.com'`), so `playwright install --with-deps` failed, and a re-run failed
  the same way. The runner images already carry what Chromium needs. Nothing else changed; the
  engine is the same as in 0.40.0.

## [0.40.1] - 2026-11-11

### Fixed

- **The workflow "Old downloaded trees still import" runs on `ubuntu-24.04`**, the image it was
  written against. (The entry first gave the move of `ubuntu-latest` to Ubuntu 26 as the reason
  the check failed on 0.40.0. The log showed otherwise; see 0.40.2.) The engine is the same as in
  0.40.0.

## [0.40.0] - 2026-11-11

A redesign of the tree page around a written set of design principles (few words, explanations
behind "?", a learning goal always looks the same, nothing moves when something is pressed), and
new resources for teachers.

### Added

- **"Make a resource" in the lesson plans window.** A teacher picks learning goals and chooses
  between three cards: a lesson plan (lesson type and length as buttons rather than drop-downs), a
  **mini tree** and a **simulation**. Both of the new ones are instructions for a chat model that
  returns one self-contained HTML file for students. New instruction modules `miniTree`
  (`mini-tree.json` 0.1.0), built on the principles of special-education teacher Nina Haugerud,
  and `simulation` (`simulation.json` 0.1.0), after the prompt by Henning Vinjusveen Myhrehagen on
  skolesim.no. Both are credited on their cards. Manifest 3.1.0.
- **The test opens a window with options**: difficulty (easy, medium, hard), number of tasks, and
  closed, open or mixed tasks, plus "The test covers:" with every goal as a small tag that can be
  chosen or left out. The mastered goals are chosen from the start. `test-generator.json` 2.2.0
  gains the sections `difficultyEasy`, `difficultyMedium`, `difficultyHard`, `formatClosed`,
  `formatOpen` and `formatMixed`, and speaks of the chosen goals rather than the mastered ones.
- **Motivation opens a window too**: where the student starts ("Don't know", "It's hard", "It's
  boring", "What will I need it for?") and the length. `motivation.json` 2.2.0 gains `startHard`,
  `startBored`, `startUse`, `lengthShort` and `lengthLong`.
- **Print**: the whole tree as one PDF page in A4, A3 or A2, with a live preview. Orientation
  automatic, landscape or portrait; colour or black and white; rings to tick with a pen; a legend
  of the three shapes. The title and aiskilltrees.com are always on the sheet. A wide tree is laid
  out in several rows of topics when that gives larger text. The PDF is made in the browser with
  no library, so it works in the downloaded single file too.
- **Keyboard shortcuts**: Ctrl+K (⌘K) opens search, Esc closes what is on top (the detail panel
  too), + and − zoom, 0 shows the whole tree. Listed under "Keyboard shortcuts" in Help.
- **A tidier layout.** Cards move up as far as their prerequisites allow instead of standing in
  fixed rows (`layout.compact`, `layout.compactGap`), and a small deterministic search then moves
  cards half a place sideways or swaps neighbours where that gives fewer crossing edges, fewer
  edges under cards and shorter edges (`layout.optimize`). Goal codes follow the new places, so a
  code can differ from the previous version. All three can be switched off in `tree.csv`.
- **A test that old downloaded trees still import**: `tools/check-import.py`, four real downloads
  in `tests/import/`, and the workflow "Old downloaded trees still import".

### Changed

- **Cards**: as large as their text, with the code at the top left and a tick on the right that is
  grey until pressed and green when mastered. The corners say the type: facts sharp, concepts
  slightly rounded, skills round. "Part 1" and the type are no longer on the card; the detail
  panel shows the type in a tag of the type's own colour and shape. Pressing a selected card
  deselects it.
- **Lists**: every learning goal in Learning goals and Lesson plans is a small version of its card,
  faded until chosen or mastered. The "Ready to learn" and "Missing first" status lines are gone.
  A chosen set is shown as small tags with the code only.
- **"Mark many"** buttons are list icons rather than ✓ and ✕: every row ticked, or every row
  empty, and two lists marked A and B when the button applies to the whole tree. Their text is in
  the title and label.
- **Menu**: grouped by who it is for (Practise, Plan, About), each item with a small low-poly icon
  and a noun for a name, a close button in the corner, and no title or tagline.
- **"?" instead of introductions**: every window explains itself in a bubble behind "?" that lies
  over the content. Help is rewritten short, with a small drawing beside each section.
- **Nothing jumps**: buttons that change text keep the width of the longest text, hints under a
  choice keep the height of the longest, and windows are anchored at the top.
- **Back and close** are plain text with an underline on hover; pills are for actions.
- Zoom buttons in the order −, +, whole tree. Topic names above the columns are larger.
- The subject families no longer tell the test generator to "vary the difficulty"; the window
  sets it (every family's minor version bumped).

### Fixed

- A tree with `features.exams,false`, written by the builder before 0.22.0, loads without an
  error again. Only `true` is reported, since then there are exam tasks to move.

## [0.39.0] - 2026-11-04

### Added

- **"Lesson type" in the lesson planner**, a drop-down next to the length: Introduction (the
  default, the lesson as before), Practice, Review and Other. Only the chosen type's plan is in
  the instruction. Practice gives one problem set per goal: the hard parts on their own, small
  variations, less and less support, and a problem with a purpose. Review is retrieval without
  notes, mixed across the goals, checking, teaching again where needed and mixed practice. Other
  plans what the teacher writes under `extra`, and asks the teacher first if nothing is there.
  New conditions `lessonIntro`, `lessonPractice`, `lessonReview` and `lessonOther`; new strings
  `lesson.typeLabel`, `lesson.typeAria` and `lesson.types`.
- **`skillAdaptation`** in the lesson plan, beside `conceptAdaptation` and `factAdaptation`: a
  short paragraph on how goals marked [skill] are worked on, shown when the lesson has one (new
  condition `hasSkills`). Every family carries `skillAdaptation` and `factAdaptation` as well,
  verbatim copies for now, so the three read alike in the builder.

### Changed

- **`lessonPlan` 5.0.0: `plan` is now `planIntro`**, beside the new `planPractice`,
  `planReview` and `planOther`. The families' own `plan` became `planIntro` (family versions
  bumped); the three new sections are general in every family for now. A tree with a prompt row
  for `lessonPlan.plan` must rename it. "Reply straight away, no clarifying questions" moved from
  `role` into each plan section, since `planOther` is the one that may ask. Every plan section
  opens with "This prompt is used for a … lesson", so a teacher reading one sees that there are
  others, and then the reply-straight-away line. `goals` no longer
  says "in this order", which did not hold for a review lesson.

## [0.38.0] - 2026-10-29

### Added

- **"⚠ Safety" at the end of the top line**, in red after "Make your own tree: aiskilltrees.com".
  It opens a window that says what a genuine tree never does and what to look out for: a tree
  never asks for personal details, who sent you the tree matters most, an .html file is a web
  page that can show anything (a fake login page included), check links before clicking, instructions
  can be tampered with (prompt injection), you decide what you tell the chat (and the school
  often has an AI service where privacy is protected), and for teachers, that a tree from a
  colleague can be opened in the builder to be sure. New strings `safety.label`,
  `safety.heading`, `safety.lead` and `safety.sections`.

### Security

- **Links from the spreadsheet must start with `http://`, `https://` or `mailto:`.** Resource
  links and `authorUrl` were made clickable whatever they held, `javascript:` included, so a
  tree could run its own code when a link was clicked, also in the builder's preview on
  aiskilltrees.com. Now a link that does not pass is shown as plain text and reported as an
  error: new strings `errorResourceUrl` and `errorLinkUrl`. `basedOn.<n>.url` already had the
  check and now shares it. No published tree is affected.

### Changed

- The help window and the safety window are built by one function, `ensureTextModal()`, and
  styled by shared classes (`.text-overlay`, `.text-modal` …) instead of `#help-*` ids.

## [0.37.0] - 2026-10-23

### Added

- **✓ and ✕ for each topic and for the whole list** in "Show all learning goals" and the
  lesson planner. Each topic heading has the same two buttons as the columns in the map, and
  under the introduction are two for every goal at once. In "Show all learning goals" they mark
  or unmark mastery ("Mark all as mastered", "Remove all mastered marks"); removing every mark
  asks first, since it clears the student's progress. In the lesson planner they check or
  uncheck the goals for the lesson ("Check all", "Uncheck all") and leave mastery alone. New
  strings `goalIndex.markAllButton`, `goalIndex.clearAllButton`, `goalIndex.clearAllConfirm`
  and `lessonPlanner.selectAll`, `deselectAll`, `selectTopic`, `deselectTopic`.

## [0.36.0] - 2026-10-23

### Changed

- **"Show all learning goals" ticks goals as mastered.** The boxes on the left of the list are
  now the same tick as the box on the node in the map, so a teacher can go down the list in
  order and mark what the class has been through. The statuses (✓, ◇, ⊘) update at once, and
  the list keeps its place. Until now the boxes there picked goals for a lesson plan, which
  left no way to mark mastery from the list.

### Added

- **"Lesson planner (for teachers)"**, a separate entry in the menu, under "Show all learning
  goals". It opens the same list, where the boxes pick the goals for the next lesson, with the
  length and "Build a lesson plan" at the bottom as before. The picks are still only for that
  lesson: they mark nothing as mastered and are gone on reload. New strings `lessonPlanner.*`
  and `goalIndex.markAria` in every language; the help texts say where each one is.

## [0.35.2] - 2026-10-22

### Fixed

- **A tree without a subject family gets the default `plan` again**, like every other section
  a family replaces. 0.35.0 made `plan` family-only, which broke that convention: a tree with no
  `subjectFamily` got an error (0.35.0) or could not make a lesson plan at all (0.35.1). The
  general text in `lesson-plan.json` is the one from 0.35.0's first draft, the same parts as the
  families' without their subject-specific additions. `familyOnly`, the reminder in
  `AIST_EFFECTIVE_CONFIG` and the disabled button are gone. Decomposition model 2.15.2 no
  longer says a tree without a family cannot make lesson plans.

## [0.35.1] - 2026-10-22

### Fixed

- **A new tree without a subject family no longer shows an error.** In 0.35.0 a tree with no
  `subjectFamily` (and no `lessonPlan.plan` prompt row) got a red validation error, so a tree
  started from scratch showed one before the teacher had done anything. It is no longer an
  error in the file: "Build a lesson plan" is unavailable in such a tree and says that a
  subject family is needed, because the plan for the lesson comes from it.
  `AIST_EFFECTIVE_CONFIG.missingFamilySections` lists what is missing, so the editor can remind
  the teacher. Decomposition model 2.15.1 says the same. No tree in the catalogue was affected.

## [0.35.0] - 2026-10-22

### Changed

- **Lesson plan 4.0.0: the whole lesson is one section, `plan`.** The starter, the worked
  rounds, the independent practice, the diagnostic question and the retrieval were five
  sections (`structure`, `starter`, `examplePair`, `diagnostic`, `recall`) that referred to each
  other, so a teacher who wanted a different lesson had to rewrite all of them and keep them
  consistent. They are now numbered parts of one text, and no other section names a part of
  the lesson: `format` no longer lists what goes on the board, and `conceptAdaptation`,
  `factAdaptation` and `prerequisites` say how to teach without pointing at a particular part.
  Rewriting `plan` alone is enough to change the lesson. The wording of each part is
  otherwise unchanged. A `prompt` row that named one of the five old sections is now reported
  as an unknown section.
- **`plan` comes only from the subject family.** It is `null` in `lesson-plan.json` and listed
  in its new `familyOnly`: how a lesson is built is the subject's own didactics, so there is no
  general default. Every family writes its own (mathematics 2.6.0, the others 2.5.0), with what
  it had in the old sections in the same place: mathematics' fixed minutes and example starter,
  the natural sciences' example starter and observation-first rounds, and so on. A tree with no
  `subjectFamily` and no `lessonPlan.plan` prompt row gets an error saying so, instead of a
  lesson plan with no plan in it. Every tree in the catalogue has a family.
- **Decomposition model 2.15.0:** `subjectFamily` is to be set on every tree, with the reason.
- **`movedTo` in `lesson-plan.json`** names the section each of the five old sections went
  into, so /prompts/ can show a comparison with 0.34.2 as a move rather than a deletion.

### Added

- **`extra` at the end of every student-facing instruction** (practice tutor 2.2.0, test
  generator 2.1.0, motivation 2.1.0, lesson plan 4.0.0), under the heading "Extra". It is empty
  and leaves no trace in the instruction until a tree fills it with a `prompt` row, so a
  teacher has one obvious place for anything they want to add without rewriting a section.
  A row with an empty `topic` puts the same text in all four.
- **Each group in an instruction module has a `description`**, and `AIST_EFFECTIVE_CONFIG`
  passes the groups on (`instructions[].groups`), so the editor can show what each part holds.

## [0.34.2] - 2026-10-18

### Fixed

- **The label beside the minutes field in "Build a lesson plan" follows the tree's language.**
  It was hard-coded as the Norwegian "Lengde" in every tree; it now reads "Length", "Lengde" or
  "Längd" from `lesson.minutesLabel` in the language file.

## [0.34.1] - 2026-10-16

### Changed

- **Resources are sorted alphabetically within each group**, with numbers read as numbers, in
  the node's panel and in "Resources": "task 2b" comes before "task 10", and a resource added
  later lands where it belongs instead of last. The groups keep the order they first appear in
  the file. Exam titles written year first ("2026 Spring, Part 1, task 3") then sort by year.

## [0.34.0] - 2026-10-16

### Changed

- **Resources are rows in `tree.csv`, and `resources.csv` is gone.** A tree is now one file
  in full. A resource is a row of type `resource`: `topic` is the group, `name` the title,
  `description` the link, which is optional, and `depends_on` the nodes it belongs to. It has no
  `id`, because nothing points to it. One row can belong to several nodes, so a link used under
  three nodes is written once: the 7,621 rows in the catalogue's `resources.csv` files became
  6,900 resource rows. `features.resources` is no longer needed.
- **Decomposition model 2.14.0:** the table of row types names `resource`, and the settings
  table no longer lists `features.resources`. A model writes resource rows only when the teacher
  asks for them or gives it resources, and does not offer them; then it writes one row per
  resource, with all its nodes, and never invents a link.
- **The starter tree has two resources**, one with a link and one without, so it shows the whole
  format again.

### Added

- **"Resources" in the tree's menu** lists every resource in the tree under its group, with the
  learning goals it belongs to under it. A click on a goal goes to it in the map. A filter
  searches the titles, groups, links and the names of the goals. The button is there only when
  the tree has resources.
- **Errors for resource rows that do nothing or say the same thing twice:** a resource with no
  node in `depends_on`, a node id there that does not exist (with a guess at what was meant), a
  row with neither title nor link, and the same title and link on two rows. The same link with
  different titles is allowed: an exam is one PDF with many questions.
- **`tools/migrate-resources-to-rows.py`** moves a tree's `resources.csv` into its `tree.csv`,
  merges duplicates into one row with all their nodes, removes `features.resources`, and leaves
  every other line of the file as it was.

### Fixed

- **The "Search" button in the menu has the same style as the buttons around it.** It had no
  style of its own since it was added.

### Upgrading

- `resources.csv` is no longer read. Open the tree in the builder with `resources.csv` alongside,
  which converts it, or run `tools/migrate-resources-to-rows.py` on the folder.
  `features.resources` does nothing and is accepted without an error.

## [0.33.0] - 2026-10-09

### Changed

- **A tree without fact nodes is pointed out to the teacher.** The decomposition model's
  checklist (2.13.0) says to tell the teacher and name the closest candidate, rather than
  requiring one. The mathematics block (2.5.0) says where facts earn a node in mathematics:
  common fractions as decimals and percentages, unit prefixes, the squares up to 15.

## [0.32.0] - 2026-10-08

### Added

- **An error for a `tree.csv` without its first row.** If the first row does not name the
  columns `type`, `name` and `description` (or `node_id` in `resources.csv`), the engine says so,
  names the missing columns and shows what the first row says. Before, such a file was read
  without an error and gave an empty tree. The authoring prompt (1.6.2) quotes the message as it
  now reads. A file saved with semicolons needs no message: the CSV parser detects the separator.

### Changed

- **The interface says "learning goals", not "skills",** where any node is meant: the tagline,
  the progress count, the help texts, the test button ("Make a test from mastered learning
  goals", "Lag prøve av mestrede læringsmål", "Skapa prov av avklarade lärandemål"), the
  mark-all buttons and the notes on aid levels, in `en`, `nb` and `sv`. The node-type labels
  ("skill", "ferdighet") and the counts per type are unchanged. The tutor and the motivation
  dialogue quote the button label, so they follow.
- **Whoever is in the chat is "the user"** where the text reaches instructions for both a student
  and a teacher. `outputLanguage` in the three language files addresses "the user" ("brukeren",
  "användaren") and uses the learner's name only where the learner is named; `writingStyleGeneral`
  (`shared.json` 1.4.3) says "How to write for the user". The rule is written into the comment in
  `manifest.json`.
- **"Learning goal" wherever several nodes are meant.** The test generator (2.0.3) speaks of
  learning goals and [skill], [concept] and [fact] goals, not "points", as the lesson planner
  does; `aidsMultiple` reads "Where a learning goal is assessed in several contexts"; the lesson
  planner (3.1.1) says "each learning goal's level".
- **The motivation dialogue (2.0.1) is subject-neutral:** training your focus is "every bit as
  useful as what you learn in the subject itself", not "as being able to do the calculations".
  The families' copies change with the general text (2.4.2).

## [0.31.2] - 2026-10-08

### Fixed

- **Fact nodes are named wherever the node types are listed.** The authoring prompt (1.6.1)
  asks for "a graph of its skills, concepts and facts to know"; the practice tutor (2.1.1)
  names "the skill, concept or fact list" in its opening; the test generator (2.0.2) is based on
  "skills, concepts and fact lists", covers "points (skills, concepts and fact lists)", and says
  that each point is marked [skill], [concept] or [fact], as the engine writes them; the shared
  `languageSwitch` (1.4.2) keeps "the names of nodes, terms and the items of fact lists"
  untranslated. The families' copies of `conceptMix` and `factGuidance` change with the general
  text, so every family gets a patch bump (2.4.1).
- **The test generator asks for an aid level only on points that have one.** It asked for one
  on every task, also when a fact node or another node had none.
- **The tutor says where the test button is:** in the menu at the bottom left of the page, not
  "at the bottom of the page".
- **`factGuidance` and `noMemory` say the same thing about memory.** "You remember nothing
  between conversations" became "This conversation will not be remembered".
- **Decomposition model 2.12.2:** `aidsField` says the level belongs to the context, "not the
  node"; the settings table calls the motivation conversation the motivation dialogue, as the
  manifest does, writes "lesson plan generator", and lists the catalogue settings added in 0.31.0
  (`courseCode`, `country`, `institution`, `division`, `subjectArea`, `keywords`), which a model
  could not otherwise know exist. The authoring prompt says the section keywords are printed in
  "the composed instruction", since the lesson plan goes to a teacher.

## [0.31.1] - 2026-10-08

### Fixed

- **The example rows in the decomposition model are correct** (decomposition 2.12.1). The
  concept `fraction-decimal` said that every decimal is a fraction, which π is not, and defined a
  fraction as one whole divided into equal parts, which does not cover 3/4 or 7/3. It now reads
  "a number a/b, which means a parts when one whole is divided into b equal parts", and the
  decimal form of a fraction "either ends or repeats". Aid level 2 no longer allows a spreadsheet:
  from spring 2027 the Norwegian Part 2 is answered by hand, with a simple scientific calculator,
  notes on paper and printed aids. A model copies the example, so both errors reached new trees.
- **The shared sections say "the user", not "the reader"** (`shared.json` 1.4.1), in
  `languageSwitch` and `courseSpecifics`. The same text goes into the lesson planner, where the
  person in the chat is the teacher, so "the student" would not fit either.

## [0.31.0] - 2026-10-05

### Changed

- **`tree.csv` is the whole tree; the engine no longer reads a `meta.json`.** "About the
  course" is built from the config rows alone, so a tree looks the same on a website as the
  same file downloaded. New optional config keys for it and for a catalogue: `subtitle`,
  `courseCode`, `country`, `institution`, `division`, `subjectArea`, `keywords`
  (semicolon-separated) and `updated`; `curriculum`, `author`, `authorUrl` and `license` as
  before. The counts under "Size" are worked out from the nodes.
- **`learner` is free text: the definite form the instructions and the panel use** ("the
  student", "eleven", "kursdeltakeren"). It was a key (`pupil`, `student`, `participant`) into
  four inflected forms in the language file, of which only the definite one was ever used.
  The old keys still work through `learner.legacy` in each language file. The lead-ins are
  templates (`{LearnerDefinite} can:`), and `{learner}`, `{learners}` and `{learnersDefinite}`
  are gone. Decomposition model 2.12.0 documents the new form; the starter tree uses it.

### Removed

- **`course`.** It equalled `title` on every published tree. The key is still accepted and
  ignored, so a file made before this release does not get an error.
- `errorUnknownLearner`, since any learner text is valid.

## [0.30.0] - 2026-10-05

### Added

- **A deployment can send readers to its own editor instead of the download button.** With
  `<meta name="aist-editor" content="/path/{slug}/">` in the tree page's `<head>`, the menu shows
  "Edit or download" as a link to that address, with `{slug}` filled in, in place of "Download
  this tree". Without the tag, the button builds the download on the tree page as before. New
  strings `download.edit` and `download.editTitle` in `en`, `nb` and `sv`.

## [0.29.0] - 2026-10-03

### Changed

- **The lesson planner (3.1.0) is written in full sentences, without headings in capitals.**
  "FORMAT OF THE ANSWER", "THE BEGINNING: STARTER", "THE MAIN PART", "ADAPTATION FOR CONCEPTS",
  "DIAGNOSTIC QUESTION", "THE END: RETRIEVAL" and the a)/b)/c) labels inside `examplePair` are
  gone; each section says what it is in its first sentence. The board marker the plan uses is
  "On the board:". The families' copies are rewritten the same way, and their own additions say
  "In this subject" and "Here is an example of the form of a starter". Families get a minor
  version bump.
- **English `writingStyle` is no longer empty.** It gives an English example of the active-voice
  advice, and, since `en.json` is also the fallback for languages without a file of their own,
  says to apply the same idea in another conversation language.

## [0.28.0] - 2026-10-03

### Changed

- **`factGuidance` asks whether the student wants to be tested or to learn** (practice tutor
  2.1.0). Tested: 3–4 items at a time, both ways where that makes sense, bringing back the misses.
  Learn: 3–4 items at a time, each given a one-sentence hook: a prerequisite if one fits, otherwise
  something from the subject the student can be expected to know, otherwise a short mnemonic, and
  then a test of those items before the next. `factGuidance` is now one of the sections every
  subject family carries, for now with the general text in all of them.
- **`noMemory` is shared** (`shared.json` 1.4.0). It was word for word the same in the tutor, the
  test generator and the lesson planner, and now lives once in `shared.json`. The motivation
  dialogue keeps its own, stronger wording. Test generator and lesson planner get a patch bump.

## [0.27.0] - 2026-10-03

### Changed

- **The lesson planner (3.0.0) describes the structure of the lesson instead of receiving a
  timetable.** The engine no longer computes one: `schedule`, `tightWarning` and the variables
  `{schedule}`, `{perGoal}`, `{starterMinutes}`, `{recallMinutes}` and `{goalCount}` are gone. A
  new section, `structure`, says the lesson has a beginning (the starter), a middle (the goals,
  each ending on a diagnostic question) and an end (retrieval), that the model divides the
  `{totalMinutes}` between them, and that it should say so when there is too little time.
  `structure` is one of the sections every subject family carries; the mathematics family keeps
  the old timing in its text (7 minutes for the starter, 5 for retrieval, the last 3 of each goal
  for its diagnostic question, and a warning below about 12 minutes per goal). The other families
  use the general text. `starter` and `recall` are headed "THE BEGINNING" and "THE END".
  Families get a minor version bump. The `tightSchedule` condition is removed.

## [0.26.0] - 2026-10-03

### Changed

- **Every subject family has the same sections.** Each family now carries its own version of
  every section any family replaces: `leadIn`, `vocabulary`, `skillGuidance` and
  `conceptGuidance` in the practice tutor, `task` and `conceptMix` in the test generator,
  `starter`, `examplePair` and `conceptAdaptation` in the lesson planner, and `argumentsPractice`
  and `argumentsLongTerm` in the motivation dialogue. Where a family has nothing of its own, the
  section is a verbatim copy of the general text, so two families can be read side by side and
  the differences between subjects are exactly the sections that differ. The composed
  instructions are unchanged. All six families get a minor version bump.

### Added

- **`tools/check-families.py`** checks that every family has the same sections, and lists which
  families use the general text for each one.

## [0.25.1] - 2026-10-03

### Changed

- **Every language file names the conversation language with `{conversationLanguage}`.** The
  Norwegian and Swedish `outputLanguage` wrote the language's name into the sentence, so a tree's
  `languageName` setting had no effect there; only `en.json` used the variable. A language file
  can now say how its name is written inside a sentence (`prompt.conversationLanguage`:
  "norsk (bokmål)", "svenska"), which is the default when the tree sets no `languageName`.
- **The practice tutor (2.0.1) puts `outputLanguage` and `languageSwitch` after `vocabulary`**,
  still under *Role and style*.

## [0.25.0] - 2026-10-03

### Changed

- **The four student instructions are grouped under headings, in the order a teacher reads
  them** (practice tutor, test generator, motivation dialogue and lesson planner, all 2.0.0). Each
  module has `groups` instead of `order`: *Role and style* first, then what the instruction is
  for (*How to teach* and *The goal* in the tutor, *The test*, *The conversation*, *The lesson*),
  and *Context* last, which holds the prerequisites, the aid levels, the teacher's course text and
  `noMemory`. The headings are also written into the composed instruction (`## Role and style`).
- **Every section names its condition.** A module's `when` map gives each conditional section a
  named condition (`hasPrerequisites`, `conceptNode`, `severalAids` …), so the builder and
  `/prompts/` can say "Concept nodes" instead of "only sometimes". What a name means stays in the
  engine (`CONDITIONS`, which replaces `SECTION_WHEN`).
- **A subject family replaces a section instead of adding one after it** (all six families
  bumped a major version). Each point now has one text: the family's, or the general one for a
  tree without a family, so a teacher edits it in one place. The families' additions are merged
  into full sections: `leadInExample` into `leadIn`, `conceptGuidanceCalculation` into
  `conceptGuidance`, `practicalSkill`, `oralSkill`, `texts` and `ownWriting` into
  `skillGuidance`, `starterExample` into `starter`, the `mainPart…` sections into `examplePair`,
  and so on. Families use `instructions.<instruction>.sections`; `add` remains for a section the
  general instructions do not have, which is now only language acquisition's `practiceLanguage`.
- **The three node types each have one guidance section.** `skillGuidance` is new (skill nodes:
  learn by doing, a hint rather than the full solution), beside `conceptGuidance` and
  `factGuidance`.
- **Sections that only summarised other sections are gone.** The tutor's `principles` is spread
  over `fallibility`, `features`, `difficulty` and `mastery`; the motivation dialogue's
  `argumentTypes` and `rules` over `coreMessage`, `oneAtATime`, `warmth`, `opening` and
  `direction`. `argumentsLongTerm` no longer ends on "listed next" for a tree without a family.
- **The test generator stores nothing in memory** (`noMemory`), like the other three.

A `prompt` row naming a removed or renamed section is now reported as an unknown section, with
a guess. No tree in the catalogue had one.

## [0.24.1] - 2026-10-02

### Changed

- **`soloTaxonomy` is shorter** (decomposition 2.11.1, `social-sciences` 1.4.1). It names SOLO
  and describes the levels in one sentence, with the node types as examples, instead of a table
  of level names and verbs. Skill verbs come from the family's `skillVerbs`.

## [0.24.0] - 2026-10-02

### Changed

- **The SOLO taxonomy applies to every subject** (decomposition 2.11.0, `social-sciences`
  1.4.0). It was a social-sciences rule; it is now a section of the decomposition prompt,
  `soloTaxonomy`, used to judge how nodes build on each other, not to choose what is learned. A
  fact node is recall of separate items, a concept node is understanding one idea, and a skill
  node that connects several nodes sits at the upper levels, below the nodes it connects. Verbs
  stay with each family's `skillVerbs`. The social-sciences block keeps only what is specific to
  it: most of its skill nodes sit at the upper levels. It no longer places concept nodes at the
  lower levels, since a concept node asks the student to explain, which is relational.

## [0.23.1] - 2026-10-02

### Fixed

- **The engine's own files carry the MIT notice.** `engine.js`, `tree.css` and `tokens.css` now
  open with a one-line copyright and licence comment. The single-file edition of a tree embeds
  these files without `LICENSE`, and the MIT licence asks that the notice go with every copy, so
  each downloaded tree now carries it.

## [0.23.0] - 2026-10-02

### Added

- **`basedOn`: the trees a tree was made from, kept in the tree's own file.** The trees and the
  instructions are CC BY 4.0, so whoever adapts a tree has to credit the one it came from. Three
  new settings, numbered like the aid levels, name each earlier tree: `basedOn.<n>.author`,
  `basedOn.<n>.title` and `basedOn.<n>.url`. `1` is the tree this one was made from, `2` the tree
  that one was made from, and so on. "About the course" lists them under "Based on", nearest
  first, with a link where a URL is given. The list is read from `tree.csv` even when the tree has
  a `meta.json`, so it travels with the file when the tree is downloaded, and nothing has to keep
  it anywhere else. A misspelt `basedOn` key is reported like any other unknown setting.

## [0.22.0] - 2026-09-30

### Changed

- **`exams.csv` is now `resources.csv`, and it is no longer about exams only.** The old columns
  (`year`, `season`, `aids`, `number`) fitted the Norwegian two-part exam and nothing else. The new
  file has four columns: `node_id`, `group`, `label` and `url`, and all but `node_id` are free
  text, so an exam question ("Spring 2026, Part 1, task 3"), a textbook section ("Chapter 4.2") and
  a video can sit beside one node in the same file. The panel lists them under one heading per
  `group`, in the order the groups first appear; a row with no group goes under "Resources". A row
  with a URL is a link, and a row with a URL but no label shows the URL. The setting is
  `features.resources`. The downloaded single-file edition carries `resources.csv`, and the
  download button saves it as `<tree>-resources.csv`.
- Decomposition 2.10.1: the settings table names `features.resources` and the columns of
  `resources.csv`.

### Migrating

- A tree that sets `features.exams` gets an error naming the new setting and file, and its old
  `exams.csv` is not read. Rename the setting to `features.resources` and the file to
  `resources.csv`, and turn each old row into `node_id,group,label,url`, for instance
  `percentage,Exam,"Spring 2026, Part 1, task 1",`.

## [0.21.0] - 2026-09-30

### Added

- **Three new subject families.** `practical-aesthetic` (music, arts and crafts, drama, dance,
  physical education): the AI cannot hear or see a performance, so on a practical skill node it
  teaches the theory, suggests exercises and what to listen or look for in a recording, uses the
  description as a self-assessment checklist, and leaves mastery to the student; the test
  generator sets tasks only on theory and notation. `language-and-literature` (the first
  language): the AI writes practice texts itself, asks for the passage when a literary work is
  interpreted, judges an interpretation on how well it is argued, and does not write the student's
  text for them. `language-acquisition` (foreign languages): grammar is skills, vocabulary is fact
  nodes, explanations are in the conversation language and practice in the language being
  learned, and spoken skills are not judged by the AI. All three are version 1.0.0. A tree that
  patched one of these limits in `slots.courseSpecifics` (a choir tree saying the AI cannot hear
  the singers, for instance) can switch family and remove the line.
- **A third node type, `fact`** (practice tutor 1.8.0, test generator 1.4.0, lesson plan 1.5.0,
  decomposition 2.10.0). A fact node is a collection to recall, not to understand: vocabulary,
  the multiplication table, key dates. Its description lists one item per line as `cue: answer`,
  split at the first colon like a concept's `Term: definition`, and a line with no colon is a
  rule the items are made from ("every product a × b where a and b are from 1 to 10"). The panel
  prints "The student can recall:" in front of the list, and the node is drawn blue with a third
  corner shape. The tutor drills against the listed answers, both ways where that makes sense, and
  offers the list for a flashcard app; the test generator makes recall tasks; the lesson plan
  replaces the worked rounds with retrieval practice. The decomposition prompt says when a fact
  node is right (only where knowing the items automatically frees capacity later) and where the
  boundary with a concept lies. New setting `style.factColor`.
- **An unknown node type is reported as an error**, with a guess at what was meant. Until now it
  was drawn as a concept and given the skill sections of the instruction.

### Changed

- `social-sciences` 1.3.0: recalling a list such as the dates of key events is a fact node, and
  the first-language subject and its literature have moved to `language-and-literature`.
- The skill sections of the practice tutor (and every family section anchored after them) no
  longer apply to everything that is not a concept, only to skills.

## [0.20.0] - 2026-09-29

### Changed

- **The practice tutor opens shorter** (practice tutor 1.7.0). The first message names the skill
  or concept in one sentence, gives the reminder that the model can be wrong in one short
  sentence, and asks one question, such as "Want me to explain it?", instead of listing four
  options. The soft limit on the first message goes from about 70 words to about 50.

### Added

- **The tutor mentions features the chat service has.** Once, in the second or third message and
  in one sentence, it tells the student about features it actually has, for example that they can
  send a photo of their handwritten working, or talk by voice.

## [0.19.3] - 2026-09-28

### Changed

- **The motivation button no longer names mathematics.** In Norwegian it reads «Hvorfor skal jeg
  lære dette?» and in Swedish «Varför ska jag lära mig det här?», matching the English «Why should
  I learn this?», so the button fits every subject.

## [0.19.2] - 2026-09-28

### Changed

- **A dependency between two topics is drawn as two short stubs until a node is opened.** At
  rest, each such edge shows only its first and last stretch, cut from the edge's own curve at a
  fixed length, with an arrowhead along the curve pointing where the edge goes. Opening either
  node draws the whole edge, highlighted as before. Dependencies within a topic are drawn in
  full, as before.
- **Resting edges are darker** (25 % ink instead of 15 %), since fewer of them are drawn.

## [0.19.1] - 2026-09-28

### Changed

- **The graph draws only direct dependencies.** An edge that already follows from a longer path is
  left out of the drawing: if C depends on A and B, and B depends on A, only A→B and B→C are
  drawn. `tree.csv` is read as written, and the node panel, the tutor instruction and the
  lesson-plan instruction still list every inherited prerequisite.

## [0.19.0] - 2026-09-28

### Added

- **Three `style.*` settings.** `style.conceptColor` and `style.skillColor` (a hex code) recolour
  the two node types, and `style.font` picks one of five system font stacks: `system`,
  `humanist`, `rounded`, `serif`, `mono`. The stacks are tokens in `engine/tokens.css`
  (`--font-<name>`). A malformed colour or an unknown font is reported with its row, in all three
  languages, and the default is kept. A row giving the default colour draws the same tree as no
  row at all.
- **`AIST_EFFECTIVE_CONFIG` describes the instructions.** For each instruction a student gets,
  the engine now publishes every section in order with the text the tree would get without its
  own `prompt` rows, which layer that text came from, the row that overrides it if any, and
  whether the section is filled from the tree itself or only applies sometimes. The editor at
  aiskilltrees.com/make-your-own/ reads this, so it never keeps its own copy of the lookup order. The
  same object now also lists the font choices, the learner words of the tree's language and the
  subject families.

## [0.18.2] - 2026-09-27

### Fixed

- **Zenodo can read `CITATION.cff` again.** 0.18.1 gave `license` as a list (MIT and
  CC-BY-4.0). That is valid CFF, but Zenodo's GitHub import failed on it with "Citation metadata
  load failed", so 0.18.1 has no Zenodo record. `license` is `MIT` again, and the abstract says
  that the written material is CC BY 4.0, as `LICENSE-CONTENT` does.

No instruction module, language file or engine changes: apart from `CITATION.cff` and this
file, 0.18.2 is identical to 0.18.1.

## [0.18.1] - 2026-09-27

### Fixed

- **`CITATION.cff` names both licences**: MIT for the code and CC BY 4.0 for the written
  material, as `LICENSE` and `LICENSE-CONTENT` already say. It named MIT only, so the Zenodo
  record did too.

No instruction module, language file or engine changes.

## [0.18.0] - 2026-09-27

### Fixed

- **The decomposition prompt no longer contradicts its own threshold rule.** Under
  `whichConcepts`, the "In practice" paragraph told the model to give every term later nodes
  depend on its own concept node "even if most students already know it", straight after the
  rule that whether a term earns a node depends on how safely the cohort already has it. The
  paragraph now applies that threshold to each term, and keeps a lean towards inclusion only
  where the model is unsure. An outside review of the paper pointed this out: the paper
  blames the model for trees with too many trivial concept nodes, and the prompt was asking
  for them.

Module versions: `decomposition.json` 2.8.0 → 2.9.0. Nothing else changes.

## [0.17.1] - 2026-09-27

### Changed

- **The practice tutor's soft message length is about 40 words, and about 70 for the first
  message** (was 50 and 80). At 50 the replies still read as long when Vidar tried the tutor.
  Only the numbers in `messageLength` change.

Module versions: `practice-tutor.json` 1.5.0 → 1.6.0. Nothing else changes.

## [0.17.0] - 2026-09-27

### Changed

- **The practice tutor has a soft message length, in its own section `messageLength`.** About
  50 words per message, about 80 for the first. When an explanation needs more, the tutor splits
  it over several turns and checks that the student is following before it goes on, preferably
  with a small question the student can only answer if they followed. The rule "Keep answers
  very short unless the student asks for more" in `tone` was not enough: in the tutor
  conversation reproduced in the paper, the first explanation ran to several paragraphs. A
  teacher who wants a different length replaces the one section with a `prompt` row.

### Fixed

- **The help text says the map runs from top to bottom**, not from left to right. Topics are
  columns, and the more composite outcomes lie further down each column. All three languages.

Module versions: `practice-tutor.json` 1.4.0 → 1.5.0. Nothing else changes.

## [0.16.1] - 2026-09-26

### Fixed

- **Skill boxes are orange, and concept boxes stay green.** The rule that gives a skill its own
  fill still targeted `.type-ferdighet`, the Norwegian node type from before the type became
  the English data enum `skill` | `concept`. The engine writes `type-skill`, so no node ever
  matched, and every skill was drawn in the concept green. The rule now targets
  `.type-skill`. The fill is 40% amber with a full amber border, not the pale
  `--amber-tint`: at the tint, the skills read as beige beside the green.

Visual only. No instruction module, language file or tree format changes.

## [0.16.0] - 2026-09-26

### Changed

- **The authoring prompt asks two things before the first draft instead of guessing them:
  which language the tree should be in, and what the students get sloppy about when they
  write in the subject** (`slots.expressionFocus`). In the 0.15.0 benchmark only 4 of 12
  maths authoring conversations asked about sloppiness. The rest guessed, some without saying
  so, and one wrote a Norwegian tree for a teacher whose class is taught in English. In ten
  test runs on the new wording, every conversation asked about sloppiness. In the four runs
  that also had the language question, three asked it. The fourth announced it would write in
  Norwegian and switched when the teacher corrected it. All four trees were in the teacher's
  language.

### Fixed

- **The decomposition model now says outright that a cell containing a comma goes in double
  quotes, config values included**, and its example rows show it with a `description`
  setting. The sentence it replaces ("Several fields can contain commas, so quote them
  properly") was easy to read past. Every file in the benchmark that the builder could not
  open had an unquoted comma in `,config,,description,...`. The checklist says it again.

Module versions: `authoring.json` 1.5.0 → 1.6.0, `decomposition.json` 2.7.0 → 2.8.0. Nothing
else changes.

## [0.15.0] - 2026-09-26

### Changed

- **The instructions are shorter: by about a quarter to a half, with the same rules.** The
  practice tutor a student copies went from about 2,000 words to 1,100, the authoring prompt
  from 6,800 to 4,500, the lesson plan from 2,100 to 1,500 and the test from 1,200 to 900. What
  went was repetition, justification addressed to the reader, and asides like "I am a teacher
  with a spare afternoon, not a project manager". Every rule stayed, and so did every section
  id, placeholder and `order` list, so `prompt` rows in existing trees still find their section.
  The CSV tables and example rows in the decomposition model are unchanged.

  The change was tested before it was made. 204 conversations on Claude Haiku, Sonnet and Opus
  compared the old and new wording on eleven fixtures, English and Norwegian, with simulated
  students and teachers and a blind judge. Every `tree.csv` from the authoring runs was loaded
  in the builder. The short versions matched or beat the old ones for the tutor, the test, the
  lesson plan and the authoring prompt. Two sentences were put back after the first round
  lost: the test's answer key again gives a worked answer for every task, including the ones
  the student got right, and the tutor says it can be wrong in its first message and now and
  then after that.

- **The decomposition model is shorter as a document too.** It now states its copyright rule
  in one paragraph instead of an argument, and drops the reasons given to a human reader for
  several rules. The rules themselves, the tables and the checklist are unchanged. An example
  tree now records `decompositionVersion` 2.7.0.

### Not changed

- **The motivation dialogue keeps its wording.** Three shorter versions each did worse in
  Norwegian than the current one: they steered less towards the point that the subject builds
  on itself, answered "I can't be bothered" with an argument instead of a question, and dropped
  the closing plan. Its length is the material the conversation draws on.
- **The Norwegian and Swedish language files are unchanged.** English (`en.json`) has a
  shorter `outputLanguage` section.

Module versions: `authoring.json` 1.4.0 → 1.5.0, `decomposition.json` 2.6.0 → 2.7.0,
`practice-tutor.json` 1.3.0 → 1.4.0, `test-generator.json` 1.2.0 → 1.3.0, `lesson-plan.json`
1.3.0 → 1.4.0, `shared.json` 1.2.1 → 1.3.0, each subject family 1.1.0 → 1.2.0.
`motivation.json` and `manifest.json` are unchanged.

## [0.14.0] - 2026-09-26

Fixes from a read-through of the paper against the code. Where the paper and the machinery
disagreed, the machinery was changed when the paper described the right behaviour.

### Fixed

- **An unknown `slots.*` or `layout.*` setting is now an error.** Both were accepted by pattern,
  so `slots.expresionFocus` loaded without complaint and did nothing — exactly the silence the
  unknown-setting rule exists to prevent. The four slots the instructions actually use are now
  listed one by one, and the `layout.*` keys are taken from the engine's own layout defaults.
  Only `aids.<n>.*` is still a pattern, since the level numbers are the teacher's own.
- **A `prompt` row aimed at "tutor", "test generator" or "lesson planner" now gets the right
  guess.** The error already fired, but the "did you mean" came from edit distance alone and
  had nothing to offer. It now also matches against each instruction's file name and title in
  the manifest, so "tutor" suggests `node`, "lesson planner" suggests `lessonPlan`.
- **`aidsField` in the decomposition model described a mechanism that does not exist**: an aids
  default per subject, a switch to turn the field off, and level descriptions kept "not in the
  CSV". It now says what the engine does: levels are `aids.*` config rows in `tree.csv`, a node
  names its levels in the `aids` column, there is no default, and a subject without the
  distinction simply leaves both out. The social-sciences family said the same wrong thing in
  `assessmentContext` and is corrected the same way. The example rows now define the levels
  they use, and `percentage` follows the `Term: definition` rule it sat next to.
- **The subject-family rules now reach the model.** The decomposition model told the model to
  read `prompts/subjects/<family>.json`, which a chat model cannot do. The manifest marks
  `authoring` with `appendsSubjectFamilies`, the builder appends every family's `decomposition`
  block after the specification, and a new last section, `subjectFamilies`, tells the model
  which block to use. All of them go in, because the teacher has not named the subject yet when
  the prompt is copied. The social-sciences rule that SOLO level names must never appear in a
  tree was a `_comment`, which is never shown to anyone; it is now part of `guidance`.
- **English instructions no longer point at a section that is not there.**
  `writingStyleGeneral` ended "The language-specific section that follows gives concrete
  examples…", but `languages/en.json` has no such section, by design: it is also the fallback
  for every language without a file of its own. The sentence is gone; the Norwegian and Swedish
  sections introduce themselves already.
- **`languages/en.json` uses English punctuation.** Guillemets («»), which are Norwegian and
  Swedish, are now curly quotes, and a hyphen used as a dash is an em dash. The same fix applies
  to the two lead-ins quoted in `descriptionForm`.
- **The starter tree now follows its own rules and uses what it can.** Skill names are verb
  phrases ("Recognise equivalent fractions", not "Equivalent fractions"), the concept "What a
  fraction is" is now "Fraction", and the tree has aids levels, `slots.courseSpecifics`,
  `topicOrder` and `decompositionVersion`. Exams are the one feature it cannot show, since they
  live in a file of their own.

### Added

- **`decompositionVersion`, a setting that records which version of the decomposition model a
  tree was built against.** The decomposition model said a tree records this; nothing did. It is
  shown under "About the course" and in the builder's settings list, and the checklist asks for
  it.

Module versions: `decomposition.json` 2.5.0 → 2.6.0, `shared.json` 1.2.0 → 1.2.1, each subject
family 1.0.0 → 1.1.0, `manifest.json` 2.0.0 → 2.1.0. The four student instructions are
unchanged apart from the sentence removed from `writingStyleGeneral`, which they share.

## [0.13.0] - 2026-09-25

### Changed

- **The written material is now CC BY 4.0, not CC BY-SA 4.0.** This covers the instructions,
  the subject-family files, the language files and the starter tree. The code stays MIT.
  Attribution is now the only condition: a school or an organisation can adapt the instructions
  or a tree for its own use and publish the result on its own terms. ShareAlike required that a
  published adaptation carry the same licence, which is more than the method needs.

  No instruction text changed, so every module keeps its version number. This is the release
  the AI Skill Trees paper describes.

## [0.12.0] - 2026-09-24

### Changed

- **A diagnostic question in the lesson plan now has three to five options, not exactly four.**
  The lesson planner ends every learning goal with a multiple-choice question, and the students
  answer by holding up fingers. The number of options is now chosen to fit the question: one
  correct option, plus one wrong option for each common misconception worth catching. Three is
  the minimum and five the maximum, since one hand shows five. The instruction says not to add
  options just to reach five, because an option that no student would choose tells the teacher
  nothing.

  The fixed four came from nowhere in particular. The source the paper cites for distractor-driven
  questions (Wiliam & Leahy, *Embedding Formative Assessment*, 2015, p. 92) recommends at least
  three options, and otherwise as many as the content calls for.

  `lesson-plan.json` 1.2.0 → 1.3.0. No other module changes.

## [0.11.0] - 2026-09-22

### Added

- **A tree can be taken with you: one button in the menu, both files.** The download button sits
  last in the action menu and hands over `tree.csv` - the spreadsheet, byte for byte the file the
  tree was built from - together with a single HTML file holding the whole tree. Where the tree
  has an `exams.csv`, that comes too.

  The two answer different questions, which is why it is one button and not a choice. The CSV is
  what a teacher EDITS: open it, change a description, add a node, and rebuild. The HTML file is
  what a teacher SHARES: it works by double-click, with no server and no network, so a class can
  have the tree without having the site. Until now the only way to either was to go to
  /make-your-own/ with a file you did not have.

  The HTML file is the same single-file edition the builder produces - `standalone.html` with the
  engine, the styles, the student instructions, the language file and the tree inside it. It
  carries the tree's `meta.json` and the catalogue vocabulary too, which the builder's own output
  cannot, so «About the subject» survives the download. The teacher-facing instructions
  (`decomposition`, `authoring`) are left out, as they are in the builder: ~27 kB of text no
  student opens.

  **Nothing is hardcoded to one deployment.** The engine finds its own files from its own `src`,
  and the styles from the `<link>` elements the document actually has - so the file looks like the
  page it was downloaded from, and a deployment that adds a stylesheet gets it without anyone
  remembering to change this.

  **The button is absent in the single-file edition itself**, where it would be a detour around
  «save as»: you already have the HTML, and the spreadsheet is inside it verbatim.

  New UI keys `download.button` / `.title` / `.working` / `.failed` in all three language files,
  and a `tree_download` analytics event where the host page provides `aistTrack`.

  **Worth knowing:** one click means two or three downloads, and browsers ask once whether a site
  may download multiple files. That is the cost of the single button; a zip would need a
  dependency this project does not have.

## [0.10.2] - 2026-09-21

### Changed

- **The base edge is back at 15% of the ink colour, after a day at 10%.** 0.10.1 left it at 15%,
  10% was tried on the same afternoon, and 15% is what stands. Below that the structure stops
  being sensed at all on a light background: the point of the faint line is that the shape of the
  tree is still THERE for anyone who looks for it, not that it disappears. The two lifted states
  are untouched, so the gap between a plain edge and a live one is unchanged.

## [0.10.1] - 2026-09-21

### Changed

- **The edges are faint by default, and two things bring one back.** A tree of eighty nodes draws
  several hundred curves, and at full strength they read as a tangle laid over the columns rather
  than as structure - the map got harder to use the more of it there was. The base line is now
  light enough that the shape is sensed without competing with the boxes.

  An edge that leaves a node the learner has CHECKED OFF is drawn darker, because those are the
  edges pointing at what can be started now. That replaces the old rule, which lit an edge only
  when BOTH ends were mastered - a state showing where the learner has already been rather than
  where they can go next, and the one thing on the map nobody needs help finding.

  An edge touching the node open in the detail panel is drawn in the primary green, in or out. It
  answers a different question from the first - «what connects to THIS one?» rather than «where am
  I?» - and it has to be followable across the whole map, so those paths are also moved last in
  the `<svg>`. SVG has no `z-index`: document order is what decides, and a green line left where it
  was drawn disappears under the grey ones around it.

  Colour is never the only signal. The selected node still carries `.active`, and a mastered node
  still has its own ring and a checked box.

## [0.10.0] - 2026-09-21

### Added

- **Search, in the menu next to the list of learning goals.** A tree of eighty nodes has two ways
  in: read the map, or read the list of learning goals sorted by topic. Both fail the same person
  - the one who remembers a WORD from a node but not which topic it was filed under, and who then
  has to read the whole list to find it again. Search is that third way in, and it is the one a
  reader coming back to a tree they have used before actually wants.

  It searches the description as well as the name, because the word someone remembers is more
  often in the description than in the four-word title, and it marks every hit in place so the
  reader can see WHY a node matched rather than having to open it. A result is a button, exactly
  as in the list of learning goals: it closes the panel, scrolls the node into view with the same
  pulse, and opens its detail panel. Enter jumps to the top hit.

  Matching folds case and diacritics, so «sok» finds «søk» and «lare» finds «lære» - a teacher
  typing quickly should not have to get the letter right. Several words all have to match, in any
  of name, description or topic. Nodes matching on the NAME are listed first; everything else
  keeps tree order, so the list is predictable rather than scored. The whole thing runs over the
  nodes already in memory, so it works offline in a downloaded single-file tree like everything
  else here.

## [0.9.1] - 2026-09-21

### Fixed

- **The top line no longer has the graph scrolled up over it.** The 5px down to the first topic
  heading was made in 0.7.2 with a `margin-bottom: -7px` on `.made-with`, and that is the wrong
  side to take it from: a negative bottom margin does not move the line, it moves everything
  after it, so `#graph-scroll` began 7px INSIDE the text. At the top of the graph nothing showed,
  because the canvas has 12px of its own air there. Scroll the map, though, and node cards rode
  up into those 7px and cut the letters in half - reported by Vidar with a screenshot.

  The same 7px now sits as `margin-top` on `#graph-container`, inside the scrolling box. What
  gets trimmed is the empty top of the canvas rather than the bottom of the text, the gap at the
  top of the graph is 5px as before, and cards now stop under the line instead of crossing it.

## [0.9.0] - 2026-09-21

### Added

- **`slots.courseSpecifics` — one setting that reaches every instruction a student is given.**
  Until now a teacher could rewrite ONE section of ONE instruction with a `prompt` row, or add to
  ONE node with the `instruction` column. What there was no way to say was something true of the
  whole course: that its skills are practised on real people and cannot be drilled in a chat, that
  a tick means the reader has tried something rather than answered a question about it, that a
  tool the course forbids must not be suggested. Saying it four times, once per instruction, is
  four things to keep in step, and a teacher who writes it in only two gets a tree that
  contradicts itself depending on which button the reader pressed.

  The setting is **empty by default**, and a tree that does not set it composes exactly the text
  it composed before — this is an addition to the schema, not a change to any existing tree.
  Where it is set, the text is carried unchanged into the practice tutor, the test generator, the
  motivation dialogue and the lesson-plan generator, under the keyword `courseSpecifics`, and it
  says in so many words that it wins over the default where the two disagree.

  It is a **shared section**, held once in `prompts/shared.json`, for the reason that file exists:
  the wording around the teacher's own text is identical in all four instructions, so there is
  nothing for a module to say differently. Its place in `order` is directly after
  `languageSwitch`, before each instruction's own substance, so the model reads what is true of
  the course before it is told what to do in it.

  A `prompt` row aimed at `courseSpecifics` switches the section on too, not only the setting.
  Without that, a teacher who found the keyword on aiskilltrees.com/prompts/ and wrote the row
  rather than the setting would have had it read, echoed back as a setting, and then silently do
  nothing — which is the failure `validatePromptRows()` exists to prevent, and it would have
  been reintroduced by the one section most likely to be written that way.

  `prompts/shared.json` 1.1.0 → 1.2.0, `practice-tutor.json` 1.2.0 → 1.3.0,
  `test-generator.json`, `motivation.json` and `lesson-plan.json` 1.1.0 → 1.2.0, and
  `decomposition.json` 2.4.0 → 2.5.0 for the settings table.

## [0.8.1] - 2026-09-21

### Changed

- **The line at the top left is shorter**: «Matematikk 2P. Lag ditt eget tre: aiskilltrees.com».
  Vidar's wording again. The question it used to open with — «Liker du treet?» — asked the reader
  for an opinion before telling them the one thing the line is there for, and a reader who does
  *not* like the tree is not the reader the invitation is aimed at anyway. All three language
  files changed; the mechanism is untouched.

- **5px rather than 2px** between that line and the first column label, so the sentence reads as
  its own line instead of as a caption on the labels below it. The canvas still has its own 12px,
  so the change is in the negative margin that pulls the line back down over it.

## [0.8.0] - 2026-09-21

### Changed

- **The `description` column no longer carries «The student can».** It was presentation stored
  as data: the same three words in front of every row in every tree, untranslatable,
  unstyleable, and in the way of the one thing the column is for. A description is now the bare
  requirement — a verb phrase for a skill (`add two multi-digit numbers, including cases that
  carry`), a definition for a concept (`The position of a digit decides what the digit is
  worth.`) — and the engine prints the lead-in in front of it, in the tree's own language.

  The two types get **different lead-ins**, because a definition is not a verb phrase and «The
  student can: The position of a digit decides what the digit is worth» does not parse. A skill
  gets «The student can:», a concept «The student can explain:», each on its own line above the
  description and in the primary colour, so it reads as the tool's words rather than the
  teacher's.

  **This is a breaking change to the data format.** A tree written before this renders as «The
  student can: The student can …». `tools/migrate-descriptions.py` does the mechanical half and
  names every row it did not dare touch; the rest is a reading job, and there is no way around
  that — stripping a prefix off a sentence that continues «…, and knows why it works» produces
  something that is still wrong, just less visibly.

- **Every concept is written `Term: definition`**, one line per concept, whether the node
  defines one or four. A node may define several - `Intron and exon` is one box in the map and
  two definitions, written on two lines with a real line break inside the quoted field. The
  engine splits on the line break and on nothing else, so a definition may contain colons and
  semicolons: only what stands before the first colon on a line is read as the term, and it is
  printed in bold.

  The label was optional for a single definition at first, on the argument that the node's name
  already carries the term. Seeing it on the page settled it the other way (Vidar, same day):
  a node with one definition and a node with three then looked like two different formats to
  anyone reading them one after the other, and it is that reading the format exists for. The
  word is repeated; the page is consistent.

  The matching rule in the specification: **a difference between two concepts is a skill, not
  part of a definition.** Knowing two definitions and being able to say what separates them are
  different things, and the second is work — the same argument that sends procedural work out of
  a concept node and into a skill that depends on it.

- **`goal` in the practice tutor is now three sections**, `goal`, `goalSkill` and `goalConcept`,
  with `goalConceptMultiple` added when the node really does hold several definitions. The
  instruction has to complete the same sentence the panel does, and it cannot do that in one
  text that has to serve both types. A `prompt` row naming `goal` still works and now replaces
  the framing only.

### Added

- **`learner`: `pupil`, `student` or `participant`** — what the person learning is *called*. A
  pupil at school and a student at university are the same thing in the tree and different in
  every sentence about it, and Norwegian will not let one word cover both. Only the key goes in
  `tree.csv`; the inflected forms and both lead-ins live in `languages/<code>.json`, because
  inflection is something that varies with language and a teacher should not have to write
  grammar in a spreadsheet. Each language has its own default — school in Norwegian and Swedish,
  university in English — and an unknown value is reported with its row and a guess, like any
  other setting.

  The word reaches the instructions as `{learner}`, `{learnerDefinite}`, `{learners}` and
  `{learnersDefinite}`, available in the language layer and in a `prompt` row — but **not** in
  `prompts/`, which is English and would end up saying «helping eleven practise».

## [0.7.2] - 2026-09-21

### Fixed

- **The gap under the top line, once more, tighter.** What was left after 0.7.1 was
  `LAYOUT.padding` — the canvas's own 12px, which applies to all four sides and is not the place
  to fix one of them. The line is pulled closer instead, with a negative bottom margin and a
  slightly tighter line-height, so the canvas keeps the padding it needs everywhere else.

## [0.7.1] - 2026-09-21

### Fixed

- **The gap between the new top line and the first column label was twice what it should be.**
  Reported by Vidar with a screenshot. Two separate bits of air sat on top of each other:
  `#graph-scroll` kept a 12px padding-top from when nothing was above the graph, and
  `.made-with` added its own below the text — with `LAYOUT.padding` (another 12px, inside the
  canvas) underneath both. The scroll container's top padding is gone and the line's bottom
  padding with it; the canvas padding is what separates them now, which is the one that was
  always meant to.

## [0.7.0] - 2026-09-21

### Added

- **A tree now says what it is and where it came from, on one line at the top left**: «Matematikk
  2P. Liker du treet? Lag ditt eget: aiskilltrees.com». Vidar's wording. It sits in the flex
  column before `<main>`, so the graph loses exactly the height the line takes and nothing
  overlaps; the left margin is `#graph-scroll`'s, so it stands directly above the first column
  label, at that label's size but without the caps and letter-spacing — it is a sentence, not a
  tag.

  **The point is the downloaded single file.** A tree a teacher builds and mails to a class is
  one HTML file with no catalogue around it and no back link anywhere; until now it said nothing
  about where it came from or that the reader could build one. That is why the line is in
  `engine/standalone.html` as well as `engine/index.html`, and why the address is absolute.

  The text is `ui.makeYourOwn` in `languages/<code>.json` like every other string the engine
  shows, so it stands in the tree's own language. The domain is not part of it: an address is
  not a translation, so the engine appends it as the link text, pointing at
  aiskilltrees.com/make-your-own/ — the page the sentence promises.

  A deployment's per-tree pages are copies of `engine/index.html`, so they need re-copying;
  `tools/sync-engine.sh --check` in the website repository reports the drift by name.

## [0.6.0] - 2026-09-21

### Changed

- **Every composed instruction now names its parts: `role: …`, `tone: …`, `mastery: …`.** One
  line in `composePrompt()`, and it does two jobs at once. The model gets the structure XML tags
  would have given it, without the instruction looking like code to the teacher or student
  pasting it in — Vidar's call, and the reason the tags were rejected. And the teacher can read
  the keyword for a `prompt` row straight off the instruction their own students are given,
  rather than looking it up anywhere.

  The keywords are English and camelCase, like everything else under `prompts/`, so a Norwegian
  student sees `writingStyleGeneral:` in front of Norwegian prose. That is the same English
  keyword the `name` column of a `prompt` row already takes, so the two agree; it is new that a
  student sees them. Sections the subject family adds are prefixed the same way, since they are
  sections like any other.

  `/prompts/` does **not** show the prefix: the keyword is already the left-hand column of the
  half-table there, and the prefix is added when the instruction is composed rather than stored
  in the section text, so the page needed no exception.

- **`prompts/decomposition.json` (v2.2.0) has the same shape as every other module now**:
  `order` and `sections`, nothing else. Its `intro` is a section called `about`, first in
  `order`, and its `titles` table is gone. It was the last asymmetry left over from
  `spec/decomposition.md` — the one module with a preamble and a parallel table of human names
  for its sections, which nothing else had and which had to be kept in step by hand.

  The eighteen cross-references inside it went with the titles: `section 4` meant the fourth
  numbered heading, and there are no numbered headings any more. They now name the keyword —
  «the central rule in `whichConcepts`», «This is why `cohort` comes first» — which is both
  stable under reordering and the same name the reader sees in front of the section.

- `prompts/authoring.json` (**v1.3.0**) says that the keyword is printed in front of each part
  of the instruction, so the teacher knows the name is there to be read. The decomposition
  model's data-model section says the same where it explains a `prompt` row.

## [0.5.0] - 2026-09-21

### Added

- **A `prompt` row that does not hit anything is an error now.** Until this release it was read,
  listed back to the teacher as a setting, and then never used — the one place this format was
  silent where it should not have been, and the one 0.4.2 had just finished writing into the
  instructions as a caveat. It is the same failure as an unknown `config` key, with a worse
  outcome: the teacher who asked for "no emoji" believes they got it, and the class gets the
  default.

  Two errors, both naming the row and both guessing at what was meant, the way an unknown
  setting already did:

  - `errorUnknownPromptSection` — the `name` column names a section the instruction does not
    have. `withholdAnswer` is reported with *did you mean `withholdAnswers`?*
  - `errorUnknownPromptTarget` — the `topic` column names something that is not an instruction
    this tree composes. That includes `decomposition` and `authoring`: they are the teacher's
    own, the engine never loads them on a tree page, and a row aimed at one of them does
    nothing.

  What counts as a known section is the instruction's own `order` **plus whatever the subject
  family adds** — that is `sectionOrder()`, the same list composition walks, so the check cannot
  drift from what actually gets used. A row with an empty `topic` applies to every instruction,
  so it passes if any one of them has the section. Validation therefore runs from `bootstrap()`
  after the modules and the family file are loaded, not from `splitRows()`, which is also why
  `splitRows()` now keeps each prompt row's line number.

  Both messages live in `languages/*.json` like every other string the engine shows, in all
  three languages. The offline single-file build gets this for free — it goes through the same
  `bootstrap()` — and the builder at aiskilltrees.com/make-your-own/ lists these errors with its
  existing copy button, so the fix is a paste back into the chat.

### Changed

- `prompts/authoring.json` (**v1.2.0**) and `prompts/decomposition.json` (**v2.1.1**) no longer
  tell a teacher that a mistyped section name goes unreported — it was true for one release.
  They now say it is caught, with the row and a guess, and that looking the name up on
  aiskilltrees.com/prompts/ still saves the round trip. The authoring instruction's list of
  error messages a teacher might paste back gained this pair. The README says the same.

## [0.4.2] - 2026-09-21

### Changed

- **Both teacher instructions now point at the published instructions.** `prompts/authoring.json`
  is **v1.1.0** and `prompts/decomposition.json` is **v2.1.0**.

  The gap was specific. Both told a teacher that any section of the default instruction can be
  overruled with a `prompt` row, and the data model said which columns the row uses — but
  neither said where the instruction and section names come from. The only example was the one
  in the schema (`,prompt,node,tone,…`), so a teacher, or the model helping them, had to guess
  `node`, `exam`, `motivation`, `lessonPlan` and every section id from it. Those names are
  published in full at aiskilltrees.com/prompts/, one card per instruction with every section
  listed under the keyword that names it, which is exactly the keyword the row takes.

  Both files now say so, and say the thing that makes it matter: **a `prompt` row naming a
  section that does not exist is read, reported back as a setting, and then never used — no
  error anywhere.** That is the one place this format is silent where it should not be, and the
  reason is worth knowing rather than fixing blind: the engine only ever looks up section ids
  that an instruction's `order` names, so an unknown id is never consulted. Reporting it would
  mean validating the CSV against every instruction's section list at load time. Not done here.

  The decomposition model also gained a step 11 in the checklist — read what your students will
  actually be told — and the README gained the same pointer next to the row table.

## [0.4.1] - 2026-09-21

### Fixed

- `prompts/decomposition.json` is **v2.0.1**: eight sections ended with a stray `---`. They were
  the horizontal rules that separated the sections while this was a markdown file, and the
  conversion in 0.3.0 carried them into the section bodies, where they mean nothing. They showed
  up on aiskilltrees.com/prompts/ and, worse, in the middle of the instruction a teacher pastes
  into a chat.

## [0.4.0] - 2026-09-21

### Changed

- **The machinery is published under `/assets/`.** `/assets/engine/`,
  `/assets/prompts/`, `/assets/languages/`, `/assets/starter/`. The folder names in this
  repository are unchanged — only the URLs a deployment serves them at — so nothing that cites
  `prompts/decomposition.json` moves.

  The reason is a collision: aiskilltrees.com wants `/prompts/` for a page that shows the
  instructions to a teacher, and that path was the machinery's. The general fix is a prefix that
  says *files the pages load, rather than pages you visit*, which is what `assets` has meant on
  the web for twenty years. Putting all four directories behind it means the next page name
  cannot collide either.

  Two names were rejected. `_assets/` reads as "internal" to a developer, but GitHub Pages runs
  Jekyll, which **drops** directories beginning with an underscore — the machinery would have
  vanished from the published site with no error anywhere. `/method/` describes the contents
  well and is exactly wrong for the purpose: it reads like a page, which is the confusion being
  fixed.

  A deployment that serves the machinery from the old paths needs to move it, or to serve
  `/assets/` as an alias. The engine asks for the new paths and nothing else.

## [0.3.0] - 2026-09-21

### Changed

- **The decomposition model is a prompt module now, and `spec/` is gone.** It was
  `spec/decomposition.md`: the one contribution out of five that had a different shape, a
  different kind of version and a different home. It is now `prompts/decomposition.json`
  (**v2.0.0**), sectioned like the other four, and the folder that held it no longer exists.

  The version is a major bump because the model's output changed with the format: it described
  `nodes.csv`, and a tree is now one `tree.csv` with its settings at the top. Section 3 gained
  the settings table and an example with the `config` and `prompt` rows in it; the checklist
  gained the step of opening the file in the builder.

- **`audience` in the manifest** says who an instruction is for. `student` for the four the
  engine composes, `teacher` for the two a person building a tree uses. The engine loads only
  the first kind — fetching the others on every tree page would cost every reader 20 kB of text
  no student will ever see.

### Added

- **`prompts/authoring.json`** — the instruction a teacher pastes into an AI chat to build a
  tree. It wraps the decomposition model with what the method cannot assume the model knows:
  what the teacher actually wants, what the site does with the file, that the teaching
  instructions themselves may be overruled with a `prompt` row, how to come back later with the
  file and change one thing, what each error message means, and that a tree where almost every
  node has no prerequisites means the work was not done.

  It exists because a teacher should do exactly what a student does — paste one instruction into
  whichever chat they already use, and be taken through the work. That makes the method
  self-similar, and it is why the text is a versioned module here rather than prose on one
  website.

  `spec/authoring-prompt.md` from 0.2.0 is replaced by it.

## [0.2.0] - 2026-09-20

The file format changed: a tree is now one spreadsheet. This breaks every
existing tree, which is what the leading zero in the version number is for —
it is cheap to do now and expensive after 1.0.

### Changed

- **`tree.json` is gone. `tree.csv` is the whole tree.** Settings ride in the
  same table as the nodes, as rows with `config` in the `type` column, `name`
  as the key and `description` as the value; they sit at the top of the file,
  before the nodes. `noder.csv` is renamed `tree.csv` and
  `eksamensoppgaver.csv` to `exams.csv` — English, like the columns and the
  `skill`/`concept` values have always been, and because this is now the file
  a teacher downloads rather than an internal name.

  The reason is the teacher, not tidiness. A tree that arrives as one file can
  be written in a spreadsheet, mailed to a colleague, handed to an AI chat as a
  worked example, and dropped into the builder — all as one thing. Two files
  with different shapes, one of them JSON, is a format for people who already
  know what JSON is.

- **`prompt` rows let a teacher rewrite the teaching instructions** from the
  same spreadsheet: `topic` names the instruction (blank means all of them),
  `name` the section, and the text goes in `instruction`. They resolve above
  everything that comes from a file, because that is the one the teacher edits.

  Only the sections they change — the defaults stay shared and versioned. The
  alternative, baking whole instructions into each tree, would recreate the
  problem this project spent its first release escaping: a fix that reaches
  nobody because everyone has a copy. It is also better evidence: you can say
  exactly what a teacher changed relative to a cited version.

- **An unknown setting is an error.** `aids.2.modell` is reported, with a guess
  at what was meant and the row number, rather than silently doing nothing. In
  a spreadsheet, silence is the dangerous response.

- **The topic order is worked out from the graph** when it is not given:
  lowest level in the column, then median level, then alphabetically. The tops
  of the columns then form a staircase, and the tree reads left to right in the
  order the subject can be taken. `topicOrder` still wins where it is given.
  **This moves columns on existing trees** — Vidar's call, 2026-09-20, on the
  grounds that a derived order is the one a new contributor gets for free.

- **The storage key and the conversation language's name are derived too**, from
  the title and from the language file. The migration writes the storage key
  out explicitly all the same: deriving a new one would throw away every
  student's ticked-off progress, and a published key is data, not a detail.

- **Validation messages moved into the language files.** They were hardcoded
  Norwegian, which was invisible while only Norwegian trees had them and
  obvious the moment an English tree reported a cycle in Norwegian.

### Added

- **`engine/standalone.html` and `window.AIST_BUNDLE`** — the single-file
  edition. Everything the engine would fetch can instead be handed to it as
  data by a `<script>` tag, which is the only way a tree can work from
  `file://`: a page opened from disk has the origin `null`, and `fetch()` is
  refused for it. A script tag is not, because it does not hand the page
  readable bytes, it runs code. Two lines in `fetchJson()`/`fetchText()`; on the
  web the variable does not exist and nothing changes.

- **`starter/tree.csv`** — eight nodes, two topics, one concept, one
  cross-topic prerequisite and one `prompt` row, so every feature appears
  exactly once. It exists to be the format's documentation in working form:
  a filled-in example is worth more to a language model than a schema, and
  it is what a teacher should attach when asking an AI for a tree.

- **`spec/authoring-prompt.md`** — contribution 1 written for a teacher rather
  than for an agent. The full decomposition model stays in `decomposition.md`;
  this is the paste-into-a-chat entry step, and it insists on the part that is
  usually skipped: the prerequisites.

- **`engine/vendor/papaparse.min.js`** — PapaParse now ships with the engine
  instead of coming from a CDN. A downloaded tree cannot depend on a file on
  someone else's machine, and the site stops making a third-party request to
  draw a graph. MIT, v5.7.0.

- **`tools/migrate-to-tree-csv.py`** — the one-off that converted all 19
  published trees.

- `.github/workflows/release.yml` — a push to `main` that bumps `version:` in `CITATION.cff` now
  creates the tag `v<version>` and the GitHub Release by itself, with this file's section for
  that version as the release notes. Creating the tag by hand was the only step in the chain
  that had to happen somewhere other than where the work was done, and it was the one step with
  no judgement in it: the version number is the decision, and the tag follows from it. A version
  with no section here fails the run rather than publishing an unexplained release, which is the
  check that was previously nobody's job. It creates a release and not merely a tag because
  Zenodo archives releases.

## [0.1.2] - 2026-09-20

### Changed

- The student may now ask the AI to switch language, and get it. Every instruction carried an
  absolute prohibition — `languages/<code>.json` → `outputLanguage` said, in so many words, not
  to change language at any point — so a model that was asked directly refused. The prohibition
  was written against a real failure, a model drifting into English halfway through a Norwegian
  conversation, but it was aimed at the model's own initiative and caught the student's request
  along with it. A student who reads the subject in Norwegian but is more comfortable in another
  language was told no by a tool whose whole point is that it adapts.

  The rule is now split the way the layers are split. `prompts/shared.json` gains a
  **`languageSwitch`** section — English source, no language content of its own: an explicit
  request from the reader is honoured at once and holds for the rest of the conversation, while
  a message merely written in another language, a quotation or a borrowed word is not a request,
  so the model still never changes language on its own. Node, skill and concept names keep the
  spelling the tree gives them, with the translation alongside, so the student can still find
  them in the graph after a switch.

  `languages/en.json`, `nb.json` and `sv.json` lose the absolute prohibition from
  `outputLanguage` and keep the rest: which language to start in, that the instruction being
  partly English is not an invitation to answer in English, and the address forms. A `_comment`
  in each says why, so the next language file is not written with the prohibition restored — the
  two would contradict each other, and the model follows the prohibition.

  `practice-tutor.json`, `test-generator.json`, `motivation.json` and `lesson-plan.json` each
  name `languageSwitch` in `order`, directly after `outputLanguage`, and are now **v1.1.0**;
  `shared.json` is **v1.1.0**. No engine change: the section resolves through the fallback to
  `shared.json` that was already there.

## [0.1.1] - 2026-09-20

### Fixed

- `engine/engine.js`: a drag can start on a node box. `.node-box` was excluded from the
  `mousedown` guard in `setupPanning()`, so a quarter of the visible surface — and much more than
  that inside a dense column — refused to pan at all. Clicking a node still opens the detail
  panel: the capture-phase click handler already suppresses that after a real drag. The mastery
  checkbox and the aid-level tag are still excluded. The drag flag is now also cleared on a
  timeout after `mouseup`, so a drag released outside the window cannot swallow the next click.

- `engine/tree.css`: drag-to-pan now works vertically, not only sideways. `main` asks for
  `flex: 1; min-height: 0`, but nothing ever made `<body>` a flex container, so `main` took its
  content height instead. `#graph-scroll` grew to the full height of the graph — 2638px on a
  900px screen — which left it with no vertical scroll range at all, and the window scrolled
  instead. `setupPanning()` sets `scrollTop` on every move; it simply had nowhere to go. `<body>`
  is now the column it was written to be. The same rule was missing in the stylesheet this file
  was ported from, so it was never right, on any tree.

### Changed

- `engine/engine.js`: an institution's display name is read as a single string rather than a
  per-language lookup. Institution names are not translated — an institution has a name, the same
  way a tree is written in one language. Interface headings around it still are. Requires
  `vocabulary.json` with `institution.<key>.label` as a string; the site publishes that file, so
  the two have to move together.

### Added

- `engine/tokens.css` — the engine's default palette and type. Until now every custom property
  `tree.css` uses was defined by the host website, so the engine could not render anywhere else;
  dropped into a folder it came out unstyled. The values are the ones aiskilltrees.com was using
  at extraction, so nothing changed visually there — the engine simply stopped being tied to one
  site. Includes `--aid-1` through `--aid-5`, which are read from `engine.js` rather than from
  the stylesheet and would be missed by a search of the CSS.

### Changed

- `spec/decomposition.md` is now **v1.2.0**. Section 8's licensing argument was written as
  though every tree ends up in the published catalogue, and told every teacher not to copy
  source text because the CSVs are released under an open licence. Most teachers are building a
  tree for their own classroom, where nothing is relicensed and that reason simply does not
  apply — leaving the rule looking like a rule without a reason. The section now says what the
  copyright question actually turns on, which is what is done with the finished tree: licensing
  is marked as applying only to a published tree, the "it is the wrong output anyway" reason is
  marked as applying either way, and a note points out that a private tree can become a
  published one and is cheaper to write correctly than to retrofit. What does *not* depend on
  publication is section 7 — handing a source document to a model is copying regardless — and
  both sections now say so. Checklist step 1 asks for the own-use-or-publication decision along
  with the cohort.
- `spec/decomposition.md` is now **v1.1.0**. Section 7 previously said, without qualification,
  to hand the specification to an agent together with the curriculum. Section 8 governed what
  may go into a published `nodes.csv` but nothing governed what may be handed to a model in
  the first place, which is a separate act of copying. Section 7 now requires that question to
  be settled first, notes that a curriculum is a regulation and free of copyright in Norway
  and Sweden while a private examination body's syllabus is not, and gives the alternative:
  the agent needs the specification and a topic list, not the source document. Section 8's
  licensing point no longer names one organisation as its example.
- Extracted from the private website repository `vidarsko/website_aiskilltrees_com_builder`,
  which is now downstream of this one: `engine/`, `prompts/`, `languages/` and `spec/` are edited
  here and synced to the site.
- `engine/index.html`, the per-tree page template, no longer loads the site's analytics script.
  That tag is specific to one deployment and does not belong in the engine; the site adds it back
  when it publishes.
- The engine's files are served from `/engine/` rather than `/js/` and `/css/`, so the template
  in this repository and the one published on the site differ by exactly one line.

## [0.1.0] - 2026-09-20

First contents. The engine, the instruction modules, the three language files and the
decomposition specification, moved here from the website repository.

This repository is public from the start. That was decided rather than drifted into: the website
fetches a tag from here at deploy time, and a public repository needs no access token for that —
so there is no credential with an expiry sitting between the two, and the failure mode of an
expired token (a red workflow and a site that quietly stops updating) does not exist.

**The tag has to be created before the site can deploy**, since the workflow pins `MACHINERY_REF`
and a missing ref fails the run. Any tag will do for that purpose.

Zenodo is a separate matter and not a prerequisite here. It archives GitHub *releases* rather than
tags, so pushing a tag triggers nothing regardless of whether the webhook is on, and it only picks
up releases created after it is enabled. Switch it on before cutting the release the paper cites —
not before this one.
