[← Back to Fixes](Fixes)

## Timing and frame rate: CJ and peds

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

Timing and frame rate fixes are on five pages; the others are: [vehicles](Fixes-Timing-Vehicles), [camera and cutscenes](Fixes-Timing-Camera-and-cutscenes), [effects and sound](Fixes-Timing-Effects-and-sound), [game clock, scripts and minigames](Fixes-Timing-Clock-and-minigames).

**Contents (9 entries)**

- [CJ shoves parked cars along at high frame rates](#cj-shoves-parked-cars-along-at-high-frame-rates)
- [CJ swims slower and slower as the frame rate goes up](#cj-swims-slower-and-slower-as-the-frame-rate-goes-up)
- [A sprint tap is worth less at high frame rates](#a-sprint-tap-is-worth-less-at-high-frame-rates)
- [CJ floats up slower and slower after a dive at high frame rates](#cj-floats-up-slower-and-slower-after-a-dive-at-high-frame-rates)
- [CJ can't move while aiming at high frame rates](#cj-cant-move-while-aiming-at-high-frame-rates)
- [The spray can, extinguisher and flamethrower run dry in a second at high frame rates](#the-spray-can-extinguisher-and-flamethrower-run-dry-in-a-second-at-high-frame-rates)
- [The parachute comes down slower at high frame rates](#the-parachute-comes-down-slower-at-high-frame-rates)
- [CJ dies climbing out of a drop at high frame rates](#cj-dies-climbing-out-of-a-drop-at-high-frame-rates)
- [Highjack's intro: CJ turns round and walks to the camera at 30 fps](#highjacks-intro-cj-turns-round-and-walks-to-the-camera-at-30-fps)

---

### CJ shoves parked cars along at high frame rates

- **Symptom:** with the frame limiter off, CJ running into a parked car pushes it away at nearly his own speed: a
  parked Infernus moves 2.4 m/s at 140 fps and 4.9 m/s uncapped, where at PC's 30 fps it creeps along at 0.27 m/s.
- **Cause:** a standing ped gets its walking speed back from its animation every frame, so it hits the car again
  every frame, and `CPhysical::ApplyCollision` gives the car an inelastic collision's speed for each hit. At 30 fps
  the tyres take that speed off again by the next frame. At high frame rates there are more hits and less tyre grip
  per frame, so the leftover speed adds up.
- **Fix:** above about 33 fps, a standing ped's hit gives the car (or object) no more speed than the same hit would
  give it from rest, which is what every 30 fps hit gives it. CJ's own response, falls and impacts, and peds pushing
  peds are unchanged; at 30 fps and below nothing changes.
- **Where:** `CPhysical::ApplyCollision` and `CPhysical::ApplySoftCollision` (`PedPushSpeed`),
  `src/Game/Core/Physical.cpp`.
- **PR / issue:** [#4959](https://github.com/Almamu/sa_modern/pull/4959) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook with the pad's stick held forward, CJ running into the side of a parked Infernus at
  Grove Street for 10 s, headless Linux port. Fastest second of the car: PC 0.27 / 0.63 / 2.4 / 3.6 / 4.9 m/s at
  30 / 60 / 140 / 300 fps / uncapped; with the fix 0.27 / 0.26 / 0.26 / 0.38 / 0.56 m/s. Sprinting: PC 5.9 m/s
  uncapped, fixed 0.54. Walking, and a heavy Patriot, are the same at every rate either way.
- **Frame-rate related:** yes.

### CJ swims slower and slower as the frame rate goes up

- **Symptom:** with the frame limiter off, CJ swims at a fraction of his normal speed: half at 60 fps, a ninth at
  300 fps, almost not at all uncapped. Underwater he can hardly dive: the water's lift beats his stroke.
- **Cause:** `CTaskSimpleSwim::ProcessSwimmingResistance` takes how far the swimming animation moved CJ this frame as
  his speed, without dividing by the frame's time step as the walking code does. The shorter each frame, the shorter
  the move, the slower the swim.
- **Fix:** the move is turned into the speed PC gives it at its 30 fps (times (50/30) / the time step), on the
  surface, diving and underwater; other peds' swimming too. At 30 fps nothing changes.
- **Where:** `CTaskSimpleSwim::ProcessSwimmingResistance`, `src/Game/Task/TaskPlayer.cpp`.
- **PR / issue:** [#4964](https://github.com/Almamu/sa_modern/pull/4964) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook, CJ in the sea off Santa Maria Beach with the stick held forward, headless Linux port.
  Breaststroke: PC 3.85 / 1.93 / 0.84 / 0.43 / 0.17 m/s at 30 / 60 / 140 / 300 fps / uncapped; with the fix 3.84 m/s
  at every rate. Crawl (sprint tapped): PC 5.42 at 30 fps down to 0.24 uncapped; fixed 4.6-5.4.
- **Frame-rate related:** yes.

### A sprint tap is worth less at high frame rates

- **Symptom:** tapping the sprint button gives less at high frame rates: tapped 5 times a second, CJ's crawl swims
  4.6 m/s at 140 fps and above against 5.2 at 25 fps (pedalling and underwater sprinting go the same way).
- **Cause:** `CPlayerPed::ControlButtonSprint` adds the tap on the frame the button goes down and skips that frame's
  hold subtraction (0.7 a unit of game time), so a tap is worth one frame's subtraction more than the held button:
  1.4 at 25 fps, 0.1 at 300. At 140 fps and above the taps can't lift the sprint counter off the held floor.
- **Fix:** the tap also gets the difference from a 25 fps frame's subtraction, so a tap is worth what it is at 25 fps
  at every rate. At 25 fps nothing changes.
- **Where:** `CPlayerPed::ControlButtonSprint`, `src/Game/Peds/PlayerPed.cpp`.
- **PR / issue:** [#4992](https://github.com/Almamu/sa_modern/pull/4992) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook, CJ in the sea off Santa Maria Beach, stick forward and sprint tapped 5 times a second,
  headless Linux port. Sprint counter: PC 6.9 / 7.7 / 1.4 / 1.4 / 1.4 at 25 / 30 / 140 / 300 fps / uncapped, crawl
  5.17 / 5.34 / 4.59 / 4.61 / 4.60 m/s; with the fix 6.9-7.9 and 5.17-5.38 m/s at every rate.
- **Frame-rate related:** yes.

### CJ floats up slower and slower after a dive at high frame rates

- **Symptom:** with the frame limiter off, CJ stays under longer and longer after diving: 4.5 s at 25 fps, 10 s at
  300 fps, 35 s uncapped. Floating cars hardly bob.
- **Cause:** `cBuoyancy::CalcBuoyancyForce` drops the water's lift when the thing's rising momentum is over 4 times
  this frame's lift impulse, which is so much a frame's length. The shorter the frame, the lower the rising speed it
  allows: for CJ under water 3.5 m/s at 25 fps, 0.6 at 140, under 0.1 uncapped.
- **Fix:** the momentum is compared with 4 times a 25 fps frame's lift, so the limit is the same speed at every
  rate. At 25 fps nothing changes.
- **Where:** `cBuoyancy::CalcBuoyancyForce`, `src/Game/Vehicles/Floater.cpp`.
- **PR / issue:** [#4996](https://github.com/Almamu/sa_modern/pull/4996) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook, CJ diving in deep sea off Santa Maria Beach, headless Linux port. Rising speed after
  the dive: PC 0.83 / 0.84 / 0.55 / 0.24 / 0.04 m/s at 25 / 30 / 140 / 300 fps / uncapped, back up at 6.6 / 6.6 /
  7.1 / 12.0 / 36.8 s; with the fix 0.83-0.87 m/s and 6.4-6.6 s at every rate.
- **Frame-rate related:** yes.

### CJ can't move while aiming at high frame rates

- **Symptom:** with the frame limiter off, CJ (and other peds) can't walk while aiming a gun: from about 35 fps
  straight ahead, from about 70 fps diagonally.
- **Cause:** `CTaskSimpleUseGun::ControlGunMove` ramps the move command up by so much per unit of game time, but
  `SetMoveAnim` zeroes it again while it's under a minimum. Unless one frame's step reaches the minimum, the ramp
  starts from nothing every frame and the ped never moves.
- **Fix:** while the command is under the minimum it ramps by at least 25 fps's step, so it starts as at 25 fps; a
  stick pushed less than the minimum still doesn't move him. At 25 fps nothing changes.
- **Where:** `CTaskSimpleUseGun::ControlGunMove`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#4999](https://github.com/Almamu/sa_modern/pull/4999) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook, CJ aiming an M4 at Grove Street with the stick held, headless Linux port. Forward:
  PC 1.67 m/s at 25-34 fps, 0 at 37, 60, 140, 300 fps and uncapped; diagonal: PC 1.17 m/s up to 75 fps, 0 at 140
  and uncapped. With the fix 1.67 and 1.17 m/s at every rate.
- **Frame-rate related:** yes.

### The spray can, extinguisher and flamethrower run dry in a second at high frame rates

- **Symptom:** with the frame limiter off, the spray can and the extinguisher (and the flamethrower) empty almost at
  once: a picked-up spray can lasts 20 s at 25 fps, 4 s at 140 fps, 1 s uncapped. Their damage and tag painting a
  second go up with the frame rate too.
- **Cause:** `CWeapon::Fire` gives these three no firing timer, so they fire every frame they're held, each frame a
  shot (`CShotInfo`, which does the damage, paint and extinguishing) and a round of ammo.
- **Fix:** `CWeapon::FireAreaEffect` makes its shot, and `CWeapon::Fire` takes the round, only when one is due: the
  game clock in another 40 ms than the last shot's (`CWeapon::IsAreaEffectShotDue`, the last shot's time in
  `m_nTimer`): 25 a second at every rate, as at 25 fps. The spray's particles still follow the aim every frame. (#5000
  made the shot on a frame that starts a new 40 ms, but the player's use-gun task fires these weapons on its anim's
  loop, every frame at 25-30 fps but about 63 frames a second at 300 fps, so a player got 10-13 shots a second at
  140 fps and 4-5 uncapped: #5615.) Each extinguisher shot puts out the water for the whole 40 ms it stands for (`CShotInfo::Update`, #5604).
  PC's extinguishing was already the same at every rate, 2 of a fire's strength a second. Without this part (#5000
  alone) the extinguisher put out only `50 / fps` a second, so above about 500 fps fires never went out and Burning
  Desire couldn't be finished (#5603).
- **Where:** `CWeapon::FireAreaEffect`, `CWeapon::Fire`, `src/Game/Weapons/Weapon.cpp`; `CShotInfo::Update`,
  `src/Game/Weapons/ShotInfo.cpp`.
- **PR / issue:** [#5000](https://github.com/Almamu/sa_modern/pull/5000), [#5604](https://github.com/Almamu/sa_modern/pull/5604),
  [#5615](https://github.com/Almamu/sa_modern/pull/5615) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956), [#5603](https://github.com/Almamu/sa_modern/issues/5603).
- **Verified:** the scene hook, CJ spraying at Grove Street, headless Linux port. Rounds a second: PC 24.3 / 29.3 /
  120 / 234 / 500 at 25 / 30 / 140 / 300 fps / uncapped; with the fix 24.3-25.0 at every rate. A strength-3 script
  fire sprayed on the x86-64 port (Vulkan) goes out after about 2.1 s of spraying at both 30 fps and uncapped (~480 fps).
  With #5000 alone, at ~480 fps it was still burning after 30 s. Against the 1.0 exe (#5615): a test main.scm's
  script fires on the spray's line, CJ holding the fire key, the 1.0 exe under wine with its frame limiter (25 fps)
  and the x86-64 port: strength 3 / 2 / 1 went out in 1.3-1.6 / 0.9-1.0 / 0.4-0.5 s on 1.0, the same at 25-30 fps
  before, 2.7-3.5 / 2.0-2.7 / 0.9-1.4 s at 140 fps and 9-11.5 / 6 / 1.8-3.3 s uncapped before #5615, and
  1.4-1.5 / 0.9-1.0 / 0.3-0.5 s at every rate after.
  ![1.0 / BEFORE / AFTER](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5603/extinguisher-1.0-before-after.jpg)
- **Frame-rate related:** yes.

### The parachute comes down slower at high frame rates

- **Symptom:** under the canopy CJ comes down at 5.79 m/s at 25 fps, 5.33 at 60, 5.14 at 140 and 5.03 uncapped (the
  free fall 30.6 m/s against 30.0).
- **Cause:** the parachute script (PLCHUTE) sets CJ's speed with `SET_CHAR_VELOCITY` every frame. The scripts run
  before the world, so `CPhysical::ApplyGravity` then takes a frame's time step of gravity off that speed before he
  moves: 0.8 m/s at 25 fps, 0.14 at 140.
- **Fix:** a frame shorter than 25 fps's adds the rest of 25 fps's frame of gravity to the speed
  `SET_CHAR_VELOCITY` sets (`SCRIPT_CHAR_VELOCITY_GRAVITY_TIME_STEP`), so a set speed comes out as at 25 fps at every
  rate. As for planes' lift, but with 25 fps's frame, which the user asked for. 25 fps is unchanged.
- **Where:** `CRunningScript::ProcessCommands2100To2199`, `src/Game/Control/script11.cpp`.
- **PR / issue:** [#5551](https://github.com/Almamu/sa_modern/pull/5551) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956) (row 6).
- **Verified:** headless port, CJ dropped with a parachute from 700 m: the canopy's descent 5.79-5.80 m/s at 25, 30,
  60, 140, 300 fps and uncapped; the free fall 30.58-30.82 (the rest is the ped's air resistance, once a frame).
- **Frame-rate related:** yes.

### CJ dies climbing out of a drop at high frame rates

- **Symptom:** with the frame limiter off, CJ could die climbing round Grove Street's houses (the user's report: "from
  the house on the left to Sweet's house at the top"). He steps off a roof's edge, grabs the wall or the lower roof
  below, and loses 5 health on every frame of the climb until he's "Wasted". On Sweet's roof (112 run-ups) it never
  happened at 25-60 fps; at 144 fps it cost up to 59 health, and from 300 fps it killed him in 6-13 of the 112.
- **Cause:** `CPed::ProcessEntityCollision` hurts a ped who lands with the fall anim on by 15 (5 health for CJ), once,
  because he's standing from then on. `CTaskSimpleClimb` clears his standing every frame, so while the fall anim blends
  out after an in-air grab (about a quarter of a second), every frame where his leg line touched the ground was
  another landing. The threshold is two frames of gravity (`0.016` a time step): 0.032 at 25 fps, which the climb's
  tiny speeds never reach, but 0.0008 at 1000 fps, with 40 times as many frames.
- **Fix:** a ped held by a climb (`GetTaskClimb()`) isn't landing, so the fall-anim hit doesn't count during one. The
  landing after the climb (a vault's drop) still does. 25, 30 and 60 fps are unchanged, try for try.
- **Where:** `CPed::ProcessEntityCollision`, `src/Game/Peds/Ped.cpp`.
- **PR / issue:** [#5662](https://github.com/Almamu/sa_modern/pull/5662) /
  [#5661](https://github.com/Almamu/sa_modern/issues/5661) ([#4956](https://github.com/Almamu/sa_modern/issues/4956)).
- **Verified:** headless x86-64 Linux port: every climbable edge round Grove Street from the ground and the roofs
  (4,668 tries at 30-1000 fps, 4,290 at the houses with frames of uneven length), and 112 run-ups on Sweet's roof at
  25, 30, 60, 144, 300 and 1000 fps and two uneven-frame sequences. After the fix, no try costs more than one 5 at any
  rate, and 30 fps is identical over all 4,290 tries. Videos at 300 and 1000 fps on Vulkan:
  [300 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5661/sweet-roof-300fps.mp4),
  [1000 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5661/sweet-roof-1000fps.mp4).
  ![30 fps / BEFORE 300 fps / AFTER 300 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5661/sweet-roof-300fps-frames.jpg)
- **Frame-rate related:** yes.


### Highjack's intro: CJ turns round and walks to the camera at 30 fps

- **Symptom:** in Highjack's intro, after the cutscene, CJ walks up to Cesar, turns round and walks slowly towards the
  camera with Cesar after him until the dialogue ends. At a frame limit of 30 only.
- **Cause:** the scripted cut (desert2.sc) sends Cesar to 3 m in front of CJ and CJ to 5 m in front of Cesar
  (`TASK_GOTO_CHAR_OFFSET`). The seek task refreshes its target once a second and ends only if the ped is within 1 m of
  the point when his go-to ends. `CPed::CalculateNewVelocity` turns a ped once a frame, halving a small turn (and its
  rate multiplier) a frame and choosing that or a full step by frames, so Cesar's turn as CJ arrives was 6.7 degrees
  in a frame at 30 fps against 3.8 at 25. The point swung 1.07 m from CJ (0.88-0.95 at 25 fps), CJ went for the new
  point behind him, and each chased the other's point.
- **Fix:** a ped that isn't a player turns in PC's 25 fps steps (2.0 of time step), the first on the frame the turn
  starts; a frame between two shows the step under way. A 25 fps frame is PC's turn; players keep PC's.
- **Where:** `CPed::CalculateNewVelocity` and `StepPedHeading`, `src/Game/Peds/Ped.cpp` (three new members in `Ped.h`).
- **PR / issue:** [#5714](https://github.com/Almamu/sa_modern/pull/5714) /
  [#5667](https://github.com/Almamu/sa_modern/issues/5667) ([#4956](https://github.com/Almamu/sa_modern/issues/4956)).
- **Verified:** headless x86-64 Linux port with the reporter's save, the mission started by main.scm's own trigger, the
  null renderer at exact frame limits: at 30 fps 0 of 8 runs fine before, 8 of 8 after; 25 fps unchanged (the same
  paths), 60 and 144 fine.
  ![BEFORE / AFTER at 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5667/paths-30fps.png)
- **Frame-rate related:** yes.

---

[← Back to Fixes](Fixes)
