[← Back to Fixes](Fixes)

## Timing and frame rate: camera and cutscenes

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

Timing and frame rate fixes are on five pages; the others are: [vehicles](Fixes-Timing-Vehicles), [CJ and peds](Fixes-Timing-CJ-and-peds), [effects and sound](Fixes-Timing-Effects-and-sound), [game clock, scripts and minigames](Fixes-Timing-Clock-and-minigames).

**Contents (7 entries)**

- [Cutscenes run ahead of their audio above about 5,000 fps](#cutscenes-run-ahead-of-their-audio-above-about-5000-fps)
- [A cutscene's look-at point cuts a few frames before its camera](#a-cutscenes-look-at-point-cuts-a-few-frames-before-its-camera)
- [The pad camera won't start a slow turn at high frame rates](#the-pad-camera-wont-start-a-slow-turn-at-high-frame-rates)
- [The camera snaps forward onto CJ several times a second at 200-300 fps](#the-camera-snaps-forward-onto-cj-several-times-a-second-at-200-300-fps)
- [Drive-by aiming with the mouse turns back or stops at high frame rates; the pad's aim turns unevenly](#drive-by-aiming-with-the-mouse-turns-back-or-stops-at-high-frame-rates-the-pads-aim-turns-unevenly)
- [The cinematic camera's helicopter and lamp-post shots cut short at high frame rates](#the-cinematic-cameras-helicopter-and-lamp-post-shots-cut-short-at-high-frame-rates)
- [The idle camera drops the ped it's watching at once at high frame rates](#the-idle-camera-drops-the-ped-its-watching-at-once-at-high-frame-rates)

---

### Cutscenes run ahead of their audio above about 5,000 fps

- **Symptom:** with the frame rate uncapped in a light scene, such as an interior or a cutscene, everything runs fast.
  The cutscene's camera cuts and lines come before its voices, and the cutscene ends before the audio does. The intro
  ended 11 s early.
- **Cause:** `CTimer::UpdateVariables` gives a frame shorter than its least time step (0.01, 0.2 ms) that whole step.
  So above about 5,000 fps, game time runs ahead of real time and of the audio: the cutscene clock, the camera path,
  the animations, the fades.
- **Fix:** `CTimer::Update` makes a frame that short wait for the rest of the step (`LEAST_TIME_STEP_MILLISECONDS`), as
  a frame limit of about 5,000 fps would. It doesn't wait in a pause or a photo.
- **Where:** `CTimer::Update`, `src/Game/Core/Timer.cpp`.
- **PR / issue:** [#5208](https://github.com/Almamu/sa_modern/pull/5208) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless 64-bit Linux port, uncapped. SWEET5A (21.2 s, about 5,300 fps) ended at 18.9 s real before
  the fix and 21.2 s after. INTRO1A (100.7 s, about 5,600 fps) ended at 89.2 s before and 100.5 s after. Cuts land at
  their times, and the audio stays within 20 ms. 25-300 fps are unchanged.
- **Frame-rate related:** yes.

### A cutscene's look-at point cuts a few frames before its camera

- **Symptom:** at high frame rates, some cutscene cuts show a wrong framing for a frame or a few: the new shot's
  direction from the old shot's camera position. Sweet's Girl's first cutscene has this at 9.9 s and 17.9 s.
- **Cause:** `FindSplinePathPositionVector`/`Float` step `Process_FlyBy`'s static path marker past a short segment (a
  cut, 32 ms or less), and the step stays for the next frame. Where a short segment lies just ahead of a cut, a second
  frame inside it steps past the cut too, up to 16 ms early. At 25 fps two frames never fall in one such segment.
- **Fix:** the step is taken on a copy of the marker, for that frame only.
- **Where:** `CCam::Process_FlyBy`, `src/Game/Core/cutscenecamera.cpp`.
- **PR / issue:** [#5208](https://github.com/Almamu/sa_modern/pull/5208) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** SWEET5A at 140 and 300 fps: before the fix, the look-at cut 7-13 ms before the camera at both cuts;
  after it, both cut in the same frame. A simulation of the marker logic over all 148 camera
  paths: PC showed a wrong point in 9, 15 and 17 cutscenes at 60, 140 and 300 fps (up to 9.5 m off), none at 25 fps;
  the fix in none.
- **Frame-rate related:** yes.

### The pad camera won't start a slow turn at high frame rates

- **Symptom:** with a controller, holding the right stick part way doesn't turn the on-foot camera at high frame
  rates. A sixth of the stick turns it 3.5 degrees a second at 25 and 60 fps and not at all from 140 fps. A third of it
  turns it 58 degrees a second up to 300 fps and not at all uncapped. The camera's swing behind the player and its
  pitch, and the car camera's, stop and start the same way.
- **Cause:** `Process_FollowPed_SA` and `Process_FollowCar_SA` have two floors written for one frame. The turn speed eases
  toward the stick's by `1 - rate^timestep` a frame and is set to 0 under 0.0001. From rest, a short frame's first step
  is under that, so the speed went back to 0 every frame. `gAlphaTol`/`gBetaTol` hold an angle that would move less
  than 0.0001 rad in a frame and drop the move: at 25 fps that's a turn slower than 0.0025 rad/s, at 3,000 fps one
  slower than 0.3 rad/s.
- **Fix:** the speed floors test the speed a 25 fps frame would have left. The angle holds are 0.0001 rad a 25 fps
  frame, per time step. At 25 fps nothing changes. The mouse camera doesn't use either.
- **Where:** `CCam::Process_FollowPed_SA`, `CCam::Process_FollowCar_SA`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5426](https://github.com/Almamu/sa_modern/pull/5426) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, right stick held, at 25 / 60 / 140 / 300 fps and uncapped
  (~3,300). Stick 20 of 128: PC 3.51 / 3.51 / 0 / 0 / 0 deg/s, the fix 3.51 at every rate. Stick 40: PC 58 up to
  300 fps and 0 uncapped, the fix 58 at every rate. The mouse camera's turn is unchanged (93.99 deg/s). The car camera
  was checked by reading only.
- **Frame-rate related:** yes.

### The camera snaps forward onto CJ several times a second at 200-300 fps

- **Symptom:** when aiming a gun on the jet pack, or with the pad's follow camera, the camera hitches while CJ moves.
  At 200-300 fps it falls back from CJ and then jumps forward up to 0.65 m in a single frame, many times a second.
  This was the user's camera "jitter" on the 64-bit port (33 jumps in 4.5 s of their own recording at ~225 fps). From
  50 to 250 fps with even frames there are no jumps, but the camera trails a moving CJ: at 20 m/s, 0.11 m further back
  at 60 fps, 0.47 m at 140 and 0.59 m at 225.
- **Cause:** `CCam::Process` aims the camera at a level-and-trend estimate of the player's position. It skips the
  estimate, taking the position as it is, when the time step is under 0.2 (frames shorter than 4 ms). The trend is
  `move / Max(1, timestep)`, which is a time step's move only at 50 fps and below. Above that the estimate lags more
  the higher the rate, until at 250 fps the skip puts it back on the player. Frames near 4 ms cross that line all the
  time, and each short frame snaps the camera forward. The mouse camera on foot doesn't use the estimate.
- **Fix:** the estimate runs at every frame rate, and its trend is a time step's move. At 50 fps and below nothing
  changes.
- **Where:** `CCam::Process`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5441](https://github.com/Almamu/sa_modern/pull/5441) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. The test was a jet pack flight at 19 m/s, aiming a Micro SMG,
  sampled over 6 s. Snaps (drops of more than 0.15 m in a frame), PC / fix:
  - even frames at 25 / 60 / 140 / 225 / 300 fps and uncapped: 0 / 0 at every rate.
  - uneven frames: at ~210 fps, 133 / 0; at ~265 fps, 90 / 0.
  - with a mouse turn at ~210 fps uneven: 50 / 0.
  - on foot with the pad camera at ~210 fps uneven: 30 / 0.

  The camera's distance from CJ, PC: 4.32 / 4.42 / 4.78 / 4.90 m at 25 / 60 / 140 / 225 fps. The fix gives 4.32 m at
  every rate.
- **Frame-rate related:** yes.

### Drive-by aiming with the mouse turns back or stops at high frame rates; the pad's aim turns unevenly

- **Symptom:** in a drive-by, turning the aim with the mouse turns slower and slower from about 200 fps and pulls back
  to the car's heading; uncapped the aim doesn't turn at all. With the pad, the aim cameras (on foot, on the jet pack,
  the drive-by, the sniper) turn unevenly when frames are uneven, as at 200-300 fps.
- **Cause:** `CCam::Process_AimWeapon` turns by the mouse only on a frame with mouse counts. Any other frame takes the
  pad's branch, where the driver's free aim in a car adds the frame's time to an idle count that only the stick or a
  shot resets, never the mouse, and from 5 s of it pulls the aim back round to the car. At 25 fps an ordinary mouse
  turn gives every frame counts; at high frame rates many frames have none. Separately, `Process_AimWeapon` and
  `Process_M16_1stPerson` ease the stick's turn for the frame (speed times time step), so each frame's turn is partly
  the previous frames' and uneven frames turn unevenly.
- **Fix:** a frame without mouse counts in the 40 ms of the game clock the mouse last moved in (PC's 25 fps frame) is
  the mouse's too. The stick's speeds are eased a time step and the frame turns by them times its time step. At 25 fps
  nothing changes.
- **Where:** `CCam::Process_AimWeapon`, `CCam::Process_M16_1stPerson`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5449](https://github.com/Almamu/sa_modern/pull/5449) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook; a drive-by at 20 m/s with a 150 counts/s mouse turn, the
  camera's yaw rate PC / fix: 47.0 / 47.0 deg/s at 25, 60 and 140 fps, 26.6 / 47.7 at 225, 11.2 / 45.9 at 300, 0 / 46.8
  uncapped, 35.4 / 47.7 and 13.8 / 47.9 with uneven frames at ~215 and ~280 fps. Pad turning with uneven frames at
  ~215 / ~280 fps, the angle's RMS distance from a smooth path, PC / fix: aiming 0.029 / 0.001 and 0.028 / 0.001
  degrees, sniper 0.019 / 0.000 and 0.016 / 0.001, drive-by 0.031 / 0.001 and 0.026 / 0.001 (0.002-0.003 with even
  frames either way).
- **Frame-rate related:** yes.

### The cinematic camera's helicopter and lamp-post shots cut short at high frame rates

- **Symptom:** with the cinematic camera on, the helicopter chase shot gives up on the car and the lamp-post ("birdy")
  shot ends as soon as anything comes between the camera and the car: a pole or a building's corner for a tenth of a
  second at 300 fps, a few milliseconds uncapped.
- **Cause:** `Process_DW_HeliChaseCam`, `Process_DW_BirdyCam` and the plane cameras count their calls with the view
  blocked (the heli 60 before it gives the car up, then 30 before the shot ends, and 100 of a slowed swing past a
  building; the birdy 30; the plane cameras 100), and the cinematic camera calls them twice a frame. The cam man's
  count was already fixed the same way ([#5209](https://github.com/Almamu/sa_modern/pull/5209)).
- **Fix:** each count goes by the time step, one a call at 25 fps, so the times are 25 fps's at every rate. At 25 fps
  nothing changes.
- **Where:** `CCam::Process_DW_HeliChaseCam`, `Process_DW_BirdyCam`, `Process_DW_PlaneSpotterCam`,
  `Process_DW_PlaneCam1/2/3`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5451](https://github.com/Almamu/sa_modern/pull/5451) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, CJ's car on the autopilot through Grove Street with the
  cinematic camera forced, 360 s a rate. Blocked time before the heli chase gives the car up, PC / fix: 1,240 / 1,230 ms
  at 25 fps, 517 / 1,205 at 60, 196 / 1,125 at 140, 103 / 1,201 at 300, 17 / 1,200 uncapped; the shot then ends after
  600 / 610, 250 / 608, 107 / 602, 50 / 601 and 8 / 600 ms. The birdy gives up after 640 / 613, 200 / 608, 114 / 548,
  53 / 602 and 10 / 555 ms. The plane cameras were checked by reading.
- **Frame-rate related:** yes.

### The idle camera drops the ped it's watching at once at high frame rates

- **Symptom:** when CJ is left idle and the idle camera turns to a passing ped or car, anything that comes between them
  for a moment (a lamp post, a parked car) makes it zoom out and turn back to CJ: after 280 ms at 25 fps, 117 ms at
  60, 23 ms at 300, at once uncapped.
- **Cause:** `CIdleCam::IsTargetValid` counts the calls that find the target out of sight (over 10: zoom out; 14: stop
  following; over 14: back to CJ), and it is called two or three times a frame.
- **Fix:** the count goes by the time step, one a call at 25 fps, so the times are 25 fps's at every rate. At 25 fps
  nothing changes.
- **Where:** `CIdleCam::IsTargetValid`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5454](https://github.com/Almamu/sa_modern/pull/5454) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, the idle camera on a ped 20 m away that is then hidden under
  the ground; time to turn back to CJ, PC / fix: 280 / 280 ms at 25 fps, 117 / 284 at 60, 50 / 279 at 140, 31 / 281
  at 225, 23 / 280 at 300, 1 / 280 uncapped, 35 / 280 and 28 / 281 with uneven frames at ~215 and ~280 fps. The zoom
  out: 200 ms at every rate with the fix (PC 84 at 60 fps, 17 at 300, 1 uncapped).
- **Frame-rate related:** yes.

---

[← Back to Fixes](Fixes)
