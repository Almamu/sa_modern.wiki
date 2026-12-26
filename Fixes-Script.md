[← Back to Fixes](Fixes)

## Script fixes (main.scm and script.img)

These are bugs in the game's own scripts. They aren't game code, so they aren't under `GTA_FIXES`. They're fixed in
the scripts' source, [Almamu/sa_scm_sources](https://github.com/Almamu/sa_scm_sources), one commit per fix on top of
the PC 1.0 base. `tools/build-scm.py` compiles them, and the release archives ship the fixed `data/script/main.scm`
and `script.img`. The original game files are never patched at run time. Each entry is marked **script fix** and
says whether old saves still load: a save stores the running scripts' positions in main.scm's main part.

**Contents (27 entries)**

- ["Sweet's Girl" locks up in the phone-call scene at high frame rates (script fix)](#sweets-girl-locks-up-in-the-phone-call-scene-at-high-frame-rates-script-fix)
- [The pool game's shot is weak at high frame rates (script fix)](#the-pool-games-shot-is-weak-at-high-frame-rates-script-fix)
- [The pool game's aim, cue tip and ball in hand fly at high frame rates (script fix)](#the-pool-games-aim-cue-tip-and-ball-in-hand-fly-at-high-frame-rates-script-fix)
- [The pool game's english, slow balls and strike animation decay too fast at high frame rates (script fix)](#the-pool-games-english-slow-balls-and-strike-animation-decay-too-fast-at-high-frame-rates-script-fix)
- [The pool CPU's back-swing is too fast at high frame rates (script fix)](#the-pool-cpus-back-swing-is-too-fast-at-high-frame-rates-script-fix)
- [The gym's level menu quits as soon as it opens at high frame rates (script fix)](#the-gyms-level-menu-quits-as-soon-as-it-opens-at-high-frame-rates-script-fix)
- [The weights rep faster at high frame rates (script fix)](#the-weights-rep-faster-at-high-frame-rates-script-fix)
- [The gym says "You have worked out enough for today" for good (script fix)](#the-gym-says-you-have-worked-out-enough-for-today-for-good-script-fix)
- [A gym menu stays on screen after CJ dies on a machine (script fix)](#a-gym-menu-stays-on-screen-after-cj-dies-on-a-machine-script-fix)
- [The Quadruple Insane Stunt Bonus can't be earned (script fix)](#the-quadruple-insane-stunt-bonus-cant-be-earned-script-fix)
- ["Mountain Cloud Boys" freezes CJ on arriving at the meeting (script fix)](#mountain-cloud-boys-freezes-cj-on-arriving-at-the-meeting-script-fix)
- [The driving and bike schools delete random objects of the map (script fix)](#the-driving-and-bike-schools-delete-random-objects-of-the-map-script-fix)
- ["Air Raid" takes the player's heavy weapon (script fix)](#air-raid-takes-the-players-heavy-weapon-script-fix)
- [Saving in Madd Dogg's mansion loses the basketball (script fix)](#saving-in-madd-doggs-mansion-loses-the-basketball-script-fix)
- [Weapons given by scripts with 0 rounds are swapped by any pickup (script fix)](#weapons-given-by-scripts-with-0-rounds-are-swapped-by-any-pickup-script-fix)
- [The strip clubs use up the ambient task sequences (script fix)](#the-strip-clubs-use-up-the-ambient-task-sequences-script-fix)
- ["Ice Cold Killa"'s seagulls are made in Las Venturas (script fix)](#ice-cold-killas-seagulls-are-made-in-las-venturas-script-fix)
- ["Catalyst"'s crates always fly at full power at high frame rates (script fix)](#catalysts-crates-always-fly-at-full-power-at-high-frame-rates-script-fix)
- ["Home Invasion"'s noise meter empties too fast at high frame rates (script fix)](#home-invasions-noise-meter-empties-too-fast-at-high-frame-rates-script-fix)
- [Holding the raise or lower button on a wager screen runs the bet up faster at high frame rates (script fix)](#holding-the-raise-or-lower-button-on-a-wager-screen-runs-the-bet-up-faster-at-high-frame-rates-script-fix)
- [Roulette's held chips go down faster at high frame rates (script fix)](#roulettes-held-chips-go-down-faster-at-high-frame-rates-script-fix)
- [Quitting the Ammu-Nation challenge early doubles some weapons' ammo and takes the shotgun (script fix)](#quitting-the-ammu-nation-challenge-early-doubles-some-weapons-ammo-and-takes-the-shotgun-script-fix)
- ["Farewell, My Love" has Woozie as Claude, in the wrong car and colours (script fix)](#farewell-my-love-has-woozie-as-claude-in-the-wrong-car-and-colours-script-fix)
- [Blowing up the plane of an airport flight leaves the cinema bars on after the respawn (script fix)](#blowing-up-the-plane-of-an-airport-flight-leaves-the-cinema-bars-on-after-the-respawn-script-fix)
- [After failing "OG Loc", a house by Freddy's can be entered (script fix)](#after-failing-og-loc-a-house-by-freddys-can-be-entered-script-fix)
- [OG Loc switches LAHS1A off and on (script fix)](#og-loc-switches-lahs1a-off-and-on-script-fix)
- [PC's two-player games can't be played (script fix and code)](#pcs-two-player-games-cant-be-played-script-fix-and-code)

---

### "Sweet's Girl" locks up in the phone-call scene at high frame rates (script fix)

- **Symptom:** from about 55 fps, the camera never turns to Sweet after the SWEET5A cutscene. The widescreen bars stay and the player has no control.
- **Cause:** the scene moves its camera only while the dialogue's line index is exactly 3, and later exactly 7. The dialogue spends a few frames on each line, so at high frame rates it's already past 3 when the scene's 2 s timer runs out.
- **Fix (from SilentPatch, MIT, by Silent):** the tests are `>= 3` and `>= 7`, the same two opcodes SilentPatch patches.
- **Where:** `sweet5.sc` (mission 18). Saves: unaffected (2 bytes changed, same size).
- **PR / issue:** [sa_scm_sources#2](https://github.com/Almamu/sa_scm_sources/pull/2) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (cut1's analysis on #4956).
- **Verified:** headless port, the mission launched from a save. At 140 fps the scene stayed stuck before the fix; after it, the scene reaches all its cameras at 140, 300 and uncapped. 25 fps is the same frame for frame.
- **Frame-rate related:** yes.

### The pool game's shot is weak at high frame rates (script fix)

- **Symptom:** playing above 30 fps, CJ's shots barely move the balls: 0.11 m/s at 140 fps and 0.005 m/s uncapped, against 1.5 m/s at 25 fps for the same push.
- **Cause:** POOL2 takes the shot's power from how far the drawn cue lags behind the player's push. The cue catches up a third of the gap once a frame, so the lag is a single frame's movement.
- **Fix:** the cue's follow and the shot's test run in 40 ms steps of game time (a 25 fps frame), counted with `+=@`.
- **Where:** `pool.sc`. Saves: unaffected (mission code only).
- **PR / issue:** [sa_scm_sources#9](https://github.com/Almamu/sa_scm_sources/pull/9) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (pool1, #4956).
- **Verified:** pool1's headless kit, a real game of pool: 1.45 m/s at 140 fps, 1.50 at 300, 1.51 uncapped. The 25 fps follow is the same frame for frame.
- **Frame-rate related:** yes. At high rates the cue is drawn in 25 Hz steps.

### The pool game's aim, cue tip and ball in hand fly at high frame rates (script fix)

- **Symptom:** aiming with the keys or a pad, the cue spins out of control at high frame rates (holding D 1 s turns it 925 degrees uncapped, about 25 on 1.0), the cue tip on the spin picture jumps to the rim at once, and the ball in hand flies across the table. The user's "the pool game doesn't work yet".
- **Cause:** POOL2 moves all three a fixed amount once a frame (a degree, 5, 0.01 m), which is PC's 25 fps tuning.
- **Fix:** each moves by the frame's time step (`+=@`), half the old amount, so 25 fps is unchanged. The mouse's aim, by its movement, is as it was.
- **Where:** `pool.sc`. Saves: unaffected (mission code only).
- **PR / issue:** [sa_scm_sources#18](https://github.com/Almamu/sa_scm_sources/pull/18), pin [#5648](https://github.com/Almamu/sa_modern/pull/5648) / [#5647](https://github.com/Almamu/sa_modern/issues/5647) (pool1, #4956).
- **Verified:** the x86-64 port headless, a real game at the Lil' Probe Inn: the aim turns 25.8 / 25.4 degrees for 1 s held at 30 fps / uncapped (30 / 925 before), the cue tip takes 200 / 196 ms to the rim (167 / 7 before); the 1.0 exe under wine as reference. [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-before-after.mp4).
- **Frame-rate related:** yes.

![BEFORE / AFTER: the aim after 1 s held, beside 1.0](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-aim1-before-after.png)

### The pool game's english, slow balls and strike animation decay too fast at high frame rates (script fix)

- **Symptom:** at high frame rates the side, draw and follow spin set with the cue tip has no effect, slow balls stop dead, and CJ's follow-through snaps back to normal speed.
- **Cause:** POOL2 decays the english (x 0.98), slow balls' speed (x 0.9) and the strike animation's speed once a frame: uncapped, 1% of the english is left after 0.25 s, before the cue ball reaches a ball.
- **Fix:** the three run once a 40 ms step of game time (a 25 fps frame), counted with `+=@` as the shot's fix does.
- **Where:** `pool.sc`. Saves: unaffected (mission code only).
- **PR / issue:** [sa_scm_sources#19](https://github.com/Almamu/sa_scm_sources/pull/19), pin [#5648](https://github.com/Almamu/sa_modern/pull/5648) / [#5647](https://github.com/Almamu/sa_modern/issues/5647) (pool1, #4956).
- **Verified:** the same game: the english is 60% of the shot's after 1 s at 30 fps and uncapped (25 fps's 0.98^25; 55% and 0% before).
- **Frame-rate related:** yes.

### The pool CPU's back-swing is too fast at high frame rates (script fix)

- **Symptom:** above 25 fps the CPU player raises and draws back its cue before the shot in a flash: 7 ms uncapped
  against 200 ms at 25 fps.
- **Cause:** POOL2 moves the CPU's drawn cue toward its target once a frame (`pool_update_animation_buffer`). Only the
  player's had been put in 40 ms steps ([sa_scm_sources#9](https://github.com/Almamu/sa_scm_sources/pull/9)).
- **Fix:** the CPU's follow takes the same 40 ms steps.
- **Where:** `pool.sc`. Saves: unaffected (mission code only).
- **PR / issue:** [sa_scm_sources#22](https://github.com/Almamu/sa_scm_sources/pull/22), pin [#5652](https://github.com/Almamu/sa_modern/pull/5652) / [#5647](https://github.com/Almamu/sa_modern/issues/5647) (pool1).
- **Verified:** headless x86-64 port, frames of exactly 1000/R ms, a CPU turn after a foul. The back-swing takes
  200 ms at 25 and 30 fps and 161 ms uncapped; before, it took 200, 167 and 7 ms. [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-deterministic.mp4).
- **Frame-rate related:** yes.

![BEFORE / AFTER: the CPU's back-swing beside 1.0](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-deterministic-cpu.png)

### The gym's level menu quits as soon as it opens at high frame rates (script fix)

- **Symptom:** at high frame rates, pressing RETURN at a gym machine opens the menu and gets CJ straight off again.
- **Cause:** RETURN quits once 20 frames have passed since CJ got on, and a normal key press lasts longer than 20 frames at those rates (67 ms at 300 fps).
- **Fix:** the quit waits 800 ms of `TIMERB` instead, which is 20 frames at 25 fps.
- **Where:** `gymbench.sc`, `gymbike.sc`, `gymdumb.sc`, `gymtread.sc`. Saves: unaffected (streamed scripts aren't saved).
- **PR / issue:** [sa_scm_sources#3](https://github.com/Almamu/sa_scm_sources/pull/3) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (gym1, #4956).
- **Verified:** gym1's headless kit on the treadmill. CJ now gets on with 400 ms at 60 fps, 120 ms at 300 and 40 ms uncapped; before the fix he didn't. 25 fps is unchanged.
- **Frame-rate related:** yes.

### The weights rep faster at high frame rates (script fix)

- **Symptom:** at high frame rates the bench press and dumbbells give their muscle faster, reaching the day's limit up to 13% sooner.
- **Cause:** the drawn lift catches up half its gap to the power bar once a frame, and each rep waits for it.
- **Fix:** the catch-up runs in 40 ms steps of game time. A 5% difference is left at 300 fps: the machines' state tests still poll once a frame.
- **Where:** `gymbench.sc`, `gymdumb.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#4](https://github.com/Almamu/sa_scm_sources/pull/4) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (gym1, #4956).
- **Verified:** gym1's kit at 300 fps. Time to the day's limit: bench 58.9 → 63.4 s and dumbbells 54.1 → 58.7 s, against 67.0 and 62.0 s at 25 fps, where nothing changed.
- **Frame-rate related:** yes.

### The gym says "You have worked out enough for today" for good (script fix)

- **Symptom:** after hitting the gym's daily limit on 30 December, the machines never let CJ on again. A limit hit on 5 December blocks 1-5 January.
- **Cause:** the machines compare the date (day after OR month after the limit's day). The clock never reaches a month's 31st, so December ends on the 30th.
- **Fix (from SilentPatch, MIT, by Silent):** the limit stores and compares the days passed (`GET_INT_STAT DAYS_PASSED`).
- **Where:** the four gym scripts. Saves: load fine. A limit saved as a date usually lets CJ on at once.
- **PR / issue:** [sa_scm_sources#10](https://github.com/Almamu/sa_scm_sources/pull/10) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** disassembly, checked against `CClock::Update`. Not played.
- **Frame-rate related:** no.

### A gym menu stays on screen after CJ dies on a machine (script fix)

- **Symptom:** dying with a gym machine's level menu open leaves the menu on screen until a load, and uses up one of the menu system's two slots.
- **Cause:** the menu loop's death exit has no `DELETE_MENU`.
- **Fix:** the menu is deleted on that exit.
- **Where:** the four gym scripts. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#13](https://github.com/Almamu/sa_scm_sources/pull/13) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (hairB; game side #5349).
- **Verified:** disassembly. Not played.
- **Frame-rate related:** no.

### The Quadruple Insane Stunt Bonus can't be earned (script fix)

- **Symptom:** a stunt jump is never more than a Triple Insane Stunt Bonus.
- **Cause:** the height test (`> 4.0` m) runs after the height variable has been reused for the stats line's decimals, so it never passes.
- **Fix (the bug from SilentPatch, MIT, by Silent):** the test runs while the variable is still the height. SilentPatch instead tests whole metres (> 4).
- **Where:** `hj.sc` (main.scm's main part). Saves: unaffected (same size; nothing after it moves).
- **PR / issue:** [sa_scm_sources#7](https://github.com/Almamu/sa_scm_sources/pull/7) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** headless port with an Infernus launched off the airport runway (11 m high, 219 m long, 2 rolls, 917° of spin). The same jump got 3 flags before the fix and 4 after.
- **Frame-rate related:** no.

### "Mountain Cloud Boys" freezes CJ on arriving at the meeting (script fix)

- **Symptom:** arriving at the meeting by car, CJ sometimes stays frozen in place.
- **Cause:** the meeting scene could start before the stage that gives back CJ's control had run, and starting the scene ends that stage.
- **Fix (from SilentPatch, MIT, by Silent):** the scene also waits for that stage (`journey_audio_flag = 11`), the same condition SilentPatch adds.
- **Where:** `wuzi1.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#5](https://github.com/Almamu/sa_scm_sources/pull/5) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** disassembly against SilentPatch's patch. Not played.
- **Frame-rate related:** no.

### The driving and bike schools delete random objects of the map (script fix)

- **Symptom:** after a school lesson, objects of the map can vanish (the "blackboard glitch").
- **Cause:** the cone cleanup deletes all 46 handles of a shared array, most of them stale handles from earlier lessons.
- **Fix (from SilentPatch, MIT, by Silent; contributed by Wesser):** each school counts the cones it made and deletes only those.
- **Where:** `farlie1.sc`, `bikesch.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#8](https://github.com/Almamu/sa_scm_sources/pull/8) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** disassembly. Not played.
- **Frame-rate related:** no.

### "Air Raid" takes the player's heavy weapon (script fix)

- **Symptom:** after "Air Raid", the player's rocket launcher (or other heavy weapon) is gone.
- **Cause:** the turret's minigun takes the heavy weapon slot, and detaching from the turret empties it.
- **Fix (from SilentPatch, MIT, by Silent):** the weapon is kept at the mission's start and given back in the cleanup (after the detach, with its model loaded), unless CJ was wasted or busted.
- **Where:** `zero1.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#15](https://github.com/Almamu/sa_scm_sources/pull/15) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** headless port, mission failed on the turret. Before the fix the slot held the minigun with 0 rounds; after it, the rocket launcher with 20.
- **Frame-rate related:** no.

### Saving in Madd Dogg's mansion loses the basketball (script fix)

- **Symptom:** saving at the mansion makes the court's basketball disappear.
- **Cause:** the save pickup and the place a save leaves CJ are on the court.
- **Fix (from SilentPatch, MIT, by Silent):** both move beside the court, to SilentPatch's coordinates.
- **Where:** `initial.sc`. Saves: they load, but **new games only** get the fix: a started game keeps the old place in its saved globals.
- **PR / issue:** [sa_scm_sources#11](https://github.com/Almamu/sa_scm_sources/pull/11) / [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** byte-identical to SilentPatch's patch applied to the base.
- **Frame-rate related:** no.

### Weapons given by scripts with 0 rounds are swapped by any pickup (script fix)

- **Symptom:** walking over a weapon pickup silently replaces, for example, the knife "Madd Dogg" gives CJ.
- **Cause:** six `GIVE_WEAPON_TO_CHAR` calls give 0 rounds, and a slot with no rounds counts as empty to a pickup.
- **Fix (from SilentPatch, MIT, by Silent):** those calls give 1 round.
- **Where:** `mansion2.sc`, `casino6.sc`, `heist3.sc`, `GF_Date.sc`, `burg_brains.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#14](https://github.com/Almamu/sa_scm_sources/pull/14) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (spJ, #5007).
- **Verified:** byte comparison: six 0 → 1.
- **Frame-rate related:** no.

### The strip clubs use up the ambient task sequences (script fix)

- **Symptom:** after about 30 strip club visits, ambient scripts can no longer make task sequences.
- **Cause:** the club's script opens three task sequences and clears only two.
- **Fix:** it clears the third (the bouncer's).
- **Where:** `Strip_ambience.sc`. Saves: unaffected.
- **PR / issue:** [sa_scm_sources#12](https://github.com/Almamu/sa_scm_sources/pull/12) / [#5055](https://github.com/Almamu/sa_modern/issues/5055) (soakA; game side #5367, #5368).
- **Verified:** disassembly.
- **Frame-rate related:** no.

### "Ice Cold Killa"'s seagulls are made in Las Venturas (script fix)

- **Symptom:** no seagulls over the skylight in the "Ice Cold Killa" cutscene.
- **Cause:** the first of SYND4's two `CREATE_BIRDS` calls gives X as 2682.42, where it means -2682.42, so the birds
  are made in Las Venturas, far from the player. (The command's handler also read its floats as integers: game code,
  fixed in [#5048](https://github.com/Almamu/sa_modern/pull/5048), under Gameplay and AI.)
- **Fix (from SilentPatch, MIT, by Silent):** the X is -2682.42.
- **Where:** `synd4.sc`. Saves: unaffected (one byte of `main.scm`, the float's sign).
- **PR / issue:** [sa_scm_sources#1](https://github.com/Almamu/sa_scm_sources/pull/1) /
  [#5055](https://github.com/Almamu/sa_modern/issues/5055).
- **Verified:** headless port, SYND4 started from a save under gdb: `CBirds::CreateNumberOfBirds` got
  `from 2682.42 1420.24 28` with the base, `from -2682.42 1420.24 28` (3 seagulls) with the fix.
- **Frame-rate related:** no.

### "Catalyst"'s crates always fly at full power at high frame rates (script fix)

- **Symptom:** on the train in "Catalyst", every crate throw goes at full power above about 40 fps, so the crates fly
  past Ryder instead of to him.
- **Cause:** RYDER3 builds the throw's power bar by 5 once a frame while the button is held: full after 0.8 s at
  25 fps, 0.34 s at 60 and 0.14 s at 140.
- **Fix:** the bar builds in 40 ms steps of game time (a 25 fps frame), counted with `+=@`; a press's first frame makes
  a step.
- **Where:** `ryder3.sc` (mission 25). Saves: unaffected (mission code only; main.scm's main part is the same bytes).
- **PR / issue:** [sa_scm_sources#16](https://github.com/Almamu/sa_scm_sources/pull/16) /
  [#5055](https://github.com/Almamu/sa_modern/issues/5055) (#4956 row 23).
- **Verified:** headless port, RYDER3 played from a save to the train, the button held 200/400/600/1000 ms: before
  25/50/75/100 at 25 fps, 60/100/100/100 at 60 and 100 from 140 fps; after 25/50/75/100 at 25 fps and 30/55/80/100 at
  60, 140, 300 and uncapped (25 fps sees a press a frame later).
- **Frame-rate related:** yes.

### "Home Invasion"'s noise meter empties too fast at high frame rates (script fix)

- **Symptom:** in the Colonel's house in "Home Invasion", the noise meter hardly rises at high frame rates, so the
  stealth part gets much easier.
- **Cause:** GUNS1 decays the meter by 0.99 once a frame, PC's 25 fps tuning (22% a second there): 76% a second at
  140 fps, nearly everything uncapped.
- **Fix:** the decay runs in 40 ms steps of game time (a 25 fps frame), counted with `+=@`. The noise is still added
  once a frame: each sound is an event the script hears in one frame only, at any rate.
- **Where:** `ryder1.sc` (GUNS1, mission 24). Saves: unaffected (mission code only; main.scm's main part is the same
  bytes).
- **PR / issue:** [sa_scm_sources#17](https://github.com/Almamu/sa_scm_sources/pull/17) /
  [#5055](https://github.com/Almamu/sa_modern/issues/5055) (#4956 row 24).
- **Verified:** headless port, GUNS1 from a save with CJ in the house, a quiet sound every 500 ms for 5 s: the meter
  peaked at 71.9 at 25 fps, 38.3 at 60, 16.9 at 140, 11.3 at 300 and stayed at 0 uncapped before; 71.5-72.2 at every
  rate after (25 fps unchanged).
- **Frame-rate related:** yes.

### Holding the raise or lower button on a wager screen runs the bet up faster at high frame rates (script fix)

- **Symptom:** on the wager screens of blackjack, the wheel of fortune, pool, the lowrider challenge and "Cesar
  Vialpando", holding the button to raise (or lower) the bet changes it faster the higher the frame rate: on a $1,000
  table the bet is at the maximum 0.77 s (blackjack) or 0.26 s (the wheel) after the press, uncapped.
- **Cause:** each screen makes one step every pass of its loop, which waits 0 ms, so one step a frame: after the button
  has been held 500 ms on most of them, and from the press on blackjack's lower and the wheel's raise (their flag is
  cleared every pass). 25 steps a second at 1.0's 25 fps, 30 at 30 fps, thousands uncapped.
- **Fix:** a step waits for 40 ms of TIMERA, one frame of 1.0's 25 fps, keeping up to 40 ms of what's left for the next
  one (a 500 ms path's flag gets a third state, "held, waiting"). At 25 fps the steps fall on the same frames as before.
  The 500 ms and the steps' sizes are 1.0's, and blackjack's lower and the wheel's raise still start at the press.
- **Where:** `blackj.sc`, `wheelo.sc` (streamed scripts), `pool.sc`, `lowr.sc`, `sweet6.sc` (missions). Saves:
  unaffected (mission and streamed script code only; main.scm's main part is the same bytes).
- **PR / issue:** [sa_scm_sources#20](https://github.com/Almamu/sa_scm_sources/pull/20) /
  [#5649](https://github.com/Almamu/sa_modern/issues/5649) (the pin: [#5651](https://github.com/Almamu/sa_modern/pull/5651); #4956).
- **Verified:** headless x86-64 port at a Four Dragons table ($1,000 tables) with Shift held, the stake 3 s after the
  press: blackjack $73 / $85 / $700 / $1,000 / $1,000 at 25 / 30 / 60 / 140 fps / uncapped before, $73 at every rate
  after; the wheel $77 / $92 / $920 / $1,000 / $1,000 before, $77 after. The 1.0 exe at its 25 fps: $72-73 and
  $76-77. Pool, the lowrider challenge and SWEET6 have blackjack's raise code and the same change (compiled, not played). [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5649/wager-before-after.mp4).
- **Frame-rate related:** yes.

![BEFORE / AFTER: blackjack and the wheel of fortune with Shift held](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5649/wager-before-after.png)

### Roulette's held chips go down faster at high frame rates (script fix)

- **Symptom:** holding the button that puts chips on a roulette spot (or takes them off) places them faster at high
  frame rates: 8 a second at 1.0's 25 fps, 10 at 30 fps, 12 uncapped.
- **Cause:** after the first 500 ms the next chip is due 80 ms after the frame that placed the last one, and comes on the
  first frame past that: every 3rd frame (120 ms) at 25 fps, 100 ms at 30, 81 ms uncapped.
- **Fix:** the next chip is due 120 ms after the one before was due (`+= 120`), 1.0's 25 fps spacing; one more than 120 ms
  late comes on the next frame. The same chips on the same frames at 25 fps.
- **Where:** `roulette.sc` (a streamed script). Saves: unaffected.
- **PR / issue:** [sa_scm_sources#21](https://github.com/Almamu/sa_scm_sources/pull/21) /
  [#5649](https://github.com/Almamu/sa_modern/issues/5649).
- **Verified:** headless x86-64 port at a Four Dragons roulette table ($20 chips), Shift held, the stake 3 s after the
  press: $440 / $520 / $640 at 25 / 30 fps / uncapped before, $440 at each after; the 1.0 exe at 25 fps: $440. [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5649/roulette-before-after.mp4).
- **Frame-rate related:** yes.

![BEFORE / AFTER: roulette with Shift held](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5649/roulette-before-after.png)

### Quitting the Ammu-Nation challenge early doubles some weapons' ammo and takes the shotgun (script fix)

- **Symptom:** quitting the Ammu-Nation shooting range challenge before its last stage hands the player's weapons back
  wrong. A weapon of a slot whose stage wasn't reached comes back with double its ammo when it isn't the challenge's
  own weapon of that slot (an MP5 instead of the Micro Uzi, an M4 instead of the AK-47, a combat shotgun instead of
  the shotgun). The shotgun-slot weapon is lost altogether.
- **Cause:** on the way out the script removes the challenge's four weapons by type (pistol, Micro Uzi, shotgun,
  AK-47), then gives back the weapons it saved. Before their stage the player still holds his own weapon in that slot.
  When it's another type it isn't removed, and giving the saved weapon adds its ammo to it. The removals were also out
  of step with the slots given back: the Micro Uzi was removed before the shotgun slot was given back, and the
  shotgun after it, which removed the shotgun just given.
- **Fix:** before each slot's saved weapon is given back, whatever weapon is in that slot is removed
  (`GET_CHAR_WEAPON_IN_SLOT`), in the same order as the slots are given back.
- **Where:** `Sh_range.sc` (a mission). Saves: unaffected.
- **PR:** [sa_scm_sources#26](https://github.com/Almamu/sa_scm_sources/pull/26), by
  [wiger3](https://github.com/wiger3). Thank you!
- **Verified:** the headless x86-64 port, quitting the challenge during the pistol stage. Walking in with a Desert
  Eagle 100, Shotgun 30, MP5 200 and M4 300, the player left with the Desert Eagle, no shotgun, MP5 400 and M4 600
  before, and with the same weapons he walked in with after. Walking in with a Pistol 40, Combat Shotgun 50, Micro Uzi
  120 and AK-47 200, the combat shotgun came back with 100 before, and 50 after.
- **Frame-rate related:** no.

![BEFORE / AFTER: the weapons after quitting the challenge in the pistol stage](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/sa_scm_sources-26/ammu-challenge-weapons-before-after.png)

### "Farewell, My Love" has Woozie as Claude, in the wrong car and colours (script fix)

- **Symptom:** in the Badlands B race against Claude ("Farewell, My Love"), Claude is Woozie's model, and Claude and
  Catalina race in a purple Elegy instead of the ZR350 of the cutscene. The player's ZR350 is grey in the cutscene but
  black in the race.
- **Cause:** the race loads Woozie's model for Claude (`wuzimu//claude` in the source), puts Claude's model on the
  third racer (the Elegy) instead of the first (the ZR350), and never sets the player's car colour, so it's colour 0,
  black. Claude's ZR350 had colour 4.
- **Fix:** Claude's own model, in the first racer's ZR350, colour 25. The player's ZR350 gets colour 33, the car
  colour closest to the cutscene model's grey (120, 120, 120). It's still not an exact match, as cars are lit
  differently from cutscene objects.
- **Where:** `RaceTour.sc` (a mission). Saves: unaffected.
- **PR:** [sa_scm_sources#27](https://github.com/Almamu/sa_scm_sources/pull/27), by
  [wiger3](https://github.com/wiger3). Thank you!
- **Verified:** the headless x86-64 port, the race's start. Before, Woozie was in a purple Elegy and the player's car
  was black. After, Claude and Catalina were in a ZR350 of colour 25, and the player's car was grey.
- **Frame-rate related:** no.

![BEFORE / AFTER: Claude's car at the start](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/sa_scm_sources-27/claude-car-before-after.png)

![BEFORE / AFTER: the player's ZR350](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/sa_scm_sources-27/player-car-before-after.png)

### Blowing up the plane of an airport flight leaves the cinema bars on after the respawn (script fix)

- **Symptom:** on the airport flight between cities (bought at the ticket machine), if the plane is destroyed the
  player is wasted, and comes back at the hospital with the widescreen bars on for good: no HUD, no radar, no
  camera-mode button. If the plane is dead but the player lives (wrecked in water), the flight's cinema camera flies
  on with the player's controls off, and the skip and jump prompts do nothing.
- **Cause:** the flight loop does all of its work inside `IF NOT IS_CAR_DEAD pl_plane`. The death's cleanup turns the
  cinema camera off and the HUD on, but never the widescreen the flight switched on. planes.sc isn't a mission, and
  the game's respawn doesn't touch the widescreen. With the player alive, the loop idles for ever.
- **Fix:** the cleanup switches the widescreen off when the flight switched it on. A dead plane with the player alive
  calls the trip off the way the end of a flight tidies up: a fade, the player by the ticket machine, the camera
  behind him, the widescreen off. The trip is cancelled and control given back; the plane isn't made indestructible
  (PC's script checks `IS_CAR_DEAD` at every use, so the plane is meant to be destroyable).
- **Where:** `planes.sc` (a streamed script). Saves: unaffected.
- **PR / issue:** [sa_scm_sources#28](https://github.com/Almamu/sa_scm_sources/pull/28) /
  [#5837](https://github.com/Almamu/sa_modern/issues/5837) (the pin: [#5838](https://github.com/Almamu/sa_modern/pull/5838)).
- **Verified:** headless x86-64 port, a new game, the LA ticket machine bought through ADPLANE, the AT-400 blown up
  12 s into the flight: the widescreen still on 30 s after the respawn before, off at the respawn after. The plane
  "drowned" instead: the cinema camera flying on before, the player back by the LA ticket machine with control after.
  [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5837/plane-flight-destroyed.mp4).
- **Frame-rate related:** no.

![BEFORE / AFTER: the plane blown up in the airport flight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5837/plane-flight-destroyed.png)

![BEFORE / AFTER: the plane dead with the player alive](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5837/plane-dead-player-alive.png)

### After failing "OG Loc", a house by Freddy's can be entered (script fix)

- **Symptom:** failing "OG Loc" (Big Smoke's first mission) by Freddy's house, the houses round it in East Los Santos
  have their door marker on, and CJ can walk into the burglary interior at any time, with no burglary on, until he
  goes far enough for the houses to stream out.
- **Cause:** `smoke1.sc` switches `LAHS1A` off at its start and back on in its cleanup (`SWITCH_ENTRY_EXIT LAHS1A
  TRUE`), for a fail and a pass alike. `LAHS1A` is the burglary interior shared by nine houses round Freddy's: its
  inside is a plain entry exit, but each house's door is a burglary house's, shut unless the burglary mission is on.
  The switch opens every entry exit of the name, so the doors streamed in when the mission ended were left open.
- **Fix:** the cleanup also runs `ENABLE_BURGLARY_HOUSES FALSE`, as the burglary mission's own cleanup does: the
  doors shut again, the inside left open.
  Since [sa_scm_sources#32](https://github.com/Almamu/sa_scm_sources/pull/32) ([#5900](https://github.com/Almamu/sa_modern/issues/5900))
  the mission no longer switches LAHS1A at all, so the doors are never opened and that line is gone too.
- **Where:** `smoke1.sc` (mission 27). Saves: unaffected (no variable, the main part the same; the mission's code 4
  bytes longer).
- **PR / issue:** [sa_scm_sources#31](https://github.com/Almamu/sa_scm_sources/pull/31) /
  [#5841](https://github.com/Almamu/sa_modern/issues/5841) (the pin: [#5842](https://github.com/Almamu/sa_modern/pull/5842)).
- **Verified:** headless x86-64 port, a new game, the mission started and failed by Freddy's house (Smoke's car
  destroyed), then CJ walked at a `LAHS1A` door. Before: the nine doors open after the fail, CJ went in. After: the
  doors shut, CJ stays outside.
- **Frame-rate related:** no.

![BEFORE / AFTER: walking at a burglary door after failing OG Loc](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5841/ogloc-fail-door-before-after.png)

---

### OG Loc switches LAHS1A off and on (script fix)

- **Symptom:** none on its own. PC's version left the burglary doors by Freddy's open after the mission, which
  sa_scm_sources#31 fixed (below). Once a door links only to an enabled pair
  ([#5900](https://github.com/Almamu/sa_modern/issues/5900)), a LAHS1A door streamed in during the mission would lead
  nowhere afterwards.
- **Cause:** `smoke1.sc` runs `SWITCH_ENTRY_EXIT LAHS1A FALSE` at its start ("switching burglary door off") and
  `TRUE` in its cleanup. The doors are burglary houses', already shut unless the burglary mission runs, and that
  mission can't run during a story mission. The mission never uses LAHS1A's inside, so the switch did nothing for it.
- **Fix:** both switches are gone, and #31's `ENABLE_BURGLARY_HOUSES FALSE` with them, since nothing opens the doors
  any more.
- **Where:** `smoke1.sc`. Saves: unaffected (the main part and its globals are the same).
- **PR / issue:** [sa_scm_sources#32](https://github.com/Almamu/sa_scm_sources/pull/32) (pinned in
  [#5942](https://github.com/Almamu/sa_modern/pull/5942)) / [#5900](https://github.com/Almamu/sa_modern/issues/5900).
- **Verified:** the `scm` check (the scripts compile, saves load), and with #5942: OG Loc's old switch emulated leaves
  the 11 LAHS1A doors unlinked, and without it they link and open in a burglary.
- **Frame-rate related:** no.

---

### PC's two-player games can't be played (script fix and code)

- **Symptom:** PC 1.0 has none of the PlayStation 2's "2 PLAYER" pickups: the five games, the five run-arounds and the girlfriends' rampages. A second pad does nothing, and in a two-player game player 2's weapon icon sat over his health bar.
- **Cause:**
  - PC's main.sc kept the PS2's `Tplay_mission_loop` in a comment and never started it, so its 16 missions were never compiled. They are in the source, byte for byte the PS2's.
  - PC's code never read a second pad: `CapturePad(0)` is its only read. CPad 1 is the pad player 2's ped and the pickup's start (`InputHowLongAgo() < 500`) read, and it never had any input.
  - PC kept the PS2's player 2 weapon icon offset (111) as raw pixels. On the PS2 it was in units of a fixed 640-wide screen.
  - The rest of the two-player code (camera, HUD, radar, CGameLogic, the script commands) is the PS2's and intact.
- **Fix:**
  - **Scripts:** the loop sits at the very end of the main section, after mobile.sc's code, and gym_loop's thread runs it on its way back to its own loop. The 16 missions come after PC's 135 (sa_script_compiler#2 lets a subscript launch them). The pickups' models are given by id.
  - **Pads:** every pad is player 1's. The pad that presses player 2's Sprint button at the pickup becomes his until the game ends; with only one pad, player 1 plays on the keyboard and mouse.
  - **Settings:** each player has the same pad settings: bindings, inversions, Vibration and a new Stick Sensitivity. Controller Setup has a Player row in both menu styles. Player 2's settings go in sa.ini's `[Player2]` and `[Player2Bindings]`.
  - **Texts:** the pickup's text names player 2's button as his pad's glyph, and his prompts use his pad.
  - **HUD:** player 2's icon offset is scaled like every other HUD position.
  - As on the PS2, the game pauses if player 2's pad goes away during a game.
- **Where:**
  - scripts: `main.sc`, `main/misc/mobile.sc`;
  - code: `src/Game/win/PadDevices.cpp`, `src/Game/Core/PlayerPads.cpp`, `src/Game/Core/ControllerConfig.cpp`, `src/Game/FrontEnd/hud.cpp`, the menus;
  - texts: sa_data_files' MAIN tables.
- **Saves:** they keep loading both ways. The missions make main.scm's header 64 bytes longer and move its code, so the builds keep saves in 1.0's layout and shift the scripts' positions as they load and save (`CTheScripts::MainScriptCodeDelta`, docs/saves.md). The original exe running these scripts can't load older saves.
- **PR / issue:** [sa_scm_sources#33](https://github.com/Almamu/sa_scm_sources/pull/33), [sa_data_files#31](https://github.com/Almamu/sa_data_files/pull/31), [sa_script_compiler#2](https://github.com/Almamu/sa_script_compiler/pull/2), [#5956](https://github.com/Almamu/sa_modern/pull/5956), [#5960](https://github.com/Almamu/sa_modern/pull/5960) / [#5954](https://github.com/Almamu/sa_modern/issues/5954).
- **Verified:** on the headless Linux port with two test pads, and with one:
  - an older save loads;
  - the pad that presses A at the pickup becomes player 2's and starts "Run-around LS";
  - player 2 picks a character with his pad, and both players move;
  - player 2's HUD matches PCSX2's at 1440x1080, and is right at 2560x1440 too;
  - a save made with the new scripts loads in main's build.

  The user's test with two real pads is still pending.
- **Frame-rate related:** no.

![player 2's HUD](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5954/p2-hud-before-after-ps2.png)

![Controller Setup's players](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5954/controller-setup-players.png)

![pickup text and prompts](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5954/pickup-text-prompts.png)

Videos: [the pad that starts a game](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5954/two-player-pad-claim.mp4), [before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5954/two-player-before-after.mp4)

---

[← Back to Fixes](Fixes)
