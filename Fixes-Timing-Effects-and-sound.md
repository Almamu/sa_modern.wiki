[← Back to Fixes](Fixes)

## Timing and frame rate: effects and sound

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

Timing and frame rate fixes are on five pages; the others are: [vehicles](Fixes-Timing-Vehicles), [CJ and peds](Fixes-Timing-CJ-and-peds), [camera and cutscenes](Fixes-Timing-Camera-and-cutscenes), [game clock, scripts and minigames](Fixes-Timing-Clock-and-minigames).

**Contents (10 entries)**

- [Rain gets hazier at high frame rates](#rain-gets-hazier-at-high-frame-rates)
- [Sounds' pitch jumps with the frame limiter off](#sounds-pitch-jumps-with-the-frame-limiter-off)
- [Footsteps and other sounds go silent in the rain at high frame rates](#footsteps-and-other-sounds-go-silent-in-the-rain-at-high-frame-rates)
- [Virtual sounds never end at very high frame rates](#virtual-sounds-never-end-at-very-high-frame-rates)
- [The lock-on marker spins far too fast at high frame rates](#the-lock-on-marker-spins-far-too-fast-at-high-frame-rates)
- [Exhaust smoke thickens with the frame rate](#exhaust-smoke-thickens-with-the-frame-rate)
- [Tyre smoke, dust, sand and grass from wheels thicken with the frame rate](#tyre-smoke-dust-sand-and-grass-from-wheels-thicken-with-the-frame-rate)
- [Boats stop splashing at high frame rates; swimming wakes thicken](#boats-stop-splashing-at-high-frame-rates-swimming-wakes-thicken)
- [Plane and heli smoke, rocket trails and explosions' fuel jets thicken with the frame rate](#plane-and-heli-smoke-rocket-trails-and-explosions-fuel-jets-thicken-with-the-frame-rate)
- [The sun's lens flare flickers faster at high frame rates](#the-suns-lens-flare-flickers-faster-at-high-frame-rates)

---

### Rain gets hazier at high frame rates

- **Symptom:** rain looks much hazier and denser at high frame rates (at 90 fps far more than at 30).
- **Cause:** `CWeather::AddRain` adds one haze sprite and `Rain * 5` drops of 15 + `Rain * 2` splash particles every
  frame, while the particles age by game time. More frames per second means more particles alive at once.
- **Fix:** the particles are added once per 2.0 of time step (1/25 s, PC's default limiter rate), with the remainder
  carried to the next frame, so the limiter's look is kept at every frame rate.
- **Where:** `CWeather::AddRain`, `src/Game/Renderer/weather.cpp`.
- **PR / issue:** [#4833](https://github.com/Almamu/sa_modern/pull/4833) /
  [#4799](https://github.com/Almamu/sa_modern/issues/4799).
- **Verified:** x86-64 Linux build on a real GPU, Grove Street in rain at fixed frame rates (median frame brightness):
  with the fix 95.5-98.1 from 25 fps to uncapped; without it 101.0 at 25 fps rising to 132.3 at 90 fps.
- **Frame-rate related:** yes.

### Sounds' pitch jumps with the frame limiter off

- **Symptom:** with the frame limiter off, peds' voices and other moving sounds warble: their pitch jumps from frame
  to frame.
- **Cause:** `CAESound`'s Doppler speed is the change in distance from the camera between the last two frames divided
  by the change in the game clock's whole milliseconds. Frames 0-2 ms apart give a speed up to twice too high, or
  none, so the pitch jumps by up to 1.9 semitones a frame.
- **Fix:** the time is the frames' time steps added up, and the reference position is kept at least 40 ms (1/25 s)
  old. At 25 fps nothing changes.
- **Where:** `CAESound::SetPosition`, `src/Game/Audio/AESoundManager.cpp`.
- **PR / issue:** [#4935](https://github.com/Almamu/sa_modern/pull/4935) /
  [#4923](https://github.com/Almamu/sa_modern/issues/4923).
- **Verified:** a traced 100 s walk at about 160 fps: speech pitch steps (p90) went from 82.4 cents to 3.6 cents, and
  reversing jumps from 29.9% of steps to 0%. Checked on the audio output too, with a test tone.
- **Frame-rate related:** yes.

### Footsteps and other sounds go silent in the rain at high frame rates

- **Symptom:** in the rain with the frame limiter off, CJ's footsteps (and any other new sound) can go silent, mostly
  near cars.
- **Cause:** `CAEVehicleAudioEntity::ProcessRainOnVehicle` starts a raindrop sound for each vehicle every third frame:
  8 a second per car at 25 fps, 100 at 300 fps, hundreds uncapped. Each drop lasts about 0.45 s. With a few cars
  around, the drops take all 300 of the sound manager's virtual sounds, and `RequestNewSound` refuses every other
  sound.
- **Fix:** the count goes up once every 40 ms of the game clock (PC's frame at 25 fps). At 25 fps nothing changes.
- **Where:** `CAEVehicleAudioEntity::ProcessRainOnVehicle`, `src/Game/Audio/AEVehicleAudioEntity.cpp`.
- **PR / issue:** [#5440](https://github.com/Almamu/sa_modern/pull/5440) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux build with OpenAL Soft's null output, CJ running in the rain at fixed rates. At
  Grove Street with traffic, steps heard went from 26/27/27/13/2 of 27 at 25/60/140/300 fps/uncapped to 26-27 of 27 at
  every rate. On the Verdant Meadows airstrip, uncapped, they went from 2 of 27 to 27 of 27 (walking: 1 of 17 to 17 of
  17). The most virtual sounds in use stayed between 33 and 74 at every rate.
- **Frame-rate related:** yes.

### Virtual sounds never end at very high frame rates

- **Symptom:** at 1,000 fps and over, sounds that can't get a channel pile up until no new sound can start (seen with
  traffic in the rain: CJ's footsteps went silent).
- **Cause:** `CAESound::UpdatePlayTime` moves a virtual sound on by its pitch times the frame's whole milliseconds, and
  keeps only the whole milliseconds. With frames of 0 or 1 ms, a sound pitched below 1 never moves on, so it never ends.
  At 300 fps such a sound lasted 590 ms instead of 430.
- **Fix:** the fraction is kept for the next frame (in the structure's tail padding). At 25 fps the play time is ahead
  of PC's only by the fraction PC dropped, under 1 ms.
- **Where:** `CAESound::UpdatePlayTime` and `CAESound::NewVPSLentry`, `src/Game/Audio/AESoundManager.cpp`.
- **PR / issue:** [#5442](https://github.com/Almamu/sa_modern/pull/5442) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** same build, Grove Street in the rain with traffic and the raindrop fix on. Raindrops pitched below 1
  that played virtually lasted 509/486/587 ms/never at 25/140/300 fps/uncapped; with the fix, 506/446/432/431 ms.
  Uncapped, virtual sounds in use climbed from 85 to 253 in 10 s before the fix and stayed at 57-68 with it.
- **Frame-rate related:** yes.

### The lock-on marker spins far too fast at high frame rates

- **Symptom:** with a controller, the three red/green triangles drawn round a locked-on target turn faster the higher
  the frame rate: 71 degrees a second at 25 fps, 400 at 140, 857 at 300 and about 5,100 uncapped, where it only
  flickers. When the lock is let go, the marker shrinks away at once instead of over a few frames.
- **Cause:** `CWeaponEffects::Render` turns the marker by 0.05 rad each frame it is drawn. While it clears (400 ms),
  it turns 0.75 rad and shrinks by 0.9 each frame. There is no time step in any of the three.
- **Fix:** the turns are so much a time step (0.025 and 0.375) and the shrink is raised to the time step (the square
  root of 0.9 per step), from PC's values a frame at 25 fps. At 25 fps nothing changes.
- **Where:** `CWeaponEffects::Render`, `src/Game/Weapons/WeaponEffects.cpp`.
- **PR / issue:** [#5165](https://github.com/Almamu/sa_modern/pull/5165) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook. CJ locks on to an armed Ballas through the pad's target
  button. The marker's turn while locked:
  - PC: 71 / 86 / 172 / 400 / 857 / 5,111 degrees a second at 25 / 30 / 60 / 140 / 300 fps / uncapped.
  - The fix: 71-72 at every rate.
  - The clear's shrink at 200 ms, PC: x0.59 / x0.53 / x0.31 (its floor) at 25 / 30 / 60 fps and above.
  - The clear's shrink at 200 ms, the fix: x0.59 at every rate.
- **Frame-rate related:** yes.

### Exhaust smoke thickens with the frame rate

- **Symptom:** a vehicle's exhaust smoke gets denser the higher the frame rate. An idling PCJ-600 puts out 35
  particles a second at 25 fps, 183 at 120 and 487 at 300; uncapped, one idling bike fills the 1,000-particle pool every
  effect shares, so gunshots, sparks, blood and explosions near it get no particles.
- **Cause:** `CVehicle::AddExhaustParticles` tries a puff (two particles a pipe, by a chance that grows with the
  throttle) once a frame, with nothing going by time; its "one frame in two" test past 8 m counts frames too.
- **Fix:** the puff is tried as often as at PC's 25 fps, once every 40 ms of the game clock, and the frame test counts
  25 fps frames of the clock (`FxParticlesThisFrame`, `FX_FRAME_COUNTER` in `fx.h`). At 25 fps nothing changes.
- **Where:** `CVehicle::AddExhaustParticles`, `src/Game/Vehicles/Vehicle.cpp`; the helpers in `src/Game/Effects/fx.cpp`.
- **PR / issue:** [#5184](https://github.com/Almamu/sa_modern/pull/5184) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, exact 1000/R ms frames, exhaust particles a second at
  25 / 60 / 120 / 300 fps / uncapped:
  - PCJ-600 idling: PC 35 / 88 / 183 / 487 / 2,287; the fix 37-39 at every rate.
  - PCJ-600 at full throttle: PC 106 / 250 / 498 / 1,311 / 8,077; the fix 101-106.
  - Admiral idling: PC 16 / 50 / 93 / 225 / 1,382; the fix 17-21. At full throttle: PC 54 / 134 / 275 / 669 / 4,541;
    the fix 54-59.
- **Frame-rate related:** yes.

### Tyre smoke, dust, sand and grass from wheels thicken with the frame rate

- **Symptom:** a burnout's tyre smoke, a skid's smoke and the sand, dust, mud, grass and spray thrown up by wheels get
  denser the higher the frame rate. An Infernus burnout's tyre smoke is 50 particles a second at 25 fps and 240 at 120,
  where the burnout alone fills the shared particle pool.
- **Cause:** `CVehicle::AddSingleWheelParticles` and `Fx_c::AddWheelSpray`, `AddWheelSand`, `AddWheelDust`,
  `AddWheelGrass`, `AddWheelGravel` and `AddWheelMud` add particles once a frame for each wheel: one a frame, three a
  frame, or so many a metre of this frame's travel with at least one a frame. Their "one frame in two or four" thinning
  counts frames.
- **Fix:** each count is PC's for a 25 fps frame (and a 25 fps frame's travel), shared out by the game clock, and the
  thinning counts 25 fps frames of the clock. At 25 fps nothing changes.
- **Where:** `CVehicle::AddSingleWheelParticles`, `src/Game/Vehicles/Vehicle.cpp`; the wheel functions in
  `src/Game/Effects/fx.cpp`.
- **PR / issue:** [#5185](https://github.com/Almamu/sa_modern/pull/5185) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, particles a second at 25 / 60 / 120 / 300 fps / uncapped:
  - Infernus burnout, tyre smoke: PC 50 / 120 / 240 / 600 / 2,558; the fix 50 at 25-300 fps.
  - Infernus handbrake skid from 30 m/s: PC 50 / 104 / 202 / 501 / 3,013; the fix 47-49.
  - Sanchez on the beach, sand: PC 18 / 40 / 91 / 252 / 1,137; the fix 18-26. BF Injection burnout on sand: PC
    25 / 60 / 120 / 300 / 1,072; the fix 21-25.
  - Sanchez on farmland, dust: PC 15 / 34 / 54 / 152 / 489; the fix 10-12.
- **Frame-rate related:** yes.

### Boats stop splashing at high frame rates; swimming wakes thicken

- **Symptom:** a fast boat's bow splashes thin out above 60 fps and stop altogether from about 300 fps. Swimming CJ's
  wake, the crawl's stroke splashes, a wading ped's wake and splashes, a wet CJ's drips and the rain's splashes on cars
  get denser the higher the frame rate.
- **Cause:** `CVehicle::DoBoatSplashes` is given the buoyancy's push this frame (force times the time step) and only
  splashes above 0.15 of it, so at high rates the push a frame is too small; the splashes, when they come, are two a
  frame. The swimming, wading, standing and rain splashes are added once a frame (`CTaskSimpleSwim::ProcessEffects`,
  `cBuoyancy::AddSplashParticles`, `CPed::PreRenderAfterTest`, `CVehicle::AddWaterSplashParticles`).
- **Fix:** the boat's push is scaled to a 25 fps frame's, and every one of these comes as often as at PC's 25 fps,
  shared out by the game clock. At 25 fps nothing changes.
- **Where:** `src/Game/Vehicles/Vehicle.cpp`, `src/Game/Vehicles/Floater.cpp`, `src/Game/Task/TaskPlayer.cpp`,
  `src/Game/Peds/Ped.cpp`.
- **PR / issue:** [#5186](https://github.com/Almamu/sa_modern/pull/5186) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, particles a second at 25 / 60 / 120 / 300 fps / uncapped:
  - Speeder at 32 m/s: PC 48 / 82 / 64 / 0 / 0; the fix 47-48.
  - CJ swimming: PC 50 / 120 / 240 / 600 / 1,634; the fix 50. The crawl fills the particle pool from 120 fps in PC
    (968 alive); with the fix 322-348 alive at every rate, as at 25 fps.
- **Frame-rate related:** yes.

### Plane and heli smoke, rocket trails and explosions' fuel jets thicken with the frame rate

- **Symptom:** a burning heli's or plane's smoke, a plane's fire trail and damaged parts' smoke, the crop duster's spray,
  the stunt plane's smoke, a rocket's trail, a burning object's smoke and a car explosion's burning fuel jets get
  denser the higher the frame rate (the stunt plane's smoke: 25 particles a second at 25 fps, 120 at 120, 300 at 300).
- **Cause:** all are added once a frame (or every other frame) with nothing going by time: `CAutomobile::ProcessCarOnFireAndExplode`,
  `CPlane::ProcessControl`, `ProcessFlyingCarStuff` and `PreRender`, `CProjectileInfo::Update` (a particle a metre of
  this frame's flight, at least one), `CExplosion::Update` (a fuel burst along each jet every frame for 200 ms),
  `CObject::DoBurnEffect` and `FxEmitterBP_c::Render`'s smoke trails.
- **Fix:** each comes as often as at PC's 25 fps, shared out by the game clock. At 25 fps nothing changes. A burning
  car's fire and an engine's smoke already went by time and are unchanged.
- **Where:** `src/Game/Vehicles/Automobile.cpp`, `src/Game/Vehicles/Planes.cpp`, `src/Game/Weapons/ProjectileInfo.cpp`,
  `src/Game/Weapons/Explosion.cpp`, `src/Game/Objects/Object.cpp`, `src/Game/Effects/fxEmitter.cpp`.
- **PR / issue:** [#5187](https://github.com/Almamu/sa_modern/pull/5187) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless Linux port with the scene hook, at 25 / 60 / 120 / 300 fps / uncapped:
  - Stunt plane's smoke, particles a second: PC 25 / 60 / 120 / 300 / 1,417; the fix 25.
  - Burning Maverick's smoke: PC 12 / 30 / 60 / 150 / 739; the fix 12-13.
  - A rocket's trail: PC 3 / 6 / 11 / 28 / 244; the fix 2-3.
  - A car explosion's fuel bursts along a jet: PC 5 / - / 24 / 60 at 25 / 120 / 300 fps; the fix 5.
- **Frame-rate related:** yes.

### The sun's lens flare flickers faster at high frame rates

- **Symptom:** with the sun in view, its lens flare (the coloured rings across the screen) flickers every frame: 25
  times a second at 25 fps, 144 at 144 and about 1,500 uncapped, where it's a blur. Car headlights' flares do the same.
- **Cause:** `CCoronas::Render` multiplies a flare's brightness by a new random 0.7-1.0 every frame it draws it.
  `CWeather::Update` likewise multiplies `SunGlare` by a new random 0.783-1.0 every frame. Nothing PC draws reads
  `SunGlare`: `CVehicle::DoSunGlare` is never called, no model has a sun glare effect, and the water's highlight layer
  isn't drawn.
- **Fix:** both factors are drawn once every 40 ms of the game clock (PC's 25 fps frame) and kept between draws; the
  flare's per corona. At 25 fps nothing changes. Above 25 fps the game's random numbers are drawn from less often, so
  later draws in the frame don't follow PC's sequence (it was never the same across frame rates anyway).
- **Where:** `CCoronas::Render`, `src/Game/Renderer/Coronas.cpp`; `CWeather::Update`, `src/Game/Renderer/weather.cpp`.
- **PR / issue:** [#5699](https://github.com/Almamu/sa_modern/pull/5699) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux port with the scene hook, exact 1000/R ms frames, the sun over the sea at 18:00,
  10 s. New flare factors a second at 25 / 30 / 144 fps / uncapped:
  - PC: 25 / 30 / 144 / 1,523.
  - The fix: 25 at every rate.
  - The mean (0.85) and spread (0.087) are the same before and after; `SunGlare`'s the same way (24 a second, 0.89).
  - [Video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/4956/glare1-sun-flare-flicker-4x.mp4)
    (BEFORE / AFTER, 25 and 144 fps, 4x slower).
- **Frame-rate related:** yes.

---

[← Back to Fixes](Fixes)
