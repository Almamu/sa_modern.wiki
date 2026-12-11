[← Back to Fixes](Fixes)

## Timing and frame rate: game clock, scripts and minigames

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

Timing and frame rate fixes are on five pages; the others are: [vehicles](Fixes-Timing-Vehicles), [CJ and peds](Fixes-Timing-CJ-and-peds), [camera and cutscenes](Fixes-Timing-Camera-and-cutscenes), [effects and sound](Fixes-Timing-Effects-and-sound).

**Contents (7 entries)**

- [The frame limiter: uneven frames and a jittering camera](#the-frame-limiter-uneven-frames-and-a-jittering-camera)
- [The game clock runs slow at high frame rates](#the-game-clock-runs-slow-at-high-frame-rates)
- [Per-frame countdowns run slow at high frame rates](#per-frame-countdowns-run-slow-at-high-frame-rates)
- [The pool game's cue ball spin and english fade at high frame rates](#the-pool-games-cue-ball-spin-and-english-fade-at-high-frame-rates)
- [Pool balls stay stuck in the rack at high frame rates](#pool-balls-stay-stuck-in-the-rack-at-high-frame-rates)
- [Scripted doors and gates slide faster at high frame rates](#scripted-doors-and-gates-slide-faster-at-high-frame-rates)
- [The dance minigame's timing gets coarse with the PC's uptime](#the-dance-minigames-timing-gets-coarse-with-the-pcs-uptime)

---

### The frame limiter: uneven frames and a jittering camera

- **Symptom:** the follow camera flickers and lags, jumping about 6 cm nearer and farther every frame. With the
  limiter on the game runs at 25 fps, not 30.
- **Cause:** the main loop's limiter compares the time since the game clock's last update with 33 ms, and `Idle`'s
  minimum frame time wait compares that same time with the previous frame's value, unsigned. Frames alternate between
  about 1 and 15 ms with the limiter off, and 33 and 47 ms with it on. The follow camera's lag depends on the time
  step, so it jumps back and forth.
- **Fix:** the menu's "Frame Limiter" entry (Display Setup > Advanced) becomes a frame limit to pick: 25, 30, 60, 90,
  120, 140 or 300 fps, or uncapped (shown as the game's own "OFF"). Each frame starts 1000 / limit ms after the one
  before, on a real clock (QueryPerformanceCounter on Windows, `CLOCK_MONOTONIC` on Linux); `Idle` no longer waits.
  Replays and beat-based scenes keep PC's 30 fps at most. `gta_sa.set` keeps PC's on/off byte (30 is "on"), and the
  limit is stored as `FrameLimit` beside PC's registry settings (`settings.ini` on Linux).
- **Where:** `Idle` (`src/Game/Core/Main.cpp`); the main loop and `psCameraShowRaster` (`src/Game/win/osw.cpp`,
  `port/linux/platform/osw_linux.cpp`); the menu entry (`src/Game/FrontEnd/Frontend.cpp`,
  `src/Game/FrontEnd/Frontend_PC.cpp`).
- **PR / issue:** [#4933](https://github.com/Almamu/sa_modern/pull/4933),
  [#4939](https://github.com/Almamu/sa_modern/pull/4939) (the entry shows a number, no new text) /
  [#4932](https://github.com/Almamu/sa_modern/issues/4932).
- **Verified:** per-frame logs of a scripted walk, in the Linux port and in PC's exe under wine: before, frames
  alternate (0-2 / 12-16 ms) and the camera distance zigzags by 79-114 mm; with a limit of 30, 60 or 140 fps, even
  frames and 1-2 mm. The menu was stepped through every value with `FrameLimit` following.
- **Frame-rate related:** yes.

### The game clock runs slow at high frame rates

- **Symptom:** the time of day, script waits and script timers run slow as the frame rate goes up: about 1% at 30 fps,
  4% at 60, 10% at 300 and 30% or more uncapped (a game minute takes 1.43 s instead of 1 s).
- **Cause:** `CTimer::UpdateVariables` adds each frame's time to the game clock as whole milliseconds, dropping the
  fraction; the unclipped and pause-mode clocks do the same through a float sum (which also loses precision after
  about 4.7 hours of play); and the scripts' `TIMERA`/`TIMERB` add the time step's whole milliseconds.
- **Fix:** each clock, and the script timers' step, carries its fraction of a millisecond to the next frame. PC's
  300 ms clamp and pauses are kept; the time step (and so movement) is unchanged.
- **Where:** `CTimer::Update`, `CTimer::UpdateVariables` (`src/Game/Core/Timer.cpp`), `CTheScripts::Process`
  (`src/Game/Control/script.cpp`).
- **PR / issue:** [#4942](https://github.com/Almamu/sa_modern/pull/4942) /
  [#4937](https://github.com/Almamu/sa_modern/issues/4937).
- **Verified:** game-clock milliseconds per real second, in the Linux port and in PC's exe under wine, at 30 to
  uncapped: before 990 down to about 700; after 999-1001 at every rate.
- **Frame-rate related:** yes.

### Per-frame countdowns run slow at high frame rates

- **Symptom:** timers that count per frame run slow as the frame rate goes up: about 1% at 30 fps, 4% at 60, 10%
  at 300 and 45% at 870 uncapped. Affected: help and zone-name messages, a burning car's time to explode, task,
  ped and vehicle timers, stats counters, gang war timers, the scripts' onscreen clock, the idle camera.
- **Cause:** `CTimer::GetTimeElapsedInMilliseconds` (and its unclipped variant) gives the frame's time step
  truncated to whole milliseconds. About a hundred countdowns add or subtract it every frame, so each frame drops
  its fraction.
- **Fix:** `CTimer::UpdateVariables` works out each frame's whole milliseconds once and carries the fraction to the
  next frame, so their sum follows the time step. While the collision's sub-steps, a replay or a loaded game have
  set another step, PC's value of that step is given.
- **Where:** `CTimer::UpdateVariables` (`src/Game/Core/Timer.cpp`), `GetTimeElapsedInMilliseconds` and
  `GetTimeElapsedInMillisecondsNonClipped` (`src/Game/Core/Timer.h`), `CTaskSimpleIKChain::ProcessPed`
  (`src/Game/Task/TaskBasic.cpp`).
- **PR / issue:** [#4950](https://github.com/Almamu/sa_modern/pull/4950) / [#4943](https://github.com/Almamu/sa_modern/issues/4943).
- **Verified:** game ms per real second of the summed value, the idle camera's ticker and a burning car's blow-up
  timer, in the Linux port and in PC's exe under wine, from 30 fps to uncapped. Before: 990 down to 550. After:
  1000 at every rate (the car explodes after 5.00 s).
- **Frame-rate related:** yes.

### The pool game's cue ball spin and english fade at high frame rates

- **Symptom:** in the pool game the cue ball's english (the draw, follow and side spin it gets when it first touches
  a ball) and the spin from the cue tip's position get weaker as the frame rate goes up: a third of 25 fps's at 140 fps,
  a tenth at 300.
- **Cause:** the script commands `SET_OBJECT_ROTATION_VELOCITY` and `ADD_VELOCITY_RELATIVE_TO_OBJECT_VELOCITY` scale
  the speed they set or add by the frame's time step, as if it were an acceleration, but their users (the pool game,
  DRUGS4) call them once: 2.0 times the asked speed at 25 fps, 0.37 at 140, 0.18 at 300.
- **Fix:** both scale by 2.0, PC's 25 fps time step, at every rate; at 25 fps nothing changes.
- **Where:** `CRunningScript::ProcessCommands1400To1499`, `src/Game/Control/script8.cpp`.
- **PR / issue:** [#5138](https://github.com/Almamu/sa_modern/pull/5138) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook driving a real pool game at the Lil' Probe Inn, headless Linux port, the shot held at
  25 fps's strength: the english added against what the script asked, PC 2.0 / 0.37-0.39 / 0.18-0.19 at 25 / 140 /
  300 fps, with the fix 2.0 at each.
- **Not fixed here:** the shot itself. Above about 30 fps the cue barely hits the ball ("balls do not move"), but that's
  the pool mission script's own arithmetic, not the game's: see [Known issues](Known-issues).
- **Frame-rate related:** yes.

### Pool balls stay stuck in the rack at high frame rates

- **Symptom:** above 25 fps a break moves far fewer balls than on 1.0. One fixed shot moves 9 balls of the rack at
  25 fps (as 1.0 does) but 3 at 30 fps. Uncapped, PC's code moves none ("Foul! No balls hit the rail").
- **Cause:** the rack is a packed cluster, and PC finds each ball's touches once a frame, after its move. What a ball is
  found touching, and so where its speed goes, depends on how far that move took it:
  - `CPhysical::ProcessCollision` undoes a move that still touches a ball, so with uncapped frames' 0.3 mm moves
    knocked balls never got clear of the rack's overlaps;
  - `CObject::SpecialEntityCalcCollisionSteps` checks a ball again at half its move only when the move is longer than
    its radius, which the break's first hit ball's is at 25 fps and isn't at 30.
- **Fix:** the pool balls move in steps of 40 ms of game time, as at PC's 25 fps. A shorter frame skips them, and the
  frame completing 40 ms processes them with a 25 fps time step. Frames of 40 ms or longer are as on PC. The balls are
  drawn in 25 Hz steps, as at 25 fps. This replaces #5650's first fix, which only freed the stuck balls.
- **Where:** `CWorld::Process` (`src/Game/Core/World.cpp`).
- **PR / issue:** [#5653](https://github.com/Almamu/sa_modern/pull/5653) (first [#5650](https://github.com/Almamu/sa_modern/pull/5650)) /
  [#5647](https://github.com/Almamu/sa_modern/issues/5647) (pool1, #4956).
- **Verified:** headless x86-64 port, frames of exactly 1000/R ms, one fixed shot, every ball's place 9 s after it.
  - At 30 fps and uncapped every ball ends within 3 mm of its 25 fps place.
  - The balls' paths add up to 3.69 / 3.72 m against 25 fps's 3.73 m; main had 2.40 / 2.74 m.
  - The 1.0 exe under wine is within 17 mm of every rate, against 5 mm between two of its own runs.
  - Real-time runs agree. The table is on [#5647](https://github.com/Almamu/sa_modern/issues/5647); [video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-deterministic.mp4).
- **Frame-rate related:** yes.

![BEFORE / AFTER: the same break beside 1.0](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5647/pool-deterministic-break.png)

### Scripted doors and gates slide faster at high frame rates

- **Symptom:** doors, gates and lifts that mission scripts slide open move faster the higher the frame rate. In
  "Robbing Uncle Sam" the warehouse door rolls up at once.
- **Cause:** `SLIDE_OBJECT` moves the object by its increments once a call, and all 75 calls in main.scm and
  script.img run once a frame from `WAIT 0` loops. RYDER2's door (0.1 m a frame) rose at 2.5 m/s at 25 fps, 14 at
  140 and 30 at 300.
- **Fix:** the increments are per time step, 25 fps's a frame (`SCRIPT_SLIDE_PER_TIME_STEP`), as for
  `ADD_TO_CAR_ROTATION_VELOCITY`. The object still stops exactly at its destination.
- **Where:** `CRunningScript::ProcessCommands800To899`, `src/Game/Control/script4.cpp`.
- **PR / issue:** [#5208](https://github.com/Almamu/sa_modern/pull/5208) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** from the handler's arithmetic (a fixed step a call, one call a frame in every script); 25 fps is
  unchanged. In a run (fps12, #4956 row 25): CASINO1 ("Fender Ketchup") drives the Feltzer out of the Four Dragons'
  garage while the door slides down. With the old per-frame slide the door was shut 0.5-1 s into the drive at 140 fps
  and uncapped, the car still inside, and the scene never ended (the "car stuck in the garage" report); with the fix
  the car is out in 2.5 s and the player has control at 30, 140 and uncapped.
- **Frame-rate related:** yes.

### The dance minigame's timing gets coarse with the PC's uptime

- **Symptom:** the longer the PC has been up, the less the dance minigame's beats line up with the music.
- **Cause:** `CAEAudioUtility::GetCurrentTimeInMilliseconds` turns the performance counter (counting from boot) into
  milliseconds with floats, whose 24 bits give steps of 8 ms after a day of uptime and 64 ms after a week. The music's
  play time between the stream's updates, which the dance beats follow, is reckoned from it.
- **Fix (from SilentPatch, MIT, by Silent):** the milliseconds are worked out in whole numbers (seconds, then the
  remainder), with no division by a zero frequency.
- **Where:** `CAEAudioUtility::GetCurrentTimeInMilliseconds`, `src/Game/Audio/AEAudioUtility.cpp`.
- **PR / issue:** [#5081](https://github.com/Almamu/sa_modern/pull/5081) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)
