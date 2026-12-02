# Patch 5.8

---

## New Features

- Added Achievements! 148 achievements with 317 tiers across Progression, Checkmates, Puzzles, Special and every character
- Achievements count in Ranked, Casual and Tournament games, plus puzzles and daily logins (not friendly or bot games)
- Your past Ranked games, wins, best division, tournament wins and puzzle solves are credited automatically on your first login
- A selection of achievements also unlocks on Steam, Google Play Games and Game Center
- Added a 3-badge achievement showcase to your profile
- New CPU opponent powered by our own engine, with a much stronger Very Hard
- Hard CPU now plays a forced mate whenever it finds one
- Puzzle Maker now unlocks automatically at Gold in Ranked or Puzzles (based on your best rank ever)
- Added a "You can now create puzzles!" announcement when you unlock the Puzzle Maker
- Added a Hide/Show tab to the puzzle screen (desktop) that drops the tray for a clear view of the board
- Puzzle creators can now see every disapproval reason their puzzle received in Review notes
- Upgraded to Google Play Games V2: Android now signs you in automatically

---

## Balance

- A side that still has a Jester can't be checkmated; running out of moves is a stalemate instead
- Capturing an enemy King or Jester no longer lets you leave your own King open to capture (sides with a Jester can still move into check)
- Devils and Minions now count as checkmating material
- No "not enough material" draw while the player to move can take a King or Jester
- Castling with a frozen Rook is now allowed and unfreezes the Rook
- A character returned to a Halo takes that Halo's team; its other Angels and Halos keep theirs
- A Giant carried by two Angels through a Bomb now ends up at the last Angel's Halo
- Spare Angels on a Halo now move onto the character that lands there instead of being lost
- Puzzle rank is now only given when the line you played matches a solution
- Leaving a puzzle after your first move now counts as a fail (streak resets, no rank lost)

---

## UI

- Added an Achievements button under Quests on the main menu
- Added the Achievements menu with category filters, progress bars and Bronze-to-Master tier colors
- Added an achievement unlock pop-up mid-match, and earned achievements on the post-game screen
- Added an Achievements button to every player's profile
- Puzzle feedback is now disapproval-only, and disapproving requires a written reason
- "New puzzle" is greyed out until you reach Gold and explains how to unlock it
- Removed the Puzzle Maker toggle from Settings → Game Play
- Bigger puzzle board on phones
- Puzzle Maker step bar and Next button no longer cover your card on tablets
- The puzzle board now sits below the referee caption on desktop
- Download now only shows on puzzles you've finished, your own, and ones you're reviewing
- Frozen Minions are now iced head to toe on all skins
- The move preview now warns when an enemy Minion or Cow will walk onto that square next turn
- Hid the full-screen toggle on phones and tablets (they're always full screen)
- Removed Play Again and Avoid Player from the puzzle end screen

---

## Stability

- Fixed games where nobody could make moves after the server had been running for a long time
- Fixed the turn check resyncing healthy games during fast play
- Fixed online games getting stuck after an enemy Parasite takes over one of your characters
- Leftover Minions from the previous game are now cleaned up when a board loads
- Android 7.0 or newer is now required

---

## Bug Fixes — Online Matches

- Fixed resyncs when two or more Bombs chain
- Fixed Minions marching in a different order than the server
- Fixed Minions marching into a Bomb blast dying on the wrong square
- Fixed an Angel-protected Minion marching twice after marching into a Bomb
- Fixed an Angel save during a Minion march causing endless marches until the turn timed out
- Fixed Minions marching after a move that already captured the King
- Fixed Giants stalling mid-move at high unit speed
- Fixed resyncs when a hidden Ghost moves while Minions are marching
- Fixed resyncs when a Bomb blast destroys an Angel's Halo
- Fixed a crash when the winning capture is made by a Jester taken over by a Parasite
- Fixed Giant landings knocking characters out in a different order than the server
- Fixed "Invalid Move!" when a Parasite takes over a hidden Ghost
- Fixed every Devil shot on a hidden Ghost causing a resync
- Fixed a Ghost taken over by a Parasite keeping its old look
- Fixed the opponent losing an Angel when a Mage swaps with its own hidden Ghost
- Fixed a Giant pulled or swapped onto its own Angel-saved King being crushed by its own squares
- Fixed a phantom Angel or lost Halo when an enemy Ghost carrying an Angel goes hidden
- Fixed a crash, and the Giant disappearing, after a Fisherman pulls a Giant
- Fixed a Halo blowing up twice when an Angel carries its Giant home onto a Bomb
- Fixed the turn being skipped or never ending when a Giant dies while landing
- Fixed a Mage swap that sets off a Bomb changing the turn twice
- Fixed a desync when a Minion marches onto a frozen ally
- Takebacks now restore both clocks to where they were before the move
- Fixed the draft tray covering the board when joining a game from a puzzle

---

## Bug Fixes — Gameplay

- Fixed revealed Ghosts sometimes being ignored as a threat, allowing moves that didn't escape check
- Fixed a Minion trampling its own King while the enemy is mated ending in a draw instead of checkmate
- Fixed the King staying frozen forever after a Penguin was pulled by a Fisherman and saved by an Angel
- Fixed a Halo switching teams after a Parasite takes over an Angel-carrying character
- Fixed Prince, Checker, Copy Cat and Parasite "has moved" tracking, which affected threefold repetition
- Fixed a false game over after a long Bomb chain
- Fixed a Bomb saved by two Angels being left sitting on a Halo
- Fixed a Halo ending on the wrong square after an Angel-on-Halo chain
- Fixed two Giants overlapping after an Angel carried one into the other's landing
- Fixed a character's two Angels swapping order (Giant, Bomb, or a Ghost after a Fisherman pull), which changed which Angel saves it
- Fixed an Angel vanishing after a King move answered by a Ninja
- Fixed a Devil placing a Minion on a hidden Ghost

---

## Bug Fixes — Puzzles

- Fixed text going behind the referee's head
- Fixed being able to keep moving characters after a puzzle line is finished
- Hints on a Prince or Checker chain now play the whole chain
- Fixed leftover Ghost icons saying there are Ghosts when there aren't
- Fixed spamming Hint or Next while a character is moving breaking the puzzle
- Fixed "No new puzzles" showing when puzzles were waiting
- Fixed the previous puzzle's caption staying on screen
- The hint slot before the first move now always shows
- Fixed reviewers getting gems again for re-approving the same puzzle
- Unrated review puzzles stay in your queue, and approved ones stop coming back

---

## Bug Fixes — Puzzle Maker

- Changing a Berserker's level no longer stacks power-ups
- Removed the "Frozen" row, which made permanent statues (saved puzzles load the same)
- Fixed Sleep Z's disappearing and now showing the exact sleep count
- Fixed preset "no long move" Pawns getting their double step back
- Games no longer end in a draw, checkmate or stalemate while you build
- Going back from Record to Setup no longer breaks Copy Cats, Berserker levels or removable characters
- Goop and Penguin no longer offer a sleep option, and Goop no longer offers freeze
- Fixed Fisherman losing its team outline
- Fixed Goop being listed twice on one square after a Sludge moved
- Fixed Settings → Back flipping the board view while recording a puzzle

---

## Bug Fixes — General

- Army builder Clear now drops a character you're still dragging, so no grey ghost character is left counting toward points
- Local and CPU armies can no longer go over the point limit
- Esc now closes the movement card instead of the menu behind it
- Fixed a fast pinch on phones flinging the camera past its zoom limit
