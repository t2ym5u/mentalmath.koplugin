# Changelog

All notable changes to this project will be documented in this file.

Reconstructed from this repository's git history: each release lists the
feature and fix commits it carried. Version bumps, screenshot additions
and CI syncs are left out.

## [1.4.11] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.4.10] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.4.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.4.8] - 2026-12-09

### Fixed
- The countdown reads the clock instead of counting ticks: a tick that runs
  late (slow repaint) no longer stretches the time per question, and the time the reader
  sleeps is not counted.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.
- Each second only the clock is repainted, not the whole screen (less work
  for the reader's single core).

## [1.4.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.4.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.4.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.

## [1.4.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.4.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.4.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.4.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.4.0] - 2026-11-05

### Changed
- Wrong answers now look like real slips: a tens error (same last digit),
  an off-by-one or two, or a neighbouring line of the times table. They
  were random numbers up to 20 away, so in about 3 questions out of 4 the
  right answer was the only choice ending in its digit; with an answer of
  10 or more that now happens about 1 time in 5. The right answer also
  sits anywhere in the order (it was rarely the largest).

### Fixed
- The rules no longer say the difficulty increases as you progress: it
  stays at the level chosen in the menu.
- The rules no longer mention typing the answer on a keyboard or points
  for speed: you tap one of four choices, and the score counts correct
  answers out of all answers, with your streak.

## [1.3.3] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.3.2] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.3.1] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.3.0] - 2026-11-02

### Added
- Multiplayer "buzzer" mode, listed as "Mental Math · multiplayer" under
  Tools → Games → Party & quiz (or Mode: Multiplayer in the menu). One
  calculation is shown very big for the whole table; players shout, Answer
  reveals the result and the reader asks who was first and right (or
  nobody) for one point. A match is 10 to 30 questions (Questions setting),
  with an optional time limit per question (Time limit: 5–20 s) and the
  usual Difficulty. A final scoreboard names the winner; player names are
  remembered and a match in progress is saved and restored. Solo play and
  its saved score are unchanged.
- Separate rules for the multiplayer mode, reachable from the solo rules.

## [1.2.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.2.0] - 2026-10-30

### Changed
- Redesigned play screen, in line with the other games: the question box
  fills the available room, and the four answers are one full-width pad
  with large bold numbers that are easy to read and hit. The status line
  reads "difficulty · Correct: n/m (p%) · Streak: n · ✓" and wraps in
  landscape instead of being cut off.
- Title-bar menu in the same order as every other game, with the current
  value shown: New game (was "New") and "Difficulty: Easy" (was a bare
  "Easy").
- New README screenshot.

### Fixed
- Long questions ran off both sides of the question box, and the question
  was oversized on high-DPI screens: its size was set in pixels and then
  scaled again by the screen DPI. It is now fitted to the box and centred.

## [1.1.15] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.1.14] - 2026-08-05

### Added
- Add ES and DE translations

## [1.1.13] - 2026-08-05

### Changed
- Add issue/PR templates and CONTRIBUTING.md

### Fixed
- Use English source strings for i18n (was French, showed wrong in English locale)

## [1.1.12] - 2026-08-04

### Changed
- Symlink common/ to shared game-common

### Fixed
- Correct vertical centering of question text

## [1.1.9] - 2026-07-29

### Fixed
- Drop deprecated name field from _meta.lua

## [1.1.8] - 2026-07-29

### Changed
- Use bordered buttons for the answer grid

## [1.1.6] - 2026-07-28

### Changed
- Add GPL-3.0 LICENSE

## [1.1.1] - 2026-07-15

### Added
- Adopt TitleBar header, sync common/ with game-common

### Changed
- Remove ../game-common/ fallback from package.path

## [1.1.0] - 2026-07-08

### Added
- I18n FR/EN translation + bump to 1.1.0
