[← Back to Fixes](Fixes)

## Timing and frame rate: vehicles

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

Timing and frame rate fixes are on five pages; the others are: [CJ and peds](Fixes-Timing-CJ-and-peds), [camera and cutscenes](Fixes-Timing-Camera-and-cutscenes), [effects and sound](Fixes-Timing-Effects-and-sound), [game clock, scripts and minigames](Fixes-Timing-Clock-and-minigames).

**Contents (14 entries)**

- [Open car doors don't swing shut at high frame rates](#open-car-doors-dont-swing-shut-at-high-frame-rates)
- [Off the throttle, a bike or car brakes at high frame rates](#off-the-throttle-a-bike-or-car-brakes-at-high-frame-rates)
- [Cars float round slowly in the air at high frame rates](#cars-float-round-slowly-in-the-air-at-high-frame-rates)
- [Cars sink at once at high frame rates](#cars-sink-at-once-at-high-frame-rates)
- [Cars go under sooner and sink faster at high frame rates](#cars-go-under-sooner-and-sink-faster-at-high-frame-rates)
- [Cars set spinning by a mission spin slower at high frame rates](#cars-set-spinning-by-a-mission-spin-slower-at-high-frame-rates)
- [The Ballas' backup van in "End of the Line" spins like a top at high frame rates](#the-ballas-backup-van-in-end-of-the-line-spins-like-a-top-at-high-frame-rates)
- [A stopped bike sways at high frame rates](#a-stopped-bike-sways-at-high-frame-rates)
- [Random traffic gets ahead of its speed while speeding up at high frame rates](#random-traffic-gets-ahead-of-its-speed-while-speeding-up-at-high-frame-rates)
- [Random traffic's front wheels stay straight in corners at high frame rates](#random-traffics-front-wheels-stay-straight-in-corners-at-high-frame-rates)
- [Loose bumpers and bonnets swing far too much at high frame rates](#loose-bumpers-and-bonnets-swing-far-too-much-at-high-frame-rates)
- [Forklift forks, the Dumper's bed and other moving parts are slow or stuck at high frame rates](#forklift-forks-the-dumpers-bed-and-other-moving-parts-are-slow-or-stuck-at-high-frame-rates)
- [Traffic's wheels spin too fast at high frame rates](#traffics-wheels-spin-too-fast-at-high-frame-rates)
- [Peds and cars change models faster at high frame rates](#peds-and-cars-change-models-faster-at-high-frame-rates)

---

### Open car doors don't swing shut at high frame rates

- **Symptom:** at high frame rates (for example 100 fps), an open car door doesn't swing shut when the car turns; it
  bounces off its frame and stays open.
- **Cause:** `CDoor::Process` keeps the door's turn speed in radians per frame, damps it by a fixed factor each frame
  and latches the door only when it shuts faster than 0.1 radians a frame, while the push it gets goes with the time
  step. At 100 fps the damping is 4 times stronger per second, and a door has to shut 4 times faster to latch.
- **Fix:** the turn speed counts radians per 2.0 of time step (1/25 s); the damping, the angle's step, the
  start-to-move threshold and the bonnet's drag are scaled by the frame's share of that. At 25 fps nothing changes.
- **Where:** `CDoor::Process` (`src/Game/Vehicles/door.cpp`), `CAutomobile::ProcessSwingingDoor`
  (`src/Game/Vehicles/Automobile.cpp`).
- **PR / issue:** [#4852](https://github.com/Almamu/sa_modern/pull/4852) /
  [#4850](https://github.com/Almamu/sa_modern/issues/4850).
- **Verified:** a test scene turning an Infernus with a door half open, at forced time steps: before, at 1.0 rad/s the
  door latches in 0.40 s at 25 fps and never at 60 or 100 fps; after, 0.40 s at every rate. The Windows build under
  wine and the Linux port gave identical logs.
- **Frame-rate related:** yes.

### Off the throttle, a bike or car brakes at high frame rates

- **Symptom:** with the frame limiter off, letting off the gas slows a bike (or car) far harder than at 30 fps, and
  sometimes as hard as braking. An NRG-500 coasting from 42 m/s stops in 3 s at 140 fps, and is still doing 4 m/s
  after 10 s at 30 fps.
- **Cause:** off the gas and the brake, `CVehicle::ProcessBikeWheel` and `ProcessWheel` cap each wheel's forward stop
  speed at a rolling friction (`m_fWheelFriction` over the mass) once a frame, with no time step. The brakes and the
  tyres' grip both scale with the time step. So the rolling friction grows with the frame rate: an NRG-500 loses
  2.25 m/s² to it at 25 fps, 5.4 at 60 and 27 at 300. On a frame shorter than about 1.2 ms the friction is more than
  that step's grip on tarmac, so the wheel is taken as locked and slows by all its grip. Uncapped frames vary in
  length, which is why it happens only sometimes.
- **Fix:** that friction is scaled by the time step, as it is at 25 fps (2.0 of time step, the same reference as the
  rain and door fixes). At 25 fps nothing changes.
- **Where:** `CVehicle::ProcessWheel`, `CVehicle::ProcessBikeWheel`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#4963](https://github.com/Almamu/sa_modern/pull/4963) /
  [#4952](https://github.com/Almamu/sa_modern/issues/4952).
- **Verified:** a test scene drove an NRG-500 on the LS airport runway with scripted throttle (6 s on, then off) at
  forced time steps. In both the Linux port and PC's exe under wine, the mean deceleration over the 2 s after release
  was 5.4 m/s² at 30 fps, 7.7 at 60, 14.2 at 140, 15.5 at 300 and 20.8 at 1000 (port, wheels locked). With the fix, the
  25 fps run is identical to PC's code at 25 fps (5.0 m/s² over the 2 s), and the 300 fps and uncapped runs follow
  it to within 0.1 m/s².
- **Frame-rate related:** yes.

### Cars float round slowly in the air at high frame rates

- **Symptom:** with the frame limiter off, a car that leaves the ground hardly rotates ("moon physics"): flips and the
  driving school's 360 can't be done, and spins and handbrake turns die off faster.
- **Cause:** `CPhysical::ApplyAirResistance` damps a vehicle's turn speed by 0.99 every frame instead of every unit of
  game time: 26% of a spin lost per second at 30 fps, 95% at 300 fps, almost all of it at once uncapped.
- **Fix:** the damping is 0.99 per 30 fps frame, scaled to the frame's length. At 30 fps nothing changes.
- **Where:** `CPhysical::ApplyAirResistance`, `src/Game/Core/Physical.cpp`.
- **PR / issue:** [#4965](https://github.com/Almamu/sa_modern/pull/4965) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook lifts an Infernus 60 m up and sets it spinning at 2.5 rad/s, headless Linux port. Angle
  turned in 2 s: PC 219 / 168 / 96 / 48 / 13 degrees at 30 / 60 / 140 / 300 fps / uncapped; with the fix 215-219
  degrees at every rate.
- **Frame-rate related:** yes.

### Cars sink at once at high frame rates

- **Symptom:** with the frame limiter off, a car driven or dropped into water goes straight down; at 25-30 fps it
  floats for 15-20 s first.
- **Cause:** `CAutomobile::ProcessBuoyancy` takes a little off a drowning car's buoyancy every frame, not every unit
  of game time, until it's under the car's weight, so the faster the frame rate, the sooner the car sinks.
- **Fix:** the loss is 25 fps's per frame, scaled to the frame's length. At 25 fps nothing changes.
- **Where:** `CAutomobile::ProcessBuoyancy`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#4998](https://github.com/Almamu/sa_modern/pull/4998) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook drops an Infernus into the sea off Santa Maria Beach, headless Linux port. 3 m under
  after: PC 21.9 / 17.6 / 2.6 / 0.1 / 0.0 s at 25 / 30 / 140 / 300 fps / uncapped; with the fix 18.8-21.9 s at every
  rate. Once under, the fixed car still sank faster at high rates (about 1.4 m/s against 0.75): fixed by the next entry.
- **Frame-rate related:** yes.

### Cars go under sooner and sink faster at high frame rates

- **Symptom:** with the frame limiter off, a car in the water floats lower, goes under a few seconds sooner and, once
  under, sinks almost twice as fast as at 25 fps (with the fix above in).
- **Cause:** `CAutomobile::ProcessBuoyancy` damps the car's speed with the water's drag (per unit of game time) after
  the frame's gravity is in it and before the buoyancy is added. Over a long frame the drag takes a share of that
  frame's gravity off, about a tenth at 25 fps, less the faster the frame rate, so at high rates the car is heavier
  in the water.
- **Fix:** after the drag, the vertical speed is moved to where 25 fps's frames (gravity, drag, buoyancy) would take
  it over the frame's length. At 25 fps the correction is 0.
- **Where:** `CAutomobile::ProcessBuoyancy`, `src/Game/Vehicles/Automobile.cpp` (cars, quad bikes, planes,
  helicopters).
- **PR / issue:** [#5139](https://github.com/Almamu/sa_modern/pull/5139) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook drops an Infernus into the sea off Santa Maria Beach, headless Linux port. 3 m under
  after: PC 21.9 / 21.2 / 18.6 / 18.2 / 17.9 s at 25 / 30 / 140 / 300 fps / uncapped, sinking once under at 0.77 /
  0.89 / 1.35 / 1.42 / 1.47 m/s; with the fix 21.9 s and 0.76-0.77 m/s at every rate, the whole 40 s track within
  0.06 m of 25 fps's. Bikes add the buoyancy before the drag and float the same at every rate; a Dinghy bobs the same
  at 25 fps and uncapped.
- **Frame-rate related:** yes.

### Cars set spinning by a mission spin slower at high frame rates

- **Symptom:** cars a mission sends tumbling as it lets them go of their recorded paths (DRUGS1, DRUGS4, DESERT9,
  FINALEC) spin less the higher the frame rate: a sixth of 25 fps's spin at 140 fps, almost none uncapped.
- **Cause:** the script command `SET_CAR_ROTATION_VELOCITY` scales the rotation speed it sets by the frame's time
  step, but every use in main.scm sets it once: 2.0 times the asked speed at 25 fps, 0.35 at 140, 0.15 at 300.
- **Fix:** it scales by 2.0, PC's 25 fps time step, at every rate; at 25 fps nothing changes.
- **Where:** `CRunningScript::ProcessCommands2000To2099`, `src/Game/Control/script11.cpp`.
- **PR / issue:** [#5140](https://github.com/Almamu/sa_modern/pull/5140) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook runs the real handler on an Infernus lifted into the air, asking 3 rad/s of yaw,
  headless Linux port: PC sets 2.0 / 1.70 / 0.35 / 0.15 / 0.03 times that at 25 / 30 / 140 / 300 fps / uncapped
  (6.5 / 5.5 / 1.04 / 0.43 / 0.08 rad/s turned), the fix 2.0 times at every rate (5.8-6.5 rad/s turned).
- **Frame-rate related:** yes.

### The Ballas' backup van in "End of the Line" spins like a top at high frame rates

**Symptom:** in LA1FIN2's street fight, the Ballas' backup van that the script flips over when you shoot it tumbles harder the higher the frame rate, up to about 14 turns at 300 fps. **Cause:** the script calls `ADD_TO_CAR_ROTATION_VELOCITY` every frame for 800 ms, and PC adds the spin once a frame with no time step (main.scm's only use of the command). **Fix (`GTA_FIXES`, #5147):** the handler adds the spin per time step, 25 fps's a frame (`SCRIPT_CAR_SPIN_PER_TIME_STEP`). **Checked:** headless stand-in with the mission's van: peak spin 4.9 / 14.7 / 37.8 / 78.9 rad/s at 25 / 60 / 140 / 300 fps before, 4.3-4.9 at every rate after; 25 fps unchanged.

### A stopped bike sways at high frame rates

- **Symptom:** CJ sits on a stopped bike and it rocks from side to side, and the rider's lean swings with it. This
  happens to a BMX or mountain bike standing still, or to any bike once it has rolled to a stop after a ride. It
  starts somewhere between 200 and 300 fps: at 300 fps the body rolls 2.4 degrees and the drawn lean swings 36 degrees;
  uncapped, 4.6 and 51.
- **Cause:** `CBike::ProcessControl` zeroes the move speed (and yaw speed) of a bike with no gas that is slower than
  `fStoppedSpeed`, once a frame, and leaves its roll and pitch speeds. Between two stops the springs, the rider's
  stabiliser and the tyres keep turning the bike while it can't move. At 25 fps a roll dies down at once, but the more
  stops a second, the less damping there is, and past about 200 fps the roll grows instead.
- **Fix:** the stop comes only on a frame that starts a new 40 ms of the game clock (PC's 25 fps frame,
  `BIKE_STOP_INTERVAL_MS`), so the forces between two stops are those of one 25 fps frame. At 25 fps nothing changes.
- **Where:** `CBike::ProcessControl`, `src/Game/Vehicles/Bike.cpp`.
- **PR / issue:** [#5176](https://github.com/Almamu/sa_modern/pull/5176) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, exact 1000/R ms frames, CJ warped onto the bike on the
  airport's runway with no input:
  - BMX standing, roll / lean swing over 8-12 s: PC 0.000 / 0.0 degrees at 25-140 fps, 2.386 / 35.6 at 300,
    4.607 / 50.8 uncapped. The fix: 0.000 / 0.0 at every rate.
  - The mountain bike is the same (2.373 / 39.1 at 300 fps, 3.554 / 48.9 uncapped; 0 with the fix).
  - NRG-500, 1.5 s of throttle and then nothing: PC sways 2.13 / 27.7 at 300 fps and 3.17 / 35.5 uncapped once
    stopped, and stops 0.7 s and 15 m early. The fix: 0, and it stops at 25 fps's 8.9 s and 98 m at every rate.
  - The aarch64 build (under qemu-user) gives the same numbers, so arm64's maths isn't the cause.
- **Frame-rate related:** yes.

### Random traffic gets ahead of its speed while speeding up at high frame rates

- **Symptom:** random cars that are speeding up or slowing down (pulling away from lights, slowing for traffic) cover
  more ground the higher the frame rate. Pulling away from a stop, they go 5% further at 300 fps than at 25 fps and
  8-9% further uncapped. Physics AI cars (police, mission cars) aren't affected (see #5152 below for their speed).
- **Cause:** most random traffic drives "on rails". `CAutoPilot::ModifySpeed` works out `TimeToLeaveLink` again, in
  whole milliseconds, every frame such a car's speed changes. It truncates the exact time, and each truncation puts
  the car up to a millisecond of its link further on.
- **Fix:** the time is rounded to the nearest millisecond. It's truncated as PC does only on a frame that starts a new
  40 ms of the game clock, so at 25 fps nothing changes and other rates keep 25 fps's share.
- **Where:** `CAutoPilot::ModifySpeed`, `src/Game/Control/autopilot.cpp`.
- **PR / issue:** [#5204](https://github.com/Almamu/sa_modern/pull/5204) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. An on-rails Admiral on the same path at every rate, speeding up
  from 2 to 20. Ground covered divided by what its `ActualSpeed` gives, at 25 / 60 / 120 / 300 fps / uncapped:
  - PC: 1.160 / 1.184 / 1.205 / 1.216 / 1.25-1.27.
  - The fix: 1.160 / 1.164 / 1.164 / 1.160 / 1.145.
  - At a steady speed and when braking, there's no difference.
  - Physics AI cars on main were measured the same at every rate: a scripted drive, braking, lights, a police
    chase and cornering. Under PC's code they sped up 25-30% faster at 300 fps; that was the engine inertia fixed by
    [#5152](https://github.com/Almamu/sa_modern/pull/5152).
- **Frame-rate related:** yes.

### Random traffic's front wheels stay straight in corners at high frame rates

- **Symptom:** at high frame rates, random cars turn corners with their front wheels (a bike's fork) almost straight.
- **Cause:** `CCarCtrl::DragCarToPoint` draws an on-rails car's steering from its heading's change over the frame
  (times -10). The shorter the frame, the smaller the change.
- **Fix:** the change is scaled to one of PC's 25 fps frames, by the game clock's milliseconds that moved the car. A
  frame in which the clock didn't move keeps the last steering. At 25 fps nothing changes.
- **Where:** `CCarCtrl::DragCarToPoint`, `src/Game/Control/carctrl.cpp`.
- **PR / issue:** [#5201](https://github.com/Almamu/sa_modern/pull/5201) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. An on-rails Admiral on the same path through a right turn,
  mean steering in the corner at 25 / 60 / 120 / 300 fps / uncapped:
  - PC: 0.39 / 0.23 / 0.11 / 0.05 / 0.01.
  - The fix: 0.37-0.39 at every rate.
- **Frame-rate related:** yes.

### Loose bumpers and bonnets swing far too much at high frame rates

- **Symptom:** at high frame rates a loose bumper (or bonnet, boot) swings far more than at 25 fps, worst on a car
  bouncing on its hydraulics: at 300 fps the bumper swung 6 times as far, uncapped all the way round.
- **Cause:** `CBouncingPanel::ProcessPanel` pushes the panel by the change in its velocity since the last frame, but
  the new velocity (`CPhysical::GetSpeed`) turns about the centre of mass and the old one about the car's position. So
  each frame's push carries a velocity (the turn speed crossed with the centre of mass), added once a frame: the more
  frames, the more push. `CDoor::Process` does the same for a swinging bonnet.
- **Fix:** that term is added per time step, half of it a time step (all of it in a 25 fps frame,
  `SWING_COM_TERM_PER_TIME_STEP`). The push's cap (`BOUNCE_VEL_CHANGE_LIMIT`) stays a frame's. At 25 fps nothing
  changes.
- **Where:** `CBouncingPanel::ProcessPanel` and `CDoor::Process`, `src/Game/Vehicles/door.cpp`.
- **PR / issue:** [#5423](https://github.com/Almamu/sa_modern/pull/5423) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. A Savanna with hydraulics and a loose front bumper, the
  stick tilting it each second; the bumper's peak angle at 25 / 60 / 120 / 300 / 1000 fps / uncapped:
  - PC: 3.7° / 5.8 / 9.0 / 23 / 85 / 291.
  - The fix: 3.8-4.9° at every rate. With the horn's jumps: PC 8.5° / 9.2 / 9.8 / 16 / 52 / 173, the fix 8.5-9.1.
  - A swinging bonnet uncapped was fully open or shut 41% of the time (PC), 15% with the fix, 13% at 25 fps.
- **Frame-rate related:** yes.

### Forklift forks, the Dumper's bed and other moving parts are slow or stuck at high frame rates

- **Symptom:** at high frame rates the forklift's forks move up and down slowly, and from about 500 fps not at all.
  The same for the Dumper's bed, the Packer's and Andromada's ramps, the Dozer's blade, the cement truck's chute, the
  firela's ladder (lowering) and the Hydra's nozzles; the tow truck's hoist a little.
- **Cause:** the part's position is a whole number (`m_nSuspensionHydraulics`), and each frame its move (a speed times
  the time step) is truncated to a whole number. The shorter the frame, the more of the move is lost.
- **Fix:** each frame moves by PC's whole move in a 25 fps frame shared out over the time step, with the fraction of
  a count carried to the next frame (`CAutomobile::MovingPartStep`, the fraction kept in padding). At 25 fps the move
  is PC's to the count. The position isn't saved, so saves are unaffected.
- **Where:** `CAutomobile::UpdateMovingCollision`, `CAutomobile::TowTruckControl`, `CAutomobile::MovingPartStep`
  (`src/Game/Vehicles/Automobile.cpp`), `CPlane::ProcessControlInputs` (`src/Game/Vehicles/Planes.cpp`).
- **PR / issue:** [#5424](https://github.com/Almamu/sa_modern/pull/5424) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, the stick held; time to the top at 25 / 60 / 120 / 300 /
  1000 fps / uncapped:
  - forklift forks up, PC: 4.98 s / 5.20 / 5.20 / 8.33 / never / never; the fix 4.98-5.00 s at every rate;
  - the Dumper's bed (Packer, Dozer the same), PC: 4.98 s / 5.20 / 5.20 / 8.33 / never / never; the fix 4.98-5.00 s;
  - the firela's ladder down, PC: 2.86 s / 2.97 / 2.98 / 4.16 / never / never; the fix 2.85-2.86 s;
  - the Hydra's nozzles, PC: 3.98 s / 4.15 / 4.16 / 4.16 / 5.00 / never; the fix 3.98-4.00 s.
- **Frame-rate related:** yes.

### Traffic's wheels spin too fast at high frame rates

- **Symptom:** at high frame rates the wheels of random traffic spin far faster than the cars move.
- **Cause:** for an on-rails car (most random traffic), `CAutomobile::ProcessAI` adds the wheels' turn a time step
  once a frame, on top of their turn with the time step. So the wheels turn 1 + fps / 50 times as fast as the car
  rolls. An on-rails BMX does the same in `CBmx::ProcessAI`.
- **Fix:** that turn is added half a time step's worth a time step (all of it in a 25 fps frame). At 25 fps nothing
  changes, so traffic keeps PC's 25 fps look (1.5 times the rolling speed).
- **Where:** `CAutomobile::ProcessAI` (`src/Game/Vehicles/Automobile.cpp`), `CBmx::ProcessAI`
  (`src/Game/Vehicles/Bmx.cpp`).
- **PR / issue:** [#5425](https://github.com/Almamu/sa_modern/pull/5425) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. An on-rails Savanna cruising on the Strip, its wheels' spin
  over what its speed gives, at 25 / 60 / 120 / 300 / 1000 fps / uncapped:
  - PC: 1.50 / 2.20 / 3.40 / 7.00 / 21.0 / 50.1.
  - The fix: 1.50 at every rate. Physics AI cars' wheels were the same at every rate already.
- **Frame-rate related:** yes.

---

### Peds and cars change models faster at high frame rates

- **Symptom:** the street's ped and car models (the zone's peds, the gang members, the cars) change faster as the frame
  rate goes up, about 5 times as often at 144 fps as at 30, with 2-3 times the ped and vehicle model reads and more
  vehicle models thrown out.
- **Cause:** `CStreaming` counts its timers in frames: a new zone ped every 300 frames and gang members every 550
  (`StreamZoneModels`), a new car every 350 (`StreamVehiclesAndPeds`), a check for too few cars every 64th frame
  (`StreamVehiclesAndPeds_Always`) and the boats check every 128th (`Update`).
- **Fix:** they count 40 ms steps of the game clock, PC's frame at its 25 fps, as the other frame-rate fixes do; the
  boats check keeps its place (frame 106 of 128). At 25 fps nothing changes; 30 fps gets 25 fps's counts, as PC's own
  limiter (25 fps on average) did.
- **Where:** `CStreaming::Update`, `StreamZoneModels`, `StreamVehiclesAndPeds`, `StreamVehiclesAndPeds_Always`
  (`src/Game/Renderer/streaming.cpp`).
- **PR / issue:** [#5724](https://github.com/Almamu/sa_modern/pull/5724) /
  [#5709](https://github.com/Almamu/sa_modern/issues/5709).
- **Verified:** Linux x86-64 port, headless, with a streaming trace: CJ standing at Pershing Square for 3 minutes and a
  5.4 km drive, at 25 / 30 / 60 / 144 fps. Car loads a minute in the street: PC 4.3 / 5.0 / 10.0 / 24.3, the fix 4.3
  at every rate; gang rotations 2.7 / 3.3 / 6.7 / 15.3, now 2.7. In the drive at 144 fps, ped and vehicle reads fell
  from 8.2 to 3.6 MB a minute (3.6 at 25 fps) and vehicle models evicted from 22 to 2.7 a minute.

  ![timers, street](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5709/5709-timers-street.png)
- **Frame-rate related:** yes.

---

[← Back to Fixes](Fixes)
