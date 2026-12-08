# Fixes of PC's own bugs

These are bugs the original PC game has itself: the original exe shows them too, or runs the same code that causes
them.

**Where they are on:** every sa_modern build has all of them: the Windows exes (x86 and x64, and the IDE projects'
Normal configuration), the Linux port and the macOS port. There's no switch to turn them off any more: the
`GTA_FIXES` conditionals went in [#5472](https://github.com/Almamu/sa_modern/pull/5472). The byte-matching build,
which keeps every bug of the original, is [gtasa-windows-matching](https://github.com/Almamu/gtasa-windows-matching),
sa_modern's upstream.

Fixes in the game's scripts and text data files aren't game code. They're kept in
[Almamu/sa_scm_sources](https://github.com/Almamu/sa_scm_sources) (main.scm and script.img) and
[Almamu/sa_data_files](https://github.com/Almamu/sa_data_files) (the .dat, .ide, .ipl and other text files), and each
release ships the fixed files ([Script fixes](#script-fixes-mainscm-and-scriptimg),
[Data fixes](#data-fixes-the-text-data-files)).

Port adaptations (code that makes a port behave like PC, not a bug of PC's) are on a separate page:
[[Port fixes|Port-fixes]]. A fix's record is its entry here, the comment at the code and its pull request.

Each entry gives the symptom, the cause in PC's code, what the fix does, where it is, the pull request (PR) and
issue, how it was checked, and whether it depends on the frame rate.

**Contents**

- [Crashes and hangs](#crashes-and-hangs)
- [Gameplay and AI](#gameplay-and-ai)
- [Camera](#camera)
- [Timing and frame rate](#timing-and-frame-rate)
- [Visuals](#visuals)
- [Audio](#audio)
- [Menus and files](#menus-and-files)
- [Script fixes (main.scm and script.img)](#script-fixes-mainscm-and-scriptimg)
- [Data fixes (the text data files)](#data-fixes-the-text-data-files)

---

## Crashes and hangs

### The loading screen draws past its last splash

- **Symptom:** a load that takes longer than about 35 seconds crashes on the loading screen.
- **Cause:** `CLoadingScreen::NewChunkLoaded` moves to the next splash screen every 5 seconds (5.5 s for the title)
  with no end test. After the 7th splash it draws `m_aSplashes[7]` and on, which is a garbage texture pointer.
- **Fix:** the loading screen keeps its last splash until the load ends.
- **Where:** `CLoadingScreen::NewChunkLoaded`, `src/Game/FrontEnd/loadingscreen.cpp`.
- **PR / issue:** [#4693](https://github.com/Almamu/sa_modern/pull/4693) /
  [#4676](https://github.com/Almamu/sa_modern/issues/4676). This PR also added the `GTA_FIXES` switch itself.
- **Verified:** Linux build with an artificial 700 ms delay per chunk (a 98 s load). With the fix the splash stays at
  the 7th one to the end, then the game fades in. Without it, a crash in `CSprite2d::Draw` from
  `CLoadingScreen::RenderSplash`.
- **Frame-rate related:** no.

### The game hangs after loading a save, waiting for an audio bank

- **Symptom:** loading a save sometimes never finishes: the game waits for good in `CAudioEngine::InitialisePostLoading`.
- **Cause:** all audio bank requests share one CD stream channel, and `CAEBankLoader::readAudioStreams` asks for the
  channel's status again at each request, in slot order. Two requests for the same bank slot can then finish in the
  wrong order: the loading tune's half overwrites the weapons bank's slot, and nothing asks for the weapons bank again.
- **Fix:** the channel's status is read once per pass (and counts as busy once a read starts in that pass), and the
  requests are served oldest first, so they finish in the order they were made.
- **Where:** `CAEBankLoader::readAudioStreams`, `src/Game/Audio/AEPCBankLoader.cpp`.
- **PR / issue:** [#4690](https://github.com/Almamu/sa_modern/pull/4690) (first under `GTA_PORT`),
  [#4695](https://github.com/Almamu/sa_modern/pull/4695) (moved to `GTA_FIXES`) /
  [#4677](https://github.com/Almamu/sa_modern/issues/4677).
- **Verified:** headless x86-64 Linux build loading the same save: before, 4 of 14 loads hung, always on the weapons
  bank; after, 24 of 24 loads reached play.
- **Frame-rate related:** no (a race between threads).

### A line of sight to a point that's not a number hangs the game

- **Symptom:** the game stops at 100% CPU for minutes to hours ("not responding"). Seen in the Linux port after 11 and
  13 minutes of play.
- **Cause:** `CWorld::ProcessLineOfSight` and `CWorld::GetIsLineOfSightClear` turn each end of the line into a sector
  number with an int conversion. For a NaN or a coordinate beyond the int's range that gives 0x80000000, and the walk
  then visits about 2^31 sectors, testing each one's lists.
- **Fix:** a line with an end that is NaN or beyond 100000 units (the map is about ±3000) hits nothing
  (`ProcessLineOfSight`) or is blocked (`GetIsLineOfSightClear`: its callers act on a clear line). Other lines are
  walked as before. The Linux port also prints where such a line came from (the calling function), which led to the
  two NaN fixes under [Gameplay and AI](#gameplay-and-ai).
- **Where:** `CWorld::ProcessLineOfSight`, `CWorld::GetIsLineOfSightClear`, `src/Game/Core/World.cpp`.
- **PR / issue:** [#4845](https://github.com/Almamu/sa_modern/pull/4845) (the "blocked" rule for
  `GetIsLineOfSightClear` came with [#4862](https://github.com/Almamu/sa_modern/pull/4862)) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** a test hook that casts a line to a NaN point: with `GTASA_FIXES=OFF` the port's hang watchdog shows the
  main thread at 98% CPU in the sector walk, the same profile as the player's hang; with the fix the game goes on.
- **Frame-rate related:** no.

### Escalators crash the game when the streamer evicts their owner

- **Symptom:** a crash near escalators (for example the Commerce escalators in Los Santos), in
  `CEntity::CreateRwObject` or in `PreRender` on freed objects. Speedrunners hit this on PC too.
- **Cause:** when the list of entities with a loaded RwObject is full, `CStreaming::AddEntity` evicts the oldest one.
  If that entity owns an escalator, deleting its RwObject removes the escalator and deletes every step object, while
  the world scan is still using them.
- **Fix:** the eviction skips an entity that owns an active escalator.
- **Where:** `CStreaming::AddEntity`, `src/Game/Renderer/streaming.cpp`.
- **PR / issue:** [#4861](https://github.com/Almamu/sa_modern/pull/4861) /
  [#4860](https://github.com/Almamu/sa_modern/issues/4860).
- **Verified:** headless Linux build at the Commerce escalators with a smaller entity list: without the fix it crashes
  once both owners are evicted; with it, it runs clean at three list sizes and no owner is evicted.
- **Frame-rate related:** no.

### Starting the game while another copy is exiting crashes

- **Symptom:** starting the game while a previous copy is still shutting down crashes it at start-up (access
  violation).
- **Cause:** `isAlreadyRunning` finds the other copy's event but, while that copy is exiting, not its window. It then
  brings "its" window to the front through `RsGlobal.ps`, which is still NULL at that point.
- **Fix:** it no longer reads `RsGlobal.ps`. When it finds the event but no window, it retries every 100 ms for up to
  5 seconds: if the event goes away the game starts; if a window appears it comes to the front and the game exits, as
  before; after 5 s the game exits as already running.
- **Where:** `isAlreadyRunning`, `src/Game/win/osw.cpp` (Windows builds only: the Linux port has no single-instance
  check).
- **PR / issue:** [#4909](https://github.com/Almamu/sa_modern/pull/4909) /
  [#4894](https://github.com/Almamu/sa_modern/issues/4894).
- **Verified:** on Windows 11 with the clang exe, a script holding the event with no window: before, a crash; after,
  the game waits and starts when the event is released (held 3 s), or exits cleanly after 5 s (held 10 s).
- **Frame-rate related:** no.

### Closing the window during the intro movies crashes

- **Symptom:** closing the game's window during the logo or intro movies ends in a crash (0xC0000005) instead of a
  clean exit.
- **Cause:** `WinMain` shuts the audio down at every exit, but `CAudioEngine::Initialise` runs only after the movies.
  `CAudioEngine::Shutdown` reports two frontend audio events, and `CAEFrontendAudioEntity::AddAudioEvent` reads the
  event volume table through a NULL pointer (at 4dd5a3 in the original exe).
- **Fix:** `CAudioEngine::Shutdown` returns at once while the event volume table hasn't been set up.
- **Where:** `CAudioEngine::Shutdown`, `src/Game/Audio/AudioEngine.cpp`.
- **PR / issue:** [#4912](https://github.com/Almamu/sa_modern/pull/4912) /
  [#4910](https://github.com/Almamu/sa_modern/issues/4910). The Linux port already avoided this crash in its
  own `WinMain` copy by skipping the shutdown before the audio is set up
  ([#4565](https://github.com/Almamu/sa_modern/pull/4565)).
- **Verified:** on Windows with a debugger: the original exe, the clang exe and the VS2025 Normal exe all crash at the
  same place on a close 25 s in. With the fix, closes at 25 s and 70 s exit with code 0; a close at the menu exits
  cleanly with and without it.
- **Frame-rate related:** no.

### Going off the map corrupts the gang territories and Taxi Driver count

- **Symptom:** after flying or sailing far off the map, extra gang territories appear, or the Taxi Driver mission's
  count is corrupted.
- **Cause:** the map's visited squares are a 10x10 grid of 600-unit squares from -3000 to 3000.
  `CTheZones::GetCurrentZoneLockedOrUnlocked` takes a position's square as `(UInt8)((x + 3000) / 600)` with no bounds
  test, so from 3000 on, or below -3600 (a negative index made a byte), it reads outside the grid, and
  `SetCurrentZoneAsUnlocked` writes "visited" there: into `ZonesRevealed` and the zone arrays after the grid, or into
  the wrong square.
- **Fix (from SilentPatch, MIT, by Silent):** a position off the grid counts as visited, so nothing is written for it.
- **Where:** `CTheZones::GetCurrentZoneLockedOrUnlocked`, `src/Game/Core/zones.cpp`.
- **PR / issue:** [#5018](https://github.com/Almamu/sa_modern/pull/5018) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build, a probe calling `SetCurrentZoneAsUnlocked` with CJ at eight points: PC wrote a
  stray byte (into `ZonesRevealed`, past or before the grid, or the wrong square) at all six off-map points; fixed,
  nothing at those and the same square as PC's on the map.
- **Frame-rate related:** no.

### The game hangs on a black or loading screen entering or leaving an interior

- **Symptom:** now and then the game sits on a black screen or a loading screen for good, entering or leaving an
  interior or while loading (the hang people used to cure by setting the game to one CPU core). Under wine, any build,
  the original included, hit it at random on the new game's loading screen.
- **Cause:** `CdStreamSync` tests the channel's read size, then sets `sync` and waits on the channel's semaphore; the
  stream thread, after a read, clears the size, then posts the semaphore only if `sync` is set. A read that ends between
  the test and the set is never posted, and the main thread waits forever.
- **Fix (from SilentPatch, MIT, by Silent):** both sides run under one critical section, so the test-and-set and the
  clear-and-test can't interleave; the main thread drops it only for the wait.
- **Where:** `CdStreamSync`, `CdStreamThread`, `src/Game/IOP/cdstream/eecdstream_osw.cpp` (Windows builds; the Linux and
  macOS ports' own cdstream already waits on a condition under a mutex).
- **PR / issue:** [#5020](https://github.com/Almamu/sa_modern/pull/5020) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine with `tools/playtest.py`'s new-game script: the original exe stalled on the loading screen in
  1 run of 6 (main thread in `CdStreamSync`), the `--nonmatching --fixes` exe reached play in 9 of 9. The race is rare,
  so this is weak evidence; the change is mostly checked by reading.
- **Frame-rate related:** no.

### Mashing the replay button near gang members holding things crashes

- **Symptom:** a crash when replays are started repeatedly near gang members holding cigarettes or bottles.
- **Cause:** `CPed::DropEntityThatThisPedIsHolding(true)` deletes the dropped object at once, and gang recruiting calls it
  from `CPlayerPed::ProcessControl`, inside `CWorld::Process`'s walk of the moving list, which has already read the next
  node. When that's the object's, the walk carries on through freed memory.
- **Fix (from SilentPatch, MIT, by Silent):** an object in the moving list is flagged `bRemoveFromWorld`, and the walk
  removes it when it gets there; an object outside that list is deleted at once as before.
- **Where:** `CPed::DropEntityThatThisPedIsHolding`, `src/Game/Peds/Ped.cpp`.
- **PR / issue:** [#5021](https://github.com/Almamu/sa_modern/pull/5021) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build, CJ given a cigarette that's then dropped this way: PC deletes it at once; fixed,
  it's flagged and gone three frames later. The crash itself wasn't reproduced.
- **Frame-rate related:** no.

### Car explosions crash the game (garbage collision data on flying parts)

- **Symptom:** an occasional crash when a car explodes or loses a door, bumper, panel or bonnet.
- **Cause:** `CColModel::AllocateData(numSpheres, ...)` gets its `CCollisionData` from `CMemoryMgr::Malloc`, not the
  constructor, and never sets the flags or the shadow triangles' counts and pointers. The temporary collision models
  made with it (the peds' and the detached car parts') keep the heap's bytes there, and one that seems to have colmodel
  sections makes the collision and shadow code read a section count at NULL - 4.
- **Fix (from SilentPatch, MIT, by Silent):** those fields are cleared right after the allocation, as the constructor
  clears them.
- **Where:** `CColModel::AllocateData`, `src/Game/Collision/ColModel.cpp`.
- **PR / issue:** [#5024](https://github.com/Almamu/sa_modern/pull/5024) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build, a probe printing the five models' fields: PC's had heap text in the shadow counts
  and pointers, and the bonnet's flags said "colmodel sections" (0x5a; 0xaa with `MALLOC_PERTURB_`); fixed, all zero.
  The crash itself wasn't reproduced.
- **Frame-rate related:** no.

### Every photo or screenshot leaks a screen-sized block of memory

- **Symptom:** taking many photos with the camera (or screenshots) eats memory until the game runs out of it.
- **Cause:** `psGrabScreen` (the D3D9 builds' `RsGrabScreen`) makes a system-memory surface of the display mode's
  size, copies the front buffer into it and locks it to build the image, then returns with the surface still locked
  and never releases it: 1.9 MB a photo at 800x600, 8 MB at 1920x1080.
- **Fix (from SilentPatch, MIT, by Silent):** the surface is unlocked and released before `psGrabScreen` returns.
- **Where:** `psGrabScreen`, `src/Game/win/osw.cpp` (Windows D3D9 builds; the ports' own `psGrabScreen` makes no
  surface).
- **PR / issue:** [#5037](https://github.com/Almamu/sa_modern/pull/5037) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a probe in the non-matching exe calling `RsGrabScreen` 20 times and summing the process's
  committed memory: PC grew by 37.5 MB (one 800x600 surface a grab), fixed by nothing.
- **Frame-rate related:** no.

### Skimmer doesn't spawn, or shoots up into the sky (Windows 11 24H2)

- **Symptom:** on newer Windows (11 24H2) the Skimmer seaplane doesn't appear, or flies off into the sky.
- **Cause:** `CFileLoader::LoadVehicleObject` reads each `vehicles.ide` line with `sscanf` into locals, and the wheel
  model and the two wheel scales aren't initialised. Skimmer's line stops before them, and its "plane" branch still
  hands them to `SetWheels`: what the stack held. On older systems that was the line before's (topfun: -1, 0.7, 0.7);
  where the file reading uses more stack, garbage.
- **Fix (from SilentPatch, MIT, by Silent):** the three start as -1, 0.7 and 0.7, so a line without them gets those.
- **Where:** `CFileLoader::LoadVehicleObject`, `src/Game/Core/FileLoader_overlay.cpp`.
- **PR / issue:** [#5040](https://github.com/Almamu/sa_modern/pull/5040) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, the non-matching exe with 2 KB of stack filled with 0x55 before every `vehicles.ide` line
  (standing in for the new system's file reading): PC gave Skimmer wheel model 21845 and wheel scales 1.47e13; fixed,
  -1 and 0.7, and the other vehicles the same as PC.
- **Frame-rate related:** no.

### Minimising the game next to a mirror crashes it

- **Symptom:** alt-tabbing or minimising while standing near a mirror (a gym, a barber's, a bathroom) crashes the game
  on return.
- **Cause:** `CMirrors::BeforeMainRender` puts the mirror's rasters on the scene camera and moves the camera to the
  mirror's side, then returns at once when `RsCameraBeginUpdate` fails (as it does minimised), leaving both: the frame
  goes on with the mirror's rasters, and once the device is restored `CMirrors::Init` destroys the rasters the camera
  still holds.
- **Fix (from SilentPatch, MIT, by Silent):** when the update can't begin, the camera gets its own rasters back and
  `RestoreCameraAfterMirror` puts it back, as after a mirror drawn.
- **Where:** `CMirrors::BeforeMainRender`, `src/Game/Renderer/specialfx.cpp`.
- **PR / issue:** [#5045](https://github.com/Almamu/sa_modern/pull/5045) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a probe in the non-matching exe making one camera update fail with a wall mirror on: PC
  left the mirror's raster and z raster on the camera and the camera 2967 units away; fixed, the camera's own rasters
  and position. Minimising itself wasn't done.
- **Frame-rate related:** no.

### Vending machines crash the game after long use

- **Symptom:** using a vending machine for a long time (or anything else filling the object pool with objects in view)
  crashes the game.
- **Cause:** `CObject::Create` frees up to 5 temporary objects when the pool is full and tries again, but
  `CObject::TryToFreeUpTempObjects` frees only those off screen. With the pool full of temporary objects in view (a
  script's objects after its clean-up are temporary objects for five and a half hours) it freed none, `Create`
  returned NULL and the scripts' object creation wrote through it.
- **Fix (from SilentPatch, MIT, by Silent):** when the off-screen pass frees fewer than asked, a second pass frees
  temporary objects in view as well.
- **Where:** `CObject::TryToFreeUpTempObjects`, `src/Game/Objects/Object.cpp`.
- **PR / issue:** [#5038](https://github.com/Almamu/sa_modern/pull/5038) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### A replay of CJ in other clothes or with another body type crashes

- **Symptom:** starting a cutscene after watching a replay in which CJ wore other clothes crashed the game, and so did
  playing back a replay recorded when CJ was fat, muscular or normal and he's another body type now.
- **Cause:** the replay's CJ is rebuilt into the player model all player peds share (`CReplay::DealWithNewPedPacket` →
  `CClothes::RebuildPlayer`), from the replay's clothes, and `CReplay::FinishPlayback` gives the real CJ back without
  rebuilding him; and the replay's CJ moves with his recorded motion group, whose animations are streamed in only when
  today's stats ask for it.
- **Fix (from SilentPatch, MIT, by Silent):** the replay's CJ gets both body types' animation blocks, and the real CJ
  is rebuilt from his own clothes once the replay ends.
- **Where:** `CReplay::DealWithNewPedPacket`, `CReplay::FinishPlayback`, `src/Game/Control/replay.cpp`.
- **PR / issue:** [#5053](https://github.com/Almamu/sa_modern/pull/5053) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not tested in game.
- **Frame-rate related:** no.

### A train stored in a garage crashes the game; stored cars' and bikes' bombs are lost

- **Symptom:** a train parked in a safehouse garage crashed the game when the garage spawned it again (after a save's
  load, too); a car with a bomb from the bomb shop, once stored, came back with a remote bomb the detonator didn't set
  off, and a bike came back without its bomb.
- **Cause:** `CStoredCar::RestoreCar` has no case for a train and builds it as a `CAutomobile`; it gives the stored
  bomb back to cars only and never sets the bomb's owner, which `CWorld::UseDetonator` tests.
- **Fix (from SilentPatch, MIT, by Silent):** a stored train is made a derailed `CTrain`; cars and bikes get their
  bomb back, owned by the player.
- **Where:** `CStoredCar::RestoreCar`, `src/Game/Control/garages.cpp`.
- **PR / issue:** [#5061](https://github.com/Almamu/sa_modern/pull/5061) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not tested in game.
- **Frame-rate related:** no.

### The effects pool is shrunk under the loaded effects (heap corruption)

- **Symptom:** none seen on PC (SilentPatch: "did not affect gameplay but could potentially make the game crash"); on
  a C library whose `realloc` moves a shrinking block, every particle effect used freed memory (the Linux port under
  qemu-user, [#4660](https://github.com/Almamu/sa_modern/issues/4660)).
- **Cause:** `FxManager_c::LoadFxProject` ends with `FxMemoryPool_c::Optimise`, which reallocs the 1 MB pool the
  effects project was just loaded into down to its used size, while the blueprints, tables and particles point into
  it.
- **Fix (from SilentPatch, MIT, by Silent):** the pool is kept as it is, as the ports and Android do.
- **Where:** `FxManager_c::LoadFxProject`'s `FxMemoryPool_c::Optimise`, `src/Game/Effects/fxMem.cpp`.
- **PR / issue:** [#5076](https://github.com/Almamu/sa_modern/pull/5076) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); the ports have run with the same change since [#4671](https://github.com/Almamu/sa_modern/pull/4671).
- **Frame-rate related:** no.

---

## Gameplay and AI

### A ped's arm IK goes NaN, and so do its shots

- **Symptom:** an armed ped (or the player) aiming with the arm IK can get a "not a number" arm: its bone matrices are
  NaN and every shot from that hand fires along a NaN line (which, before the line-of-sight fix above, could hang the
  game).
- **Cause:** RenderWare's `RwV3dNormalize` uses a square-root table that leaves vectors up to 1.2e-4 off unit length.
  In `IKChain_c::MoveBonesToTarget`, a target within about a degree of straight behind a bone gives a dot product below
  -1, and `acos` returns NaN. In `BoneNode_c::QuatToEuler`, a quaternion slightly longer than 1 near 90 degrees of y
  puts the sine past 1 and its square root at NaN. The bone's quaternion then stays NaN while the IK chain lives.
- **Fix:** the dot product is held at -1 (as `CPedIK::ExtractYawAndPitchWorld` already does) and the sine to [-1, 1].
- **Where:** `IKChain_c::MoveBonesToTarget` (`src/Game/Ragdoll/IKChain.cpp`), `BoneNode_c::QuatToEuler`
  (`src/Game/Ragdoll/BoneNode.cpp`).
- **PR / issue:** [#4855](https://github.com/Almamu/sa_modern/pull/4855) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** a test hook sweeping the player's pointed arm round a target while firing: without the fixes, all 4
  runs went NaN within 17000 frames; with them, 18500 frames with no NaN.
- **Frame-rate related:** no.

### Armed peds run to a garbage cover point

- **Symptom:** an armed ped looking for cover can run off to a point far outside the world, its position and bones
  ending at infinity or NaN.
- **Cause:** `CTaskComplexKillPedOnFootArmed` ignores the result of `CCover::FindCoordinatesCoverPoint`. When no cover
  coordinates are found (a vehicle without two points behind it, or a cover entity that's gone), the coordinates are
  uninitialised stack memory, and the ped may run there.
- **Fix:** the result is tested, as the Android version of the game does.
- **Where:** `CTaskComplexKillPedOnFootArmed::CreateFirstSubTask` and `CreateNextSubTask`,
  `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#4862](https://github.com/Almamu/sa_modern/pull/4862) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** caught live in a debugger (a line of sight from `CreateFirstSubTask` to coordinates around 7e13). The
  failed-cover case didn't come up again in the test scenes, so the fix rests on that capture.
- **Frame-rate related:** no.

### CJ catches fire anywhere when a BMX is near a fire

- **Symptom:** CJ suddenly goes up in flames, even when he isn't on a bike and is far from it, when a bike near a
  fire burns (a burning car or bike, a molotov). He catches fire again each time the flames go out, until he dies.
- **Cause:** `CFire::ProcessFire` checks, 1 frame in 32, for vehicles within 2 m of each fire that aren't burning. A
  motorbike or car gets a fire of its own. A BMX doesn't: PC sets the *player* on fire instead (`FindPlayerPed()`)
  and bursts a tyre, with no test that he rides that BMX or is anywhere near it. The BMX never gets a fire of its
  own, so it happens again and again. Any BMX, parked or an NPC's, within 2 m of any fire sets CJ alight anywhere
  on the map. Android's code is the same.
- **Fix:** the BMX sets the player on fire only when he is its rider. The tyre still bursts. A CJ riding a BMX into a
  fire still burns, and a CJ standing in a fire catches it from the fire itself (PC's own 1.1 m test). Bike
  explosions are unchanged: a CJ riding a bike that explodes is killed outright, and one near the wreck can still
  catch fire from the explosion or from the fires around it.
- **Where:** `CFire::ProcessFire`, `src/Game/Core/Fire.cpp`.
- **PR / issue:** [#4951](https://github.com/Almamu/sa_modern/pull/4951) /
  [#4949](https://github.com/Almamu/sa_modern/issues/4949).
- **Verified:** with the scene hook in Grove Street, a fire started 1.5 m from a BMX while CJ stood 32 m away. Without
  the fix, CJ was set on fire 19-32 frames later by the BMX branch, both in the Linux port and in the PC exe under
  wine. In the PC run he caught fire three times and died. With the fix he wasn't set on fire in 540 frames (port)
  or 1120 frames (PC exe with `--fixes`). Riding the BMX into the fire still set him on fire in both builds.
- **Frame-rate related:** no.

### Punching and then tipping a stripper freezes CJ

- **Symptom:** in a strip club, punch (even at nothing) and then tip a stripper: CJ stands frozen in the fight stance
  for a few seconds before he turns and throws the money, with no control the whole time. This only happens with the
  frame limiter off.
- **Cause:** the punch leaves the player's fight task (`CTaskSimpleFight`) idling in the stance, which ends only when
  the player moves or attacks, or after 2 s of idle (`PLAYER_FIGHT_IDLE_PERIOD`). The tip's script takes the controls
  away and gives CJ a task to turn to the stripper. `CTaskSimplePlayerOnFoot::MakeAbortable` refuses a script
  command's event while an attack task runs, so the turn waits for the stance, which the player can no longer end. The
  idle counter adds whole milliseconds a frame: at 600 fps the stance lasts about 3 s, and above 1000 fps it never
  ends (the countdown fix, [#4950](https://github.com/Almamu/sa_modern/pull/4950), makes it 2 s). At PC's
  25/30 fps cap the tip isn't taken in the stance (`IS_CHAR_STOPPED` is false there), so capped play waits instead.
- **Fix:** the player's fight stance also ends at once while the player's controls are disabled, as the idle timeout
  ends it.
- **Where:** `CTaskSimpleFight::ProcessPed`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#4954](https://github.com/Almamu/sa_modern/pull/4954) /
  [#4953](https://github.com/Almamu/sa_modern/issues/4953).
- **Verified:** headless in the Pig Pen with the user's save, a punch and then the tip. The controls were off for
  3.75 s with the PC exe under wine at 146 fps, and 3.79-3.85 s in the port at 140-256 fps without the fix (1.6-1.7 s
  for a tip without the punch). With the fix: 2.19 s, the stance ending 0.5 s after the tip. At 25-30 fps no build took
  the tip during the stance.
- **Frame-rate related:** yes. It only shows with the limiter off, and it lasts longer the higher the frame rate.

### Planes spawn inside buildings and crash at once

- **Symptom:** ambient planes appear and crash straight away into buildings.
- **Cause:** `CPlane::FindPlaneCreationCoors` raises the spawn point until a 15 m sphere misses the buildings, but passes
  `CCollision::CheckCameraCollisionBuildings` the position where it takes a sector's numbers; `CWorld::GetSector` clamps
  those to the map's corner sectors, so the test never found a building.
- **Fix (from SilentPatch, MIT, by Silent):** the position's sector is passed.
- **Where:** `CPlane::FindPlaneCreationCoors`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5019](https://github.com/Almamu/sa_modern/pull/5019) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build at Grove Street: PC's call found no building at any of five points; the fixed call
  found the houses at the four at street level and nothing at 120 m. A plane spawn wasn't watched.
- **Frame-rate related:** no.

### A car blows up twice when its driver gets out

- **Symptom:** a car whose driver leaves (or is dragged out) as it explodes explodes a second time.
- **Cause:** `CVehicle::RemoveDriver` sets the vehicle abandoned whatever its status, and two callers and the dragged-out
  task set it again, so a wreck (`STATUS_WRECKED`, no health) stops being one and can blow up again.
- **Fix (from SilentPatch, MIT, by Silent):** a wreck keeps its status in all four places.
- **Where:** `CVehicle::RemoveDriver` (`Vehicle.cpp`), `CTheScripts::RemoveThisPed` (`script5.cpp`),
  `CTaskSimpleCarSetPedOut::ProcessPed` and `CTaskComplexCarSlowBeDraggedOut::CreateFirstSubTask`
  (`TaskCarAccessories.cpp`).
- **PR / issue:** [#5025](https://github.com/Almamu/sa_modern/pull/5025) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build: an Infernus blown up, then `RemoveDriver`: PC set it abandoned, fixed kept it
  wrecked. The second explosion wasn't reproduced; the task and script parts are only read.
- **Frame-rate related:** no.

### A random car is impounded in place of the player's

- **Symptom:** a random car turns up in the police impound garage, taking the place of the player's own vehicle.
- **Cause:** the player's last vehicles stay a while in `CCarCtrl`'s list of vehicles of interest, which a mission's
  start (`CWorld::ClearExcitingStuffFromArea`) sends to the nearest impound garage. `~CVehicle` doesn't take a vehicle
  off that list, so once one is deleted some other way its pointer stays, and the next vehicle made in its pool slot
  counts as the player's.
- **Fix (from SilentPatch, MIT, by Silent):** `~CVehicle` takes the vehicle off the list.
- **Where:** `CVehicle::~CVehicle`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5027](https://github.com/Almamu/sa_modern/pull/5027) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build: an Infernus registered, deleted, and Infernuses made until one took its pool slot.
  PC: that new car was "of interest"; fixed: it wasn't. The impound garage itself wasn't driven to.
- **Frame-rate related:** no.

### Stealing a car from the passenger side kills the driver

- **Symptom:** getting into a car with a driver through the front passenger door while holding the throttle or brake
  kills the driver as he's pushed out, or brings a dead one back to walk away.
- **Cause:** with the pedal held, `CTaskComplexEnterCar::CreateNextSubTask` leaves the door swinging, and the driver
  gets `CTaskComplexLeaveCarAndDie` when he's alive and `CTaskComplexLeaveCar` when he's dead: the wrong way round (the
  door-closed case next to it tests for a dead driver).
- **Fix (from SilentPatch, MIT, by Silent):** the test is inverted: the leave-and-die task is for a dead driver.
- **Where:** `CTaskComplexEnterCar::CreateNextSubTask`, `src/Game/Task/TaskCar.cpp`.
- **PR / issue:** [#5050](https://github.com/Almamu/sa_modern/pull/5050) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading the two branches and the original's bytes only; not played.
- **Frame-rate related:** no.

### Biker cops keep shooting after the wanted level is gone

- **Symptom:** police bikers go on firing at the player after the wanted level has cleared.
- **Cause:** in a chase `CCarAI::UpdateCarAI` gives a police bike's driver a sequence ending in a gang drive-by at the
  player; `CCarAI::BackToCruisingIfNoWantedLevel` sets the bike cruising again but leaves that sequence running.
- **Fix (from SilentPatch, MIT, by Silent):** when the bike goes back to cruising, a driver's sequence with a drive-by
  in it is made abortable.
- **Where:** `CCarAI::BackToCruisingIfNoWantedLevel`, `src/Game/Control/carai.cpp`.
- **PR / issue:** [#5057](https://github.com/Almamu/sa_modern/pull/5057) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Cheat-spawned melee weapons are swapped for any melee pickup

- **Symptom:** after a weapon cheat, walking into a melee weapon pickup replaces the cheat's knife, chainsaw or katana
  (or the parachute) without asking.
- **Cause:** the weapon cheats give those weapons 0 rounds (the knuckles and the bat get 1), and `CPickup::Update`
  takes a slot whose weapon has no ammo as empty, so the pickup's weapon goes straight in.
- **Fix (from SilentPatch, MIT, by Silent):** the cheats give them 1 round.
- **Where:** `CCheat::WeaponCheat2`, `WeaponCheat3`, the katana and parachute cheats, `src/Game/Control/cheat.cpp`.
- **PR / issue:** [#5058](https://github.com/Almamu/sa_modern/pull/5058) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, the non-matching exe running `WeaponCheat2`: PC's knife had 0 rounds, fixed 1; the pickup
  itself wasn't walked into.
- **Frame-rate related:** no.

### Nitrous recharges twice as fast in reverse

- **Symptom:** reversing refills the nitrous faster than standing still.
- **Cause:** `CAutomobile::NitrousControl` refills by `Max(0.25, 1 - m_fGasPedal)` a time step, and the gas pedal is
  negative in reverse, so full reverse made it 2.
- **Fix (from SilentPatch, MIT, by Silent; by Wesser):** reverse counts as no throttle: `1 - Max(0, m_fGasPedal)`.
- **Where:** `CAutomobile::NitrousControl`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5062](https://github.com/Almamu/sa_modern/pull/5062) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, `NitrousControl` called on a half-charged Infernus at gas 1, 0 and -1: PC refilled twice
  as much at -1 as at 0; fixed, the same.
- **Frame-rate related:** no (already per time step).

### A gang war's end removes the player's gang's blips

- **Symptom:** after a gang war, the player's recruited gang members lose their radar blips.
- **Cause:** `CGangWars::ReleasePedsInAttackWave` clears the blip of every ped flagged to lose it on death, and
  recruits carry that flag too.
- **Fix (from SilentPatch, MIT, by Silent):** peds in the player's group are skipped.
- **Where:** `CGangWars::ReleasePedsInAttackWave`, `src/Game/Control/gangwars.cpp`.
- **PR / issue:** [#5067](https://github.com/Almamu/sa_modern/pull/5067) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Car generators with a fixed count never run out; interior ones make invisible cars

- **Symptom:** a car generator a mission tells to make a few cars makes them forever; the quad and kart in Madd Dogg's
  mansion are never seen.
- **Cause:** `CCarGenerator::DoInternalProcessing` counts down with `GenerateCount < -1` on an unsigned count, which
  never holds; and a generator's vehicle keeps area 0 (the outside world) even in an interior, which is drawn only in
  its own area.
- **Fix (from SilentPatch, MIT, by Silent; the count fix contributed to it by spaceeinstein):** every count but the
  endless one (0xffff) goes down; a vehicle made at the interiors' height (950 and up) goes in every area (13).
- **Where:** `CCarGenerator::DoInternalProcessing`, `src/Game/Vehicles/cargen.cpp`.
- **PR / issue:** [#5090](https://github.com/Almamu/sa_modern/pull/5090) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): a count of 2 stays 2 after a car without the fix, goes to
  1 with it; the mansion generator's car is in area 0 without, 13 with.
- **Frame-rate related:** no.

### Pay 'n Spray cleans the car before the doors close; stored cars lose paint jobs

- **Symptom:** at a Pay 'n Spray the car turns clean in front of the player as the doors start to close; a car with a
  paint job put in a garage without being looked at comes out without it.
- **Cause:** `CGarage::Update` cleans the car when the doors start closing as well as in the respray behind them; and
  `CVehicle::GetRemapIndex` only knows a paint job once the car has been drawn with it (`SetRemap` only requests it), so
  `CStoredCar::StoreCar` saved none.
- **Fix (from SilentPatch, MIT, by Silent):** the early clean is dropped; `GetRemapIndex` falls back to the requested
  paint job.
- **Where:** `CGarage::Update`, `src/Game/Control/garages.cpp`; `CVehicle::GetRemapIndex`,
  `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5091](https://github.com/Almamu/sa_modern/pull/5091) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** paint jobs by a headless probe (Linux port, fixes on and off: `GetRemapIndex` -1 without, 0 with, before
  the car is drawn); the early clean by reading only.
- **Frame-rate related:** no.

### The second player's radar arrow is drawn at the first player's position

- **Symptom:** in two player mode both players' arrows sit on the first player.
- **Cause:** `CRadar::DrawBlips` takes both arrows' positions from player 0, and `FindPlayerCentreOfWorld(Player)`
  asks for the player in focus's car instead of `Player`'s.
- **Fix (from SilentPatch, MIT, by Silent):** each arrow uses its own player, and `FindPlayerCentreOfWorld` that
  player's car.
- **Where:** `CRadar::DrawBlips`, `src/Game/FrontEnd/Radar.cpp`; `FindPlayerCentreOfWorld`, `src/Game/Core/player.cpp`.
- **PR / issue:** [#5093](https://github.com/Almamu/sa_modern/pull/5093) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): with player 0 in a car, `FindPlayerCentreOfWorld(1)` is
  player 0's car without the fix, player 1's position with it; the arrows weren't drawn.
- **Frame-rate related:** no.

### The mouse rotates airborne cars without Steer with Mouse; no jetpack hover on the keyboard

- **Symptom:** with Steer with Mouse off, moving the mouse during a jump rotates the car (or quad); keyboard and mouse
  players can't hover with the jetpack.
- **Cause:** `CAutomobile::ProcessAI` and `CQuadBike::ProcessAI` test the mouse camera setting, not Steer with Mouse;
  `CTaskSimpleJetPack::ProcessControlInput`'s hover (look behind held) is only in the branch the mouse camera skips.
- **Fix (from SilentPatch, MIT, by Silent):** the in-air mouse needs Steer with Mouse; holding look behind (next and
  previous weapon, Q and E by default) hovers with the mouse camera too.
- **Where:** `CAutomobile::ProcessAI` (`Automobile.cpp`), `CQuadBike::ProcessAI` (`QuadBike.cpp`),
  `CTaskSimpleJetPack::ProcessControlInput` (`TaskJumpFall.cpp`).
- **PR / issue:** [#5095](https://github.com/Almamu/sa_modern/pull/5095) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Tests written for the PS2's rand() range: missing peds, quiet prostitutes, headlights, script randomness

- **Symptom:** no peds made in parts of some areas; prostitutes silent during solicitation; in fog or rain every car
  has its lights on; the script's random floats only from 0 to 0.5 and random integers 15-bit.
- **Cause:** the code expects the PS2's `rand()` (to 0x7fffffff); PC's stops at 0x7fff. `(rand() >> 6) % nodes` never
  reaches a region's ped nodes past 511; `iRand > 0x7fffffff / 8` never holds; `RandomSeed / 50000` stays under 0.66;
  `GENERATE_RANDOM_FLOAT` divides by 65536.
- **Fix (from SilentPatch, MIT, by Silent):** `CGeneral::GetRandomNumber31()` (three `rand()` draws, 0 to 0x7fffffff)
  for the ped nodes and the prostitute; 16 bits of it for the two script commands; the headlights scaled against 25000.
- **Where:** `CPathFind::GeneratePedCreationCoors` and `_Interior` (`pathfind.cpp`),
  `CTaskComplexProstituteSolicit::ControlSubTask` (`TaskGangs.cpp`), `CVehicle::GetVehicleLightsStatus`
  (`Vehicle.cpp`), `CRunningScript::ProcessCommands100To199` (`script.cpp`), `CGeneral` (`General.h`).
- **PR / issue:** [#5096](https://github.com/Almamu/sa_modern/pull/5096) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** a headless probe found four path regions with more than 512 ped nodes (up to 1783) around Grove Street;
  the rest by reading only.
- **Frame-rate related:** no.

### The keyboard: keys a frame late, Num5 not bindable, Alt+F4 ignored

- **Symptom:** key presses reach the game a frame late; Num5 can't be bound in the controls menu; Alt+F4 doesn't close
  the game (Windows builds).
- **Cause:** `CPad::UpdatePads` copies the new key state after the pads have read it; `CMenuManager::CheckCodesForControls`
  lists Num5 with the keys that can't be bound; `MainWndProc` keeps the system key messages from `DefWindowProcA`.
- **Fix (from SilentPatch, MIT, by Silent):** the key state is copied first; Num5 is allowed (as in 1.01); the system
  key messages go on to `DefWindowProcA`.
- **Where:** `CPad::UpdatePads` (`Pad.cpp`), `CMenuManager::CheckCodesForControls` (`Frontend_PC.cpp`), `MainWndProc`
  (`src/Game/win/osw.cpp`).
- **PR / issue:** [#5098](https://github.com/Almamu/sa_modern/pull/5098) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

---

### CJ climbs on top of a low fence instead of vaulting it at an angle (behaviour change by request)

- **Symptom:** CJ runs into a waist-high fence at an angle (45-60 degrees), jumps, and ends up standing on top of it
  instead of vaulting over. The user saw it at high frame rates. PC does it at 25 fps too, on some fences and angles.
- **Cause:** `CTaskSimpleClimb::TestForVault` places the ped at the edge along the hold heading. `ScanToGrab` turns the
  vault col model by the ped's matrix, though, and `ProcessPed` turns the matrix to the hold heading only at the end of
  the climb's first frame. When CJ is already near the hold position on that first frame, the test looks along his run
  heading. At 45-60 degrees the col model's front sphere then lands in the fence itself, so the test finds no room on the
  far side. Whether the first frame is near enough depends on the jump launch's three frames of latency (320 ms at
  25 fps, 202 uncapped), so the outcome changes with the frame rate, in both directions.
- **Fix:** the vault scan always looks along the hold heading: the ped is turned to it for the scan and put back after.
  **This is a deliberate change to PC's behaviour, made at the user's request (2026-12-07). It also changes 25 fps,
  where PC itself stands on top**, so it isn't a "same as 25 fps" frame-rate fix.
- **Where:** `CTaskSimpleClimb::TestForVault`, `src/Game/Task/TaskJumpFall.cpp`.
- **PR / issue:** [#5445](https://github.com/Almamu/sa_modern/pull/5445) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956) (row 47).
- **Verified:** headless, a scripted run-and-jump at 0/30/45/60 degrees at 25, 60, 140, 300 fps and uncapped, 12 tries
  each:
  - Grove's 1.05 m mesh fence at 45 degrees: PC stood on top 4/4 at every rate; with the fix it vaults 4-5 of 4-5.
  - The same fence at 60 degrees: PC vaulted 5/5 at 25 fps and stood on top 4/4 from 140 fps; with the fix it vaults
    at every rate.
  - A waist-high wooden fence (1410, 1.1 m) at 45 degrees: PC stood on top 9/9 at every rate. At 60 degrees PC stood on
    top 9/9 at 25 fps and 6/9 from 60 fps. With the fix it vaults 9/9 at every rate.
  - Head-on and at 30 degrees nothing changes, nor on the 1.5 m fences.
- **Frame-rate related:** partly. PC's outcome depends on the frame rate; with the fix it doesn't.

### A script's bike cop is an ordinary foot cop

- **Symptom:** a script creating a ped of type `PEDTYPE_COP` with the bike cop model lapdm1 got a normal foot cop of
  the area.
- **Cause:** `CRunningScript::GetCorrectPedModelIndexForEmergencyServiceType` maps lapdm1 to `COPTYPE_NORMAL` with the
  city cops.
- **Fix (from SilentPatch, MIT, by Silent; contributed there by Wesser):** lapdm1 maps to `COPTYPE_MOTORCYCLE`. The
  stock main.scm doesn't ask for it (its lapdm1 peds are mission peds), so it shows with other scripts.
- **Where:** `CRunningScript::GetCorrectPedModelIndexForEmergencyServiceType`, `src/Game/Control/script.cpp`.
- **PR / issue:** [#5039](https://github.com/Almamu/sa_modern/pull/5039) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading.
- **Frame-rate related:** no.

### Enemies are too accurate after the player was in a car

- **Symptom:** after CJ has driven a car, enemies hit him on foot from much farther away than before.
- **Cause:** `CWeapon::TargetWeaponRangeMultiplier` triples a shooter's weapon range against a ped in a car (not on a
  bike), and takes "in a car" from the ped's `m_pMyVehicle`. That pointer stays set to the last car after the ped gets
  out (`CTaskSimpleCarSetPedOut` clears only `bInVehicle`), so CJ on foot kept the in-car multiplier.
- **Fix (from SilentPatch, MIT, by Silent):** the ped counts as in a car only while `bInVehicle` is set.
- **Where:** `CWeapon::TargetWeaponRangeMultiplier`, `src/Game/Weapons/Weapon.cpp`.
- **PR / issue:** [#5041](https://github.com/Almamu/sa_modern/pull/5041) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A help box is hidden while a Mission Passed text shows

- **Symptom:** a help box printed at a mission's end, together with "Mission Passed", never shows: it times out unseen
  behind the big text.
- **Cause:** `CHud::DrawHelpText` draws a help box only while big message row `BIG_MESSAGE_COMPLETE` (Mission
  Passed/Failed) is empty, though the two don't overlap (the help box sits top left), and the box's display time runs
  on meanwhile.
- **Fix (from SilentPatch, MIT, by Silent):** that row no longer hides the help box; row `BIG_MESSAGE_5` and a garage
  message still do.
- **Where:** `CHud::DrawHelpText`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5043](https://github.com/Almamu/sa_modern/pull/5043) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### An exploded car always loses its front left wheel

- **Symptom:** a blown-up car always threw its front left wheel, and the rear right wheel never came off; the car
  still sank on the side of a different, randomly picked wheel two times in three.
- **Cause:** `CDamageManager::FuckCarCompletely` marks a wheel missing with `GetRandomNumberInRange(0, 3)`, which is 0
  to 2 (never `REAR_RIGHT_WHEEL`), and the suspension drops that one, while `CAutomobile::BlowUpCar`,
  `BlowUpCarCutSceneNoExtras`, `CHeli::BlowUpCar` and `CPlane::BlowUpCar` spawn and hide `CAR_WHEEL_LF` whatever was
  picked.
- **Fix (from SilentPatch, MIT, by Silent):** the pick covers all four wheels, and the wheels marked missing (a rear
  one with its middle wheel) are the ones thrown off and hidden.
- **Where:** `CDamageManager::FuckCarCompletely`; `CAutomobile::BlowUpCar`, `BlowUpCarCutSceneNoExtras`,
  `CHeli::BlowUpCar`, `CPlane::BlowUpCar`, `src/Game/Vehicles/Automobile.cpp`, `src/Game/Vehicles/DamageMgr.cpp`,
  `src/Game/Vehicles/Heli.cpp`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5044](https://github.com/Almamu/sa_modern/pull/5044) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### CREATE_BIRDS makes no birds ("Ice Cold Killa")

- **Symptom:** no birds from the `CREATE_BIRDS` script command, as in "Ice Cold Killa".
- **Cause:** `CREATE_BIRDS`' handler converts its six float coordinates' bits as integers, so the birds are made
  millions of units away and removed.
- **Fix (from SilentPatch, MIT, by Silent):** the handler reads floats. (One of SYND4's two calls also has a wrong X
  in main.scm itself: a script fix, [sa_scm_sources#1](https://github.com/Almamu/sa_scm_sources/pull/1), under Script fixes.)
- **Where:** `CREATE_BIRDS`' handler, `src/Game/Control/script11.cpp`.
- **PR / issue:** [#5048](https://github.com/Almamu/sa_modern/pull/5048) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading and against the 1.0 main.scm's calls; not tried in game.
- **Frame-rate related:** no.

### Colliding cars are both damaged the same way

- **Symptom:** in a crash between two cars, the car that was hit is damaged on the same part as the car that hit it
  (ram a car's door with your bumper and its bumper is damaged, not its door).
- **Cause:** a collision point has a piece type for each of the two entities. `CPhysical::SetDamagedPieceRecord`, which
  records the piece `CAutomobile::VehicleDamage` then damages, took the first entity's piece for both of them.
- **Fix (from SilentPatch, MIT, by Silent):** the second entity's record (the one with the reversed normal) takes its
  own piece.
- **Where:** `CPhysical::SetDamagedPieceRecord`, `src/Game/Core/Physical.cpp`.
- **PR / issue:** [#5051](https://github.com/Almamu/sa_modern/pull/5051) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### Homies leave the player's group during riot-time missions

- **Symptom:** in "Los Desperados" and the other missions set during the riots, recruited gang members suddenly run off
  and leave CJ's group.
- **Cause:** during the riots `CPlane::DoPlaneGenerationAndRemoval` makes a police Maverick that may follow a ped near
  the player with its searchlight, and tells that ped to flee. A ped of a random group is told through its group; any
  other ped (not the player, a mission character or a cop) on its own. The player's group counts as a mission group, so
  a recruited homie got the second one, fled the helicopter and left the group.
- **Fix (from SilentPatch, MIT, by Silent):** while the player is on a mission, a mission group's ped isn't told to flee.
- **Where:** `CPlane::DoPlaneGenerationAndRemoval`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5059](https://github.com/Almamu/sa_modern/pull/5059) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A fixed vehicle's parts don't go back as they were

- **Symptom:** after a Pay 'n' Spray or a repair, parts the model has turned (Rumpo's front bumper, Bandito's moving
  part) were bent, the tow truck's and the tractor's hitch stopped swinging, the Rhino showed two extra wheels, a
  fixed plane's rudder, elevators and ailerons kept flapping; and a blown-up car's bumpers never swung loose.
- **Cause:** `CAutomobile::Fix` sets each node's rotation to none, resets bouncing panel 0 (the hitch) and 4 panels of
  the 3 there are (the fourth write lands in `ChassisDoor`), and shows every undamaged atomic, the Rhino's hidden
  middle wheels too; `CPlane::Fix` doesn't reset its bouncing panels; `CDamageManager::FuckCarCompletely` sets every
  panel intact right after damaging the bumpers.
- **Fix (from SilentPatch, MIT, by Silent):** the nodes take the model's own frames, the hitch (and the Vortex's panel
  0) is kept, the 3 panels are reset on cars and planes, the Rhino's middle wheels are hidden again, and the
  explosion's panel damage is kept.
- **Where:** `CAutomobile::Fix`, `CPlane::Fix`, `CDamageManager::FuckCarCompletely`,
  `src/Game/Vehicles/Automobile.cpp`, `src/Game/Vehicles/DamageMgr.cpp`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5064](https://github.com/Almamu/sa_modern/pull/5064) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### CJ clones at gang roadblocks

- **Symptom:** some gang roadblocks in "End of the Line" are manned by copies of CJ.
- **Cause:** `CRoadBlocks::GenerateRoadBlockPedsForCar` picks a gang roadblock's ped model from the gangs with a
  strength in the current zone, starting from model 0, and gives up only when the pick fails (-1). In a zone with no
  gang the model stays 0, CJ's, so the peds are made as CJ.
- **Fix (from SilentPatch, MIT, by Silent):** with no gang model picked (0 or -1), no roadblock peds are made.
- **Where:** `CRoadBlocks::GenerateRoadBlockPedsForCar`, `src/Game/Control/roadblocks.cpp`.
- **PR / issue:** [#5066](https://github.com/Almamu/sa_modern/pull/5066) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### Cops hold one-handed guns like gangsters

- **Symptom:** a cop aiming a pistol holds it tilted, gangster style; dealers and criminals don't.
- **Cause:** `CTaskSimpleUseGun::SetMoveAnim` and `CTaskSimpleGunControl::ProcessPed` give the gang weapon stance
  (`ANIM_STD_GANG_WEAPON_IDLE`) to ped types `PEDTYPE_GANG1` to `PEDTYPE_GANG9` and `PEDTYPE_COP`.
- **Fix (from SilentPatch, MIT, by Silent; contributed there by iFarbod):** the stance goes to `PEDTYPE_GANG1` to
  `PEDTYPE_DEALER` (the ten gangs and the dealers) and `PEDTYPE_CRIMINAL`.
- **Where:** `CTaskSimpleUseGun::SetMoveAnim`, `CTaskSimpleGunControl::ProcessPed`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5071](https://github.com/Almamu/sa_modern/pull/5071) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Securicars are very fragile against the player

- **Symptom:** a Securicar the player rams is wrecked far sooner than any other car.
- **Cause:** code left from GTA III in `CAutomobile::VehicleDamage` multiplies the health a Securicar loses in a
  collision by 7 when the other entity is the player's car (`STATUS_PLAYER`).
- **Fix (from SilentPatch, MIT, by Silent):** the multiplier is left out, so a Securicar takes the same damage as any
  other car.
- **Where:** `CAutomobile::VehicleDamage`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5072](https://github.com/Almamu/sa_modern/pull/5072) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A New Game keeps what the last game left behind

- **Symptom:** starting a New Game (or loading) from a game in progress kept the girlfriends' "keep weapons after
  wasted/busted", free resprays and bombs, the ambulance and fire truck timers (so none came for as long as the old
  game had run), the mad driver timer, the "To stop Carl..." help already shown, and the stats' running counters
  (skills rose sooner).
- **Cause:** `CGame::ReInitGameObjectVariables` never set them again; the timers were in the old game's clock.
- **Fix (from SilentPatch, MIT, by Silent):** it sets them to their starting values first; a load then reads the saved
  ones back.
- **Where:** `CGame::ReInitGameObjectVariables`, `src/Game/Core/Game.cpp`.
- **PR / issue:** [#5073](https://github.com/Almamu/sa_modern/pull/5073) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### A New Game has no fire extinguishers, IPL car generators or stunt jumps

- **Symptom:** a New Game started from a game in progress had no fire extinguishers and other text-IPL pickups, no IPL
  car generators and no stunt jumps.
- **Cause:** they're read from the text IPL files once, at the first start, and a New Game clears them
  (`CPickups::ReInit`, `CStuntJumpManager::ShutdownForRestart`, `CTheCarGenerators::Init`) without reading them again.
- **Fix (from SilentPatch, MIT, by Silent):** `CFileLoader::LoadScene` keeps those lines and
  `CGame::ReInitGameObjectVariables` reads them again on a New Game; a load gets them from the save, as before.
- **Where:** `CFileLoader::LoadScene`, `CGame::ReInitGameObjectVariables`, `src/Game/Core/FileLoader_overlay.cpp`,
  `src/Game/Core/Game.cpp`.
- **PR / issue:** [#5080](https://github.com/Almamu/sa_modern/pull/5080) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The impound garages don't work

- **Symptom:** the player's last vehicle, vanished when a mission started, was never in the impound garage; aircraft
  and boats were impounded, pushing out the player's cars; being busted lost the car.
- **Cause:** clearing an area (missions, cutscenes, restarts) stored any vehicle the player had used in the nearest
  impound, helicopters, planes, trailers and boats included; a car the impound brought back while the player wasn't
  looking at the garage was removed at once by the traffic code (only hideouts were spared); and when busted the list
  of the player's vehicles was emptied just before the area clear that impounds them.
- **Fix (from SilentPatch, MIT, by Silent):** only cars and bikes are impounded, no car inside any garage is removed,
  and the busted restart keeps the list for the area clear.
- **Where:** `CWorld::ClearExcitingStuffFromArea`, `CWorld::ClearCarsFromArea`, `CCarCtrl::PossiblyRemoveVehicle`,
  `CGameLogic::Update`, `src/Game/Control/carctrl.cpp`, `src/Game/Control/gamelogic.cpp`, `src/Game/Core/World.cpp`.
- **PR / issue:** [#5086](https://github.com/Almamu/sa_modern/pull/5086) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The Tug's tow bar doesn't work and artict3 trailers don't chain

- **Symptom:** the Tug didn't hook the baggage boxes or the stairs by its tow bar, and an artict3 trailer never took
  another trailer.
- **Cause:** `CAutomobile::GetTowBarPos` takes the Tug's tow bar from `misc_a`, which its model doesn't have (its hook
  is `misc_b`); `CTrailer::GetTowBarPos` gives no tow bar when a trailer looks for a tractor, though the artict3's
  model has a hook (`misc_b`) at its back.
- **Fix (from SilentPatch, MIT, by Silent):** a vehicle with no `misc_a` tows from its `misc_b`, and an artict3 gives
  its `misc_b` as its tow bar.
- **Where:** `CAutomobile::GetTowBarPos`, `CTrailer::GetTowBarPos`, `src/Game/Vehicles/Automobile.cpp`,
  `src/Game/Vehicles/Trailer.cpp`.
- **PR / issue:** [#5126](https://github.com/Almamu/sa_modern/pull/5126) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; frame names read from the install's `gta3.img`;
  not tried in game.
- **Frame-rate related:** no.

### The firela's ladder can't be raised

- **Symptom:** the firela (the fire truck with a ladder) never moved its ladder.
- **Cause:** `CAutomobile::UpdateMovingCollision` and `PreRender` handle the firela's ladder, but
  `CAutomobile::ProcessControl` never calls `UpdateMovingCollision` for it, and the follow camera takes the stick's up
  and down for itself.
- **Fix (from SilentPatch, MIT, by Silent):** `ProcessControl` calls it for the firela (the right stick down, or Num2,
  raises the ladder), and the camera leaves the stick's up and down to the ladder, as for the other vehicles with
  moving parts.
- **Where:** `CAutomobile::ProcessControl`, the follow camera, `src/Game/Core/Camera.cpp`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5128](https://github.com/Almamu/sa_modern/pull/5128) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

## Camera

### The WASTED camera sinks into the ground

- **Symptom:** after dying, the whole WASTED sequence shows one flat colour (the fog colour: gray in rain, brown in
  the evening, teal at night) instead of the body seen from above. Reproduced with the original exe on real Direct3D 9:
  4 of 28 deaths on County General hospital's walkway.
- **Cause:** when the body comes to rest with its spine bone level with or just under the ground's collision (on a
  step or a kerb), `CCam::ProcessPedsDeadBaby`'s line from the spine to the camera 2 m above hits the ground right
  at its start (the triangle test is two-sided). The camera goes to ground level, and the rise and drift tests keep it
  there for the whole sequence, looking at what's under the world.
- **Fix:** a short line from 0.25 m above the spine down to it looks for a surface over the spine; if there is one,
  the spine position used for the camera is lifted to 0.1 m above it.
- **Where:** `CCam::ProcessPedsDeadBaby`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#4926](https://github.com/Almamu/sa_modern/pull/4926) /
  [#4741](https://github.com/Almamu/sa_modern/issues/4741).
- **Verified:** on Windows with a non-matching build and a camera logger, on the same death on the same steps: before,
  the camera stays at ground height for all 343 frames; after, it rises as in the other deaths and the body is seen
  lying on the steps.
- **Frame-rate related:** no.

### The mouse camera: vertical sensitivity, fade-ins, looking back in a car

- **Symptom:** the mouse sensitivity slider changes only the horizontal speed; the camera can't be tilted with the
  mouse during fade-ins; moving the mouse while looking behind (or left/right) in a car still moves the camera.
- **Cause:** five on-foot cameras scale the vertical movement by `m_fMouseAccelVertical`, which stays at its 0.0015
  default (the slider sets `m_fMouseAccelHorzntl`); `CCam::Process_FollowPedWithMouse` pulls the pitch back to its
  default whenever the screen fades in; `CCam::Process_FollowCar_SA`'s mouse look runs whatever the look direction.
- **Fix (from SilentPatch, MIT, by Silent; the sensitivity fix contributed to it by ThirteenAG):** the vertical axis
  uses the slider's value; the pitch reset is kept only for the script's control lock; the car camera's mouse look
  needs the camera looking forward.
- **Where:** `CCam::Process_1rstPersonPedOnPC`, `Process_FollowPedWithMouse`, `Process_M16_1stPerson`,
  `Process_Rocket`, `Process_AimWeapon`, `Process_FollowCar_SA`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5106](https://github.com/Almamu/sa_modern/pull/5106) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

---

## Timing and frame rate

PC's game was written for its frame limiter (about 25-30 fps). Several things are counted per frame, or in whole
milliseconds, and change with the frame rate. These fixes keep PC's look at 25 fps and make the rest behave the same
at any frame rate.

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

---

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
  once: a picked-up spray can lasts 20 s at 25 fps, 4 s at 140 fps, 1 s uncapped. Their damage, tag painting and
  fire-fighting a second go up with the frame rate too.
- **Cause:** `CWeapon::Fire` gives these three no firing timer, so they fire every frame they're held, each frame a
  shot (`CShotInfo`, which does the damage, paint and extinguishing) and a round of ammo.
- **Fix:** `CWeapon::FireAreaEffect` makes its shot, and `CWeapon::Fire` takes the round, only on a frame that starts
  a new 40 ms of game time: 25 a second at every rate, as at 25 fps. The spray's particles still follow the aim every
  frame.
- **Where:** `CWeapon::FireAreaEffect`, `CWeapon::Fire`, `src/Game/Weapons/Weapon.cpp`.
- **PR / issue:** [#5000](https://github.com/Almamu/sa_modern/pull/5000) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** the scene hook, CJ spraying at Grove Street, headless Linux port. Rounds a second: PC 24.3 / 29.3 /
  120 / 234 / 500 at 25 / 30 / 140 / 300 fps / uncapped; with the fix 24.3-25.0 at every rate.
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

## Visuals

### The Hydra's jet thrusters are sometimes missing

- **Symptom:** the Hydra's jet exhaust flames don't show, now and then.
- **Cause:** `CPlane::PreRender` gives each nozzle's effect the product of the plane's and the nozzle's matrices.
  `CMatrix`'s `operator*` fills the rotation and position but leaves the RenderWare flags word as the stack had it, and
  the effect copies that with the matrix. Where it held `rwMATRIXINTERNALIDENTITY`, `RwMatrixMultiply` took the
  nozzle's matrix for the identity and the thrust was drawn by the map's origin.
- **Fix (from SilentPatch, MIT, by Silent; by B1ack_Wh1te):** the product's flags are cleared before the effect gets it.
- **Where:** `CPlane::PreRender`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5049](https://github.com/Almamu/sa_modern/pull/5049) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a Hydra with its engine on in the non-matching exe: the product's flags word was stack
  garbage (3f800000, then 08f56b94) in both builds, with the identity bit clear in those runs, so the missing thrust
  itself wasn't seen; the identity shortcut is read from `RwMatrixMultiply`.
- **Frame-rate related:** no.

### A gang member's photo with the sniper rifle out shows the sniper scope

- **Symptom:** when a gang member takes a photo during a mission while the player holds the sniper rifle, the camera's
  frame is drawn wrong (the sniper scope's texture).
- **Cause:** with the script's camera effect on, `CHud::DrawCrossHairs` uses the camera's frame sizes but takes the
  texture from the player's weapon's info.
- **Fix (from SilentPatch, MIT, by Silent; by Wesser):** with the camera effect on, the camera's weapon info is used.
- **Where:** `CHud::DrawCrossHairs`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5063](https://github.com/Almamu/sa_modern/pull/5063) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not drawn.
- **Frame-rate related:** no.

### Shooting stars are black

- **Symptom:** the shooting stars of clear early-morning skies are black streaks.
- **Cause:** `CClouds::Render` draws the star as an untextured line but leaves the texture the sprites before it set,
  so the line samples it and comes out black.
- **Fix (from SilentPatch, MIT, by Silent):** the texture is unset before the star is drawn.
- **Where:** `CClouds::Render`, `src/Game/Renderer/clouds.cpp`.
- **PR / issue:** [#5070](https://github.com/Almamu/sa_modern/pull/5070) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; a headless probe didn't reach the star.
- **Frame-rate related:** no.

### Race checkpoint arrows have the wrong colours until an entry marker is shown

- **Symptom:** the arrows over race checkpoints aren't coloured right if no entry/exit marker has been seen yet.
- **Cause:** `C3dMarkers::DirectionArrowsDraw` sets the arrows' material colours, but the geometry only uses them once
  `rpGEOMETRYMODULATEMATERIALCOLOR` is set, which only `C3dMarker::AddMarker` does (an entry/exit marker).
- **Fix (from SilentPatch, MIT, by Silent):** the arrows' geometry gets the flag before they're drawn.
- **Where:** `C3dMarkers::DirectionArrowsDraw`, `src/Game/Renderer/specialfx.cpp`.
- **PR / issue:** [#5079](https://github.com/Almamu/sa_modern/pull/5079) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading; a headless probe found the flag already set by Grove Street's entry markers in both builds.
- **Frame-rate related:** no.

### The weapon icon vanishes on the jet pack (and in aircraft) while a crosshair shows

- **Symptom:** the HUD's weapon icon disappears while flying the jet pack or aiming from an aircraft, whenever a
  crosshair is drawn.
- **Cause:** `CHud::DrawCrossHairs` turned the depth writes off at its start and back on at its end, so the rest of
  the HUD drew with them on. With the depth test off and writes on, RenderWare's D3D9 driver turns the depth buffer on
  (compare ALWAYS), and the weapon icon, a sprite at the depth of a point 1 unit away, is clipped once the camera's near
  clip is past 1 (2 on the jet pack, up to 5 in aircraft). The Linux port's own clip of the same sprite was
  [#4940](https://github.com/Almamu/sa_modern/pull/4940).
- **Fix (from SilentPatch, MIT, by Silent):** the crosshairs leave the depth writes as the HUD set them (off).
- **Where:** `CHud::DrawCrossHairs`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5092](https://github.com/Almamu/sa_modern/pull/5092) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, the scene hook with an M4, the script's crosshair on and the icon's near clip at 2: the
  depth writes were on at the icon and the icon missing in PC's build; off and drawn with `--fixes`.
- **Frame-rate related:** no.

### Peds and vehicles get no directional light; the rainy countryside evening is red

- **Symptom:** cars and peds look flat (no sunlight on them; a white car looks cream), and the rainy countryside
  weather at 8PM has a red tint.
- **Cause:** `CTimeCycle::Initialise` reads 52 values a line from timecyc.dat, the last the directional light
  multiplier, but PC's file has 51 on every line, so the multiplier kept whatever was on the stack (0 in our build).
  It was also stored in a byte before being scaled by 100, dropping any fraction. And the RAINY_COUNTRYSIDE 8PM line
  has one value where the ambient colour's three belong, so every value after it was read two places early.
- **Fix (from SilentPatch, MIT, by Silent):** the multiplier is scaled before it's stored. The file's own two bugs, the
  missing multiplier and the short 8PM line, are now [data fixes](#timecycdat-has-no-light-multiplier-and-a-broken-rainy-countryside-evening-data-fix)
  in the shipped timecyc.dat. Until then (#5094) the code defaulted the multiplier to 1.0 and read a line three or more
  values short again without its first value, with the previous line's ambient colour; that goes with
  [#5545](https://github.com/Almamu/sa_modern/pull/5545).
- **Where:** `CTimeCycle::Initialise`, `src/Game/Core/Init_overlay.cpp`.
- **PR / issue:** [#5094](https://github.com/Almamu/sa_modern/pull/5094) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a probe logging the loaded table: every multiplier 0 and the 8PM line shifted in PC's
  build, every multiplier 100 and the line right with `--fixes`; grove-hud's car and CJ lit by the sun with `--fixes`.
- **Frame-rate related:** no.

### Lights on vehicles come and go with their materials

- **Symptom:** a nearby light (headlights, a fire) lights some of a car's parts and not others, or flickers on it.
- **Cause:** for each mesh with a specular map, `CCustomCarEnvMapPipeline::CustomPipeRenderCB` set its specular light
  as D3D9 device light 1, which RenderWare had given one of the atomic's own lights (the first extra directional, the
  game's stand-in for a nearby point light), and switched light 1 off after the mesh, so it stayed off for the rest of
  the atomic's meshes. The Linux port's copy of the pipeline does the same on purpose.
- **Fix (from SilentPatch, MIT, by Silent):** the specular light is device light 8, past every light RenderWare
  numbers; the port keeps RenderWare's light 1 on.
- **Where:** `CCustomCarEnvMapPipeline::CustomPipeRenderCB`, `src/Game/Pipes/MBR/CustomCarEnvMapPipeline.cpp`;
  `PortPipeSetSpecular`, `port/linux/renderer/glue/rwmbr_custompipes.cpp`.
- **PR / issue:** [#5097](https://github.com/Almamu/sa_modern/pull/5097) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only (RenderWare's light numbering and caches, and the pipeline's calls); not drawn.
- **Frame-rate related:** no.

### Wet roads don't reflect lights

- **Symptom:** in the rain, the roads never show the reflections of street lights and car lights.
- **Cause:** `CCoronas::RenderReflections` passes `RwIm2DGetNearScreenZ()` (0 on D3D9) as each reflection sprite's
  distance, and `CSprite::RenderBufferedOneXLUSprite` divides by it, so the sprites got an infinite screen z.
- **Fix (from SilentPatch, MIT, by Silent):** the reflections are drawn at a distance of 1, as the HUD's sprites are.
- **Where:** `CCoronas::RenderReflections`, `src/Game/Renderer/Coronas.cpp`.
- **PR / issue:** [#5099](https://github.com/Almamu/sa_modern/pull/5099) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, rain at night with the roads forced wet and a probe working out each reflection
  sprite's screen z: -inf for every one in PC's build, 0.70-0.90 with `--fixes` (the reflections were off the frame,
  so the frames don't show them).
- **Frame-rate related:** no.

### The Hunter's interior vanishes through its glass door

- **Symptom:** looking at a Hunter from its right side, the cockpit's interior disappears behind the glass door.
- **Cause:** the Hunter's left front door opens upwards like the Rustler's, but the helicopters' frame table marks
  door_lf a left-side part, so `CVisibilityPlugins` sorts it as if it were on the far side of the body when seen from
  the right.
- **Fix (from SilentPatch, MIT, by Silent):** for vehicles with the Rustler's animations, door_lf's atomics lose the
  left-side flag when the model is set up.
- **Where:** `CVehicleModelInfo::SetClump`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5100](https://github.com/Almamu/sa_modern/pull/5100) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a Hunter seen from its right side: the cockpit glass is flat grey in PC's build, and the seats
  and instruments show through it with `--fixes`.
- **Frame-rate related:** no.

### The "streaming memory bug": ped animation artefacts with high memory use

- **Symptom:** with a large streaming memory setting or a long session, new peds and objects can appear with skewed
  bones for a moment.
- **Cause:** `CClumpModelInfo::CreateInstance` sets up a skinned clump's dummy animation with
  `RtAnimInterpolatorSetCurrentAnim`, which writes two key frame pointers at each interpolated frame's start; the
  animation blending's frames have no room for them, so the pointers land on the rotation's x and y. Low heap addresses
  read as tiny floats; higher ones skew the rotation.
- **Fix (from SilentPatch, MIT, by Silent):** each frame is interpolated again after `SetCurrentAnim`, so the frames
  keep the identity rotation (what SilentPatch's link-less copy of `SetCurrentAnim` leaves).
- **Where:** `CClumpModelInfo::CreateInstance`, `src/Game/ModelInfo/ClumpModelInfo.cpp`.
- **PR / issue:** [#5101](https://github.com/Almamu/sa_modern/pull/5101) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off, the ports' own `GTA_PORT` reset from #4843 taken out):
  a new ped clump's rotations are up to 4.9e19 off the identity without the fix (the heap's addresses as floats), the
  identity with it.
- **Frame-rate related:** no.

### Car windows vanish from inside when the lights are on

- **Symptom:** with a car's headlights on, its windows can't be seen from inside the car.
- **Cause:** `CVehicle::DoHeadLightBeam`, drawn from the car's `Render` before its windows (`RenderAlphaAtomics`),
  ended by setting fixed render states, the cull mode back to cull-back among them, where the car is drawn with culling
  off: the windows lost their back faces.
- **Fix (from SilentPatch, MIT, by Silent):** the beam puts back the states it changed as they were.
- **Where:** `CVehicle::DoHeadLightBeam`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5113](https://github.com/Almamu/sa_modern/pull/5113) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car with its lights forced on at night: the cull mode at its windows was cull-back in
  PC's build and cull-none with `--fixes`. The inside view wasn't drawn.
- **Frame-rate related:** no.

### Vehicle lights go dark after they were first lit

- **Symptom:** once a car's lights have been on, its light glass looks dark when they're off.
- **Cause:** `CVehicleModelInfo::SetEditableMaterialsCB` saved only the first of a lit light material's three surface
  properties (ambient) before replacing all three, so the reset after the draw left its diffuse at 0.
- **Fix (from SilentPatch, MIT, by Silent):** the specular and diffuse are saved and restored too.
- **Where:** `CVehicleModelInfo::SetEditableMaterialsCB`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5114](https://github.com/Almamu/sa_modern/pull/5114) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car with its lights forced on: the light material's diffuse before each draw was 0.00
  in PC's build and 1.00 with `--fixes`.
- **Frame-rate related:** no.

### Weapons are invisible through a car window, and a held weapon lights other objects

- **Symptom:** a ped's weapon can't be seen through a vehicle's window; some objects drawn after a ped holding a weapon
  are lit wrongly.
- **Cause:** `CPed::Render` only queued the ped; `CVisibilityPlugins::RenderWeaponPedsForPC` drew every weapon after
  the whole scene, behind the windows' depth, and set up each ped's lighting without removing it.
- **Fix (from SilentPatch, MIT, by Silent):** the weapon is drawn with the ped, under its lighting; the late pass draws
  only muzzle flashes and removes each ped's lighting after its own.
- **Where:** `CPed::Render`, `src/Game/Peds/Ped.cpp`; `CVisibilityPlugins::RenderWeaponPedsForPC`,
  `src/Game/RwStuff/VisibilityPlugins.cpp`.
- **PR / issue:** [#5115](https://github.com/Almamu/sa_modern/pull/5115) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, CJ with an M4 at night: the directional light was left on after the weapon pass in PC's
  build and off with `--fixes`; the M4 is drawn in both. A weapon behind a window wasn't drawn.
- **Frame-rate related:** no.

### Parts that fly off a car are black, unlit and one-sided

- **Symptom:** a bonnet, boot or door knocked off a car is black (or dark green) instead of the car's colour, and
  vanishes from behind.
- **Cause:** `CObject::Render` set the car's colours on the model info but never applied them to the part's
  materials, drew it with back faces culled, and the part had no `bLightObject`, so no lights were set up for it.
- **Fix (from SilentPatch, MIT, by Silent):** the part's materials get the car's colours for the draw, culling is off
  around it, and `SpawnFlyingComponent` makes it a lit object.
- **Where:** `CObject::Render`, `src/Game/Objects/Object.cpp`; `CAutomobile::SpawnFlyingComponent`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5116](https://github.com/Almamu/sa_modern/pull/5116) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a red car's bonnet spawned as a flying part: placeholder green-black and culled in PC's
  build, red, unculled and lit with `--fixes` (frames and probe).
- **Frame-rate related:** no.

### Blown-up cars keep their colour and shine

- **Symptom:** at Visual FX quality High and up, a burnt-out wreck still shows its paint colour and shines.
- **Cause:** the car pipeline skips a wreck's environment maps but not its specular pass at High and up, and the
  specular light (ambient 0.75) lit the wreck far above its scorched darkness.
- **Fix (from SilentPatch, MIT, by Silent):** a scorched wreck gets no specular pass.
- **Where:** `CCustomCarEnvMapPipeline::CustomPipeRenderCB`, `src/Game/Pipes/MBR/CustomCarEnvMapPipeline.cpp`, and
  the Linux port's copy.
- **PR / issue:** [#5118](https://github.com/Almamu/sa_modern/pull/5118) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car blown up at FX quality High: its meshes got the specular pass in PC's build and
  none with `--fixes`; the wreck is darker in the frame.
- **Frame-rate related:** no.

---

### Car paint glows at night once the sunlight is fixed

**Symptom (with the fixes on):** a white car at 23:00 glows bright white. **Cause:** PC's vehicle specular light (`CClouds::RenderHorizon`'s `specularLight`) carries 0.75 ambient and 0.25 diffuse on top of its highlight, which stood in for the directional sunlight cars never got on PC (the timecycle's multiplier was 0, fixed in #5094); with that fixed, the paint is lit twice. **Fix (from SilentPatch, by aap; `GTA_FIXES`, #5123):** the specular light adds only its highlight, in PC's pipeline and the port's copy. **Checked:** under wine, the night scene's white Infernus goes from glowing white to grey.

### A fence hides its own model's floor and walls behind the mesh

- **Symptom:** looking through a chain-link fence, parts of the same building behind it (a footbridge's floor, ramp
  and frames, a house's walls) are missing behind the strands, and the tracks, ground or sky that were drawn earlier
  show through instead. It's worst up close, where the strands are magnified and their soft edges wide. Seen on the
  caged footbridge over the tracks near Unity Station, Los Santos (`lasbrid1_LAS`), and at fences in front of houses.
- **Cause:** a model's meshes are drawn in the order of its DFF's mesh list. The footbridge's has the fence
  (`lasjmfence1`, a soft-edged alpha mask) second of six, before the walkway's concrete, floor and ramps. The fence's
  texels between the alpha test's reference and opaque write depth, so the meshes drawn after them fail the depth test
  behind every strand. RenderWare's own mesh builder puts translucent materials last (`SortPolygons`), but a streamed
  DFF keeps the exporter's order. The original exe draws it the same.
- **Fix:** each atomic model's meshes are put in the builder's order once, as the model is set up: solid materials
  first, translucent ones (a raster format with alpha, or material alpha below 255) after, each group keeping its
  order.
- **Where:** `CAtomicModelInfo::SetAtomic` and its helper, `src/Game/ModelInfo/AtomicModelInfo.cpp`.
- **PR / issue:** [#5422](https://github.com/Almamu/sa_modern/pull/5422) /
  [#5421](https://github.com/Almamu/sa_modern/issues/5421).
- **Verified:** with the scene hook on the footbridge, D3D9 (the non-matching exe under wine) and the Linux port's
  Vulkan drew the same cut-away frames before the fix; after it, the frames and parapet behind the mesh are whole, in
  D3D9, Vulkan and Metal (3456x2234, the user's settings). Top: Vulkan at noon; bottom: Metal at night.

  ![before](images/fence-mesh-order-before.png) ![after](images/fence-mesh-order-after.png)
- **Frame-rate related:** no.

### A clip's last bullet has no muzzle flash

- **Symptom:** every shot of a gun shows a muzzle flash except the one that empties the clip.
- **Cause:** `CTaskSimpleUseGun::FireGun` shows the flash only when the weapon's state after `CWeapon::Fire` is
  "firing", and the shot that empties a clip leaves it "reloading".
- **Fix (from SilentPatch, MIT, by Silent):** the flash follows `Fire`'s result: whether the gun fired.
- **Where:** `CTaskSimpleUseGun::FireGun`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5047](https://github.com/Almamu/sa_modern/pull/5047) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The health triangle over a recruitable ped points the wrong way

- **Symptom:** aiming at a Grove Street member CJ can recruit shows the health triangle pointing up, like any ped,
  while aiming at a Ballas member shows it upside down, the recruitable peds' marker.
- **Cause:** `CPlayerPed::DrawTriangleForMouseRecruitPed` turns the triangle over for ped type `PEDTYPE_GANG1` (the
  Ballas), where every other recruiting test takes `PEDTYPE_GANG2` (Grove Street).
- **Fix (from SilentPatch, MIT, by Silent):** the triangle is turned over for `PEDTYPE_GANG2`.
- **Where:** `CPlayerPed::DrawTriangleForMouseRecruitPed`, `src/Game/Peds/PlayerPed.cpp`.
- **PR / issue:** [#5056](https://github.com/Almamu/sa_modern/pull/5056) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Dirty cars never get clean

- **Symptom:** a car's dirt never changed: washing (rain, water) or a respray left it as dirty as its model's texture.
- **Cause:** `CCarFXRenderer::RemapDirt` gives a model's dirt materials (`CVehicleModelInfo::m_aDirtMaterials`) the
  texture of the vehicle's dirt level before each render, but PC's `FindEditableMaterialList` never fills that list.
- **Fix (from SilentPatch, MIT, by Silent):** `FindEditableMaterialList` collects the model's and its extras'
  "vehiclegrunge256" materials, as Android's does (32 slots; the stock models have 27 at most), and `RemapDirt` goes
  through all of them.
- **Where:** `CVehicleModelInfo::FindEditableMaterialList`, `CCarFXRenderer::RemapDirt`,
  `src/Game/ModelInfo/VehicleModelInfo.cpp`, `src/Game/Pipes/CarFXRenderer.cpp`.
- **PR / issue:** [#5074](https://github.com/Almamu/sa_modern/pull/5074) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### Every car of a model has the same number plate; bikes have none

- **Symptom:** all the cars of a model showed the same plate text; a script's or car generator's custom plate was
  dropped when the model wasn't loaded yet, and showed on only one of a model's plate materials; bikes never showed a
  plate of their own.
- **Cause:** `CVehicleModelInfo::SetCarCustomPlate` puts one random plate on the model's "carplate" material when it
  loads and keeps only the last such material, which `CVehicle::CustomCarPlate_TextureCreate` hands every vehicle
  without a custom plate; `CustomCarPlatingAvailable` (needed to take a custom plate) is false until the model is
  loaded; `SetupRender`/`ResetAfterRender` swap the plate on cars only.
- **Fix (from SilentPatch, MIT, by Silent):** each vehicle makes its own plate (the custom text, or a random one), and
  while it renders, any vehicle's every "carplate" material shows it and every "carpback" its design.
- **Where:** `CVehicleModelInfo::SetCarCustomPlate`, `CVehicle::CustomCarPlate_TextureCreate`,
  `SetupRender`/`ResetAfterRender`, `src/Game/ModelInfo/VehicleModelInfo.cpp`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5084](https://github.com/Almamu/sa_modern/pull/5084) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### extra6 is never picked; asked-for extras carry over (lightless taxis, bikes without engines)

- **Symptom:** a model whose extras rule is "any" never showed its sixth extra; after a stored car or a script asked
  for extras for a model without any, the next taxi could come without its roof light, or a bike without its engine.
- **Cause:** `COMPRULE_ANY` picks with `GetRandomNumberInRange(0, 5)`, which is 0 to 4; and
  `CVehicleModelInfo::CreateInstance` uses up `SetComponentsToUse`'s request only for a model with extras, so it
  stayed for the next vehicle that has some.
- **Fix (from SilentPatch, MIT, by Silent):** the pick covers all six extras, and a model without extras clears the
  request too.
- **Where:** `CVehicleModelInfo::ChooseComponent`, `CreateInstance`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5085](https://github.com/Almamu/sa_modern/pull/5085) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### LODs show far too early with an RC vehicle (Supply Lines)

- **Symptom:** driving an RC vehicle (as in "Supply Lines...") with CJ outside the main map, the world shows its
  low-detail models up close.
- **Cause:** `CRenderer::ConstructRenderList` scales the LOD distances by the camera's height and decides whether the
  player is in the sky only when the player is in the main map, and takes CJ for the player even when the camera
  follows his RC vehicle.
- **Fix (from SilentPatch, MIT, by Silent):** a remote-controlled vehicle is taken in CJ's place for those tests.
- **Where:** `CRenderer::ConstructRenderList`, `src/Game/Core/Renderer.cpp`.
- **PR / issue:** [#5088](https://github.com/Almamu/sa_modern/pull/5088) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The world flickers looking down at a high draw distance

- **Symptom:** looking down from high up at a high draw distance, buildings and objects flicker.
- **Cause:** `CStreaming`'s list of the buildings and objects that have their RenderWare object held 1000; with more
  in view, making one's object deleted another's still in view, which came back a frame later.
- **Fix (from SilentPatch, MIT, by Silent):** the list holds 1250.
- **Where:** `NUM_RW_OBJECT_INSTANCES`, `CStreaming::Init2`, `src/Game/Renderer/Streaming.h`.
- **PR / issue:** [#5089](https://github.com/Almamu/sa_modern/pull/5089) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Shadows and lights on objects rotated about X land on them

- **Symptom:** on a map object tilted about its X or Y axis (a ramp, a slanted roof or deck), shadows and the light
  patches drawn like them land beside the surface or float above or under it.
- **Cause:** `CShadows::CastShadowEntityXY` takes the shadow's cut polygon back to the world with only the object's
  right and forward vectors' x and y, and adds its height unturned, which is the inverse only for an object turned
  about Z.
- **Fix (from SilentPatch, MIT, by Silent):** the points go back through the object's whole matrix.
- **Where:** `CShadows::CastShadowEntityXY`, `src/Game/Renderer/Shadows.cpp`.
- **PR / issue:** [#5112](https://github.com/Almamu/sa_modern/pull/5112) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The glow under fires and pickups shows

- **Symptom:** the coloured light on the ground under a fire and under a pickup never shows on PC.
- **Cause:** those are additive shadows stored with a brightness, the vertices' alpha, of 0, and `RenderScene` draws
  the static and stored shadows with the alpha test on (`CShadows` sets its reference to 0), so every pixel of them is
  thrown away.
- **Fix (from SilentPatch, MIT, by Silent):** `RenderScene` draws the static and stored shadows with the alpha test
  off, and puts it back after them.
- **Where:** `RenderScene`, `src/Game/Core/Main.cpp`.
- **PR / issue:** [#5117](https://github.com/Almamu/sa_modern/pull/5117) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The parachute keeps its skin pipeline (its animations show)

- **Symptom:** the parachute doesn't animate: it's drawn rigid, in its bind pose.
- **Cause:** at load `CCustomBuildingRenderer::AtomicSetup` gives any atomic whose geometry has the day-night extra
  vertex colours the day-night building pipeline, replacing a skinned atomic's skin pipeline.
- **Fix (from SilentPatch, MIT, by Silent):** an atomic with the skin plugin's pipeline keeps it.
- **Where:** `CCustomBuildingRenderer::AtomicSetup`, `src/Game/Pipes/CustomBuildingRenderer.cpp`.
- **PR / issue:** [#5119](https://github.com/Almamu/sa_modern/pull/5119) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### Model frames named with a typo aren't found (DFT-30 wheel, Dumper suspension, Uranus tail lights, boat radars)

- **Symptom:** the DFT-30 had no middle left wheel, the Dumper's suspension didn't move, the Uranus's tail light
  coronas lit up inside the car, the Predator's and Tropic's radars didn't turn, the Dodo's elevator didn't move (and
  the Sweeper's brushes couldn't be animated).
- **Cause:** the vehicle frame tables name `wheel_lm_dummy`, `transmission_f`/`_r`, `taillights`/`taillights2`,
  `misc_a`/`misc_b`, `boat_moving_hi` and `elevator_r`, but those models' frames are `wheel_lm`, `transmision_f`/`_r`,
  `tailights`/`tailights2`, `misca`/`miscb`, `boat_moving` and `elevator`, and
  `CClumpModelInfo::FindFrameFromNameWithoutIdCB` compares the names exactly (case aside).
- **Fix (from SilentPatch, MIT, by Silent):** the compare also accepts those model names for the table's.
- **Where:** `CClumpModelInfo::FindFrameFromNameWithoutIdCB`, `src/Game/ModelInfo/ClumpModelInfo.cpp`.
- **PR / issue:** [#5120](https://github.com/Almamu/sa_modern/pull/5120) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; frame names read from the install's `gta3.img`;
  not tried in game.
- **Frame-rate related:** no.

### Moving parts never move (Phoenix scoop, Sweeper brushes, Newsvan dish, plane flaps); engine parts turn with the engine off

- **Symptom:** the Phoenix's hood scoop, the Sweeper's brushes, the Newsvan's dish, the Beagle's second elevator half
  and the Stuntplane's upper ailerons never moved; BF Injection's, Bandito's and Hotknife's engine parts kept turning
  with the engine off.
- **Cause:** `CAutomobile::PreRender` and `CPlane::PreRender` have no code for those frames, and the engine parts'
  rotation is the time step whether the engine runs or not.
- **Fix (from SilentPatch, MIT, by Silent):** the scoop opens with the throttle and flutters, the brushes turn (engine
  on) and the dish turns round; the Beagle's `gear_l` frame and the Stuntplane's `misc_a`/`misc_b` copy the rotation
  of `elevator_r` and the ailerons; the engine parts' step is 0 with the engine off.
- **Where:** `CAutomobile::PreRender`, `CPlane::PreRender`, `src/Game/Vehicles/Automobile.cpp`,
  `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5121](https://github.com/Almamu/sa_modern/pull/5121) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### Weapons and the jetpack cast shadows

- **Symptom:** a ped's shadow has empty hands, and CJ's has no jetpack.
- **Cause:** `CRealTimeShadow::Update` renders only the ped's own clump into the shadow camera; the weapon and the
  jetpack are clumps of their own, drawn later.
- **Fix (from SilentPatch, MIT, by Silent):** `CShadowCamera::Update` takes the ped and also draws its weapon (where
  `CPed::Render` would draw it, placed on its bone as `RenderWeaponPedsForPC` does, both guns of a pair) and its
  jetpack.
- **Where:** `CShadowCamera::Update`, `CRealTimeShadow::Update`, `src/Game/Renderer/RealTimeShadow.cpp`.
- **PR / issue:** [#5122](https://github.com/Almamu/sa_modern/pull/5122) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The Rhino has no lights

- **Symptom:** the Rhino never showed its headlights, tail lights, coronas or beams.
- **Cause:** `CAutomobile::PreRender` (`DoVehicleLights`) and `CAutomobile::Render` (`DoHeadLightBeam`) leave out
  `MODEL_RHINO`, a III/Vice City leftover, though SA's Rhino model has its light positions.
- **Fix (from SilentPatch, MIT, by Silent; contributed by rx):** the Rhino isn't left out.
- **Where:** `CAutomobile::PreRender`, `CAutomobile::Render`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5124](https://github.com/Almamu/sa_modern/pull/5124) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The credits scale to the resolution

- **Symptom:** at a higher resolution the credits are small and packed together, the roll takes longer, and
  lines appear and vanish 20 pixels inside the screen's edges.
- **Cause:** `CCredits::PrintCreditText` places and sizes the lines in pixels with numbers made for 640 x 448, and
  draws a line only between 20 pixels from the top and 20 above the bottom.
- **Fix (from SilentPatch, MIT, by Silent):** the lines are laid out on the 640 x 448 screen and scaled when printed
  (font scale, position, the shadow's offset), and a line shows from 20 under the bottom edge to 1 from the top.
- **Where:** `CCredits::PrintCreditText`, `CCredits::RenderCredits`, `src/Game/Renderer/credits_overlay.cpp`.
- **PR / issue:** [#5125](https://github.com/Almamu/sa_modern/pull/5125) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The heat haze and the underwater ripple scale to the resolution

- **Symptom:** after a change of resolution in the menu the heat haze keeps the old resolution's size; under water,
  the ripple has more, finer waves the higher the resolution.
- **Cause:** `CSettings__SetCurrentVideoMode` sets the post effects up before the new size is in `RsGlobal`, and
  `CPostEffects::HeatHazeFXInit` does nothing while the haze's type is unchanged; `UnderWaterRipple`'s sine runs over
  the screen's rows in pixels.
- **Fix (from SilentPatch, MIT, by Silent):** the size is set first and the haze's type forgotten, so it's set up again
  for the new size; the ripple's frequency is scaled by 480 over the screen's height.
- **Where:** `CSettings__SetCurrentVideoMode` (`src/Game/win/osw.cpp`, and the Linux port's
  `port/linux/platform/osw_linux.cpp`), `CPostEffects::Render` (`src/Game/Renderer/PostEffects.cpp`).
- **PR / issue:** [#5127](https://github.com/Almamu/sa_modern/pull/5127) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### Dual rear wheels don't show

- **Symptom:** vehicles with dual rear wheels in their handling (the Yosemite, the Tanker and others) showed single
  ones.
- **Cause:** `CVehicleModelInfo::PreprocessHierarchy` sets the extra wheel's matrix to the identity and then moves it,
  but leaves it marked as the identity (`rwMATRIXINTERNALIDENTITY`), so RenderWare skips the move and draws it inside
  the other wheel; trailers also got only their rear wheels doubled.
- **Fix (from SilentPatch, MIT, by Silent):** the mark is cleared after the move (`RwMatrixUpdate`), and a trailer
  with the flag has all its wheels doubled.
- **Where:** `CVehicleModelInfo::PreprocessHierarchy`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5130](https://github.com/Almamu/sa_modern/pull/5130) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The HUD's sprites and texts scale to the resolution

- **Symptom:** at a higher resolution the lens flares, the heat-seeker's lock-on, the gamepad's aiming triangles and
  the co-op crosshairs are small; the mission title and Mission Passed stay longer on wider screens (4.3 s more at
  1920 wide); a text box's background hugs its text; after a script drew text, the radio station's name could wrap.
- **Cause:** `CCoronas::Render` and `CWeaponEffects::Render` size those sprites in pixels; `CHud`'s big messages
  wait for a cut slide-in to cross the screen in pixels; `CFont::GetTextRect` pads by 4 pixels;
  `CAERadioTrackManager::DisplayRadioStationName` sets no centre size.
- **Fix (from SilentPatch, MIT, by Silent; the text padding contributed there by Wesser):** the sizes and the padding
  are scaled by the HUD's scale (the gamepad's triangles by the height), the slide-in crosses the 640-wide screen,
  and the radio name is centred on the screen's width.
- **Where:** `CCoronas::Render` (`src/Game/Renderer/Coronas.cpp`), `CWeaponEffects::Render`
  (`src/Game/Weapons/WeaponEffects.cpp`), `CHud::DrawMissionTitle`, `CHud::DrawSuccessFailedMessage`
  (`src/Game/FrontEnd/hud.cpp`), `CFont::GetTextRect` (`src/Game/Renderer/font.cpp`),
  `CAERadioTrackManager::DisplayRadioStationName` (`src/Game/Audio/AERadioTrackManager.cpp`).
- **PR / issue:** [#5131](https://github.com/Almamu/sa_modern/pull/5131) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The Quadbike: no wind on CJ's clothes, handlebars turning on their own

- **Symptom:** riding a Quadbike, the wind didn't move CJ's clothes, and at low speed its handlebars turned when CJ's
  hands didn't.
- **Cause:** `CPed::PreRenderAfterTest` flaps the clothes on bikes and open-top cars only, and the Quadbike is
  neither; `CBike::ProcessRiderAnims` eases the steering lean (which turns the Quadbike's handlebars) towards full
  steer while the walk-back, drive-by or standstill animations have blended the steering ones out.
- **Fix (from SilentPatch, MIT, by Silent; contributed by Wesser):** the Quadbike counts for the wind, and the
  steering lean is 0 while those animations are on or under the foot-down speed.
- **Where:** `CPed::PreRenderAfterTest`, `CBike::ProcessRiderAnims`, `src/Game/Peds/Ped.cpp`,
  `src/Game/Vehicles/Bike.cpp`.
- **PR / issue:** [#5132](https://github.com/Almamu/sa_modern/pull/5132) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The radio change moves CJ's whole body, and plays in the Kart

- **Symptom:** changing the radio station, CJ's whole body snapped to an ordinary car seat's pose in low cars, trucks,
  standing boats and with the pro driving animations, and in the Kart he reached for a radio it doesn't have.
- **Cause:** `CVehicle::ProcessDrivingAnims` blends in `ANIM_STD_CAR_RADIO`, a whole body animation, for every
  vehicle.
- **Fix (from SilentPatch, MIT, by Silent; contributed by Wesser, improved by B1ack_Wh1te):** no radio animation in
  the Kart; elsewhere it moves only the head and the right arm and hand, and on a standing boat it isn't added to the
  standing pose.
- **Where:** `CVehicle::ProcessDrivingAnims`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5134](https://github.com/Almamu/sa_modern/pull/5134) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### A ped jumps at a van's rear doors; CJ sinks into a bike jumped on from the front

- **Symptom:** a ped getting into a van's back moved sideways as the door animation started; CJ getting on a bike from
  the front sank into it.
- **Cause:** `CCarEnterExit::GetPositionToOpenCarDoor` tests the van's animation group against 101, `ANIM_VEH_VAN`'s
  own number, where the handling's group counts from `ANIM_VEH_STD` (the van's is 13), so it kept the seat offset the
  line-up during the animation leaves out; `CTaskUtilityLineUpPedWithCar::GetLocalPositionToOpenCarDoor` adds the
  front animation's height offset where the walk-up position takes it off.
- **Fix (from SilentPatch, MIT, by Silent; contributed by B1ack_Wh1te):** the van test compares `ANIM_VEH_STD` + the
  group with `ANIM_VEH_VAN`, and the front line-up takes the height offset off.
- **Where:** `CCarEnterExit::GetPositionToOpenCarDoor`, `CTaskUtilityLineUpPedWithCar::GetLocalPositionToOpenCarDoor`,
  `src/Game/Task/TaskCarUtils.cpp`.
- **PR / issue:** [#5135](https://github.com/Almamu/sa_modern/pull/5135) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### A car's rear left light ignores its own damage

- **Symptom:** smashing a car's rear left corner leaves its left tail and brake light working; smashing the rear
  right corner puts out both tail lights.
- **Cause:** `CVehicle::DoVehicleLights` tests the right tail light's damage status for the rear left light too.
- **Fix (from SilentPatch, MIT, by Silent):** the rear left light tests `LEFT_TAIL_LIGHT`.
- **Where:** `CVehicle::DoVehicleLights`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5291](https://github.com/Almamu/sa_modern/pull/5291) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 for the Linux port); in the headless Linux port with the
  scene hook, a probe smashing one tail light of a lit car at night: PC keeps both lit for the left and puts out both
  for the right, the fix puts out only the smashed side's. The panel-to-light mapping was read in
  `CDamageManager::ApplyDamage`. Not seen on screen.
- **Frame-rate related:** no.

### The moon has no phases

- **Symptom:** the moon is always full, every night of the month.
- **Cause:** `CClouds::Render` draws the moon in three steps: it marks the moon's square in the frame's alpha, takes away the alpha where the Earth's shadow is with a moving mask (particle.txd's `lunar`), and draws the moon only where alpha is left. The mask was blended additively, so it took nothing away.
- **Fix (from SilentPatch, MIT, by Silent; by aap):** the mask replaces the frame's alpha and writes no colour (D3D9's colour write mask), with no alpha test. Needs 32-bit colour. The Linux, macOS and clang-built ports' renderer (RWMBR) gained a colour write mask (`rqColorWriteMask`) for it.
- **Where:** `CClouds::Render`, `src/Game/Renderer/clouds.cpp`; RWMBR's `barstate.cpp` and its GL ES 2, Vulkan and Metal state; `port/linux/stubs/render_null.cpp`.
- **PR / issue:** [#5300](https://github.com/Almamu/sa_modern/pull/5300) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** in the Linux port (Vulkan, lavapipe): a crescent on day 10 and the other phase on day 20, against a full moon without `GTA_FIXES`. The D3D9 exe was built with the fix but not run.
- **Frame-rate related:** no.

---

## Audio

### A user track at another sample rate stays silent

- **Symptom:** in the MP3 player (user tracks), a track at a different sample rate from the one before never plays:
  the player stays silent on it.
- **Cause:** `CAEStreamingChannel::Service` stops the buffer with a 35 ms smooth fade before switching, and the fade
  ends after the next track's `Play`, so it stops the new track.
- **Fix:** the fade is cancelled and the buffer (which only holds silence then) is stopped at once.
- **Where:** `CAEStreamingChannel::Service`, `src/Game/Audio/AEStreamingChannel.cpp`.
- **PR / issue:** [#4704](https://github.com/Almamu/sa_modern/pull/4704) /
  [#4696](https://github.com/Almamu/sa_modern/issues/4696).
- **Verified:** headless Linux build recording the audio output, with test tones at 44100, 22050 and 48000 Hz: before,
  22050 to 48000 went silent for good; after, 48 of 48 rate changes played the next track in full.
- **Frame-rate related:** no.

### The MP3 player goes silent after a play mode change

- **Symptom:** after changing the user track play mode (to or from sequential), the MP3 player can restart the track
  or go silent.
- **Cause:** when the play mode change and a track concatenation are handled in the same frame,
  `CAERadioTrackManager::CheckForTrackConcatenation` queues from the third track ID, leaving no next track. The stream
  thread prepares the playing track again, and the radio never plays it.
- **Fix:** the concatenation queues from the next track again.
- **Where:** `CAERadioTrackManager::CheckForTrackConcatenation`, `src/Game/Audio/AERadioTrackManager.cpp`.
- **PR / issue:** [#4705](https://github.com/Almamu/sa_modern/pull/4705) /
  [#4697](https://github.com/Almamu/sa_modern/issues/4697).
- **Verified:** headless Linux build: from Audio Setup, 13 of 24 runs went wrong without the fix and 0 of 54 with it;
  from a car's radio, both runs that hit the case stalled without the fix and none of 4 with it.
- **Frame-rate related:** no.

### WAV user tracks swap channels or stop early

- **Symptom:** a WAV user track can play with its left and right channels swapped, and the track after it can stop
  after about 4.5 seconds.
- **Cause:** `CAEWaveDecoder::SetCursor` rounds a seek to a whole 16-bit sample instead of a whole stereo frame, so
  half the start offsets land in the middle of a frame. A track concatenated after it in the same read comes up 2 bytes
  short, which is taken for the stream's end.
- **Fix:** the position moves back to the start of its stereo frame.
- **Where:** `CAEWaveDecoder::SetCursor`, `src/Game/Audio/AEWaveDecoder.cpp`.
- **PR / issue:** [#4706](https://github.com/Almamu/sa_modern/pull/4706) /
  [#4702](https://github.com/Almamu/sa_modern/issues/4702).
- **Verified:** headless Linux build with an Ogg and a WAV track: before, 2 of 16 runs came up short and starved;
  after, 0 of 24.
- **Frame-rate related:** no.

### MP3 user tracks don't play without QuickTime

- **Symptom:** with QuickTime not installed and the automatic media scan on, `.mp3` user tracks are skipped. A scan
  started from the menu makes them play.
- **Cause:** without QuickTime, `InitializeUtrax` moves `.mp3` to Windows Media. But the automatic scan at start-up
  runs before `InitializeUtrax`, so it records each `.mp3` as a QuickTime file, and `CreateDecoder` refuses it.
- **Fix:** when QuickTime isn't there, `CreateDecoder` takes a QuickTime-typed track's type again from its extension:
  `.mp3` goes to Windows Media; `.aac`, `.m4a` and `.mov` are still refused.
- **Where:** `CUserTracksStuff::CreateDecoder`, `src/Game/Audio/AEUserRadioTrackManager.cpp`.
- **PR / issue:** [#4859](https://github.com/Almamu/sa_modern/pull/4859) /
  [#4857](https://github.com/Almamu/sa_modern/issues/4857).
- **Verified:** on Windows 11 with the VS2025 Normal Win32 exe: before, silence with the automatic scan; after, the
  `.mp3` plays (and alternates with a `.wma`).
- **Frame-rate related:** no.

### Missing voices and misfiled speech lines

- **Symptom:** BMYPIMP, WMYSGRD and Maccer never speak; SBFYSTR and SWFYSTR speak with other models' voices; VBFYST2
  lacks most of her lines; VWMOTR1 doesn't react to being mugged; barbers, tattooists and AmmuNation don't react when
  spooked; girlfriends and shopkeepers never use their conversation lines; gangs never taunt the Vagos, Triads, Rifa or
  Da Nang Boys, nor CJ when attacking him; CJ's lines for jacking a woman's car, FAM3's reaction to being attacked and
  LAPDM1's arrest lines are never heard; CJ never cheers after taking a district in a gang war.
- **Cause:** peds.ide and the game's voice table spell two voices differently (`VOICE_GEN_BMYPI`/`BYMPI`,
  `WMYSGRAD`/`WMYSGRD`); peds.ide gives SBFYSTR and SWFYSTR the SBFYST and SWFYST voices; the special-ped voice table
  names Maccer "macca" (the model is maccer); the ped types' speech tables file lines under misspelt or wrong contexts
  (`CONTEXT_GEN_CHA`, `MUGGING`, `CONTEXT_GFD_SHOOT_GENERIC`, `CONTEXT_PLY_JACKING_CAR_FEMALE`,
  `CONTEXT_GNG_ATTACK_PLAYER_LIKE`, `CONTEXT_EMG_ARREST_CRIMINAL`, ...); the global-to-specific context table leaves
  eighteen girlfriend/shopkeeper contexts and three gang taunts unmapped; `DoGangAbuseSpeech` has no Vagos case and
  `DoGangAttackSpeech` no line for the player; `CGangWars::CheerVictory` gives CJ's turf cheers to a gang member, tests
  the zones' info labels instead of their text labels, and the cheers are mapped for no ped type.
- **Fix (from SilentPatch, MIT, by Silent):** peds.ide's voice names (BMYPIMP, WMYSGRD, SBFYSTR, SWFYSTR) are now a
  [data fix](#pedside-gives-four-models-wrong-or-no-voices-data-fix) in the shipped file (until
  [#5545](https://github.com/Almamu/sa_modern/pull/5545), `GetVoice` took both spellings and the S*FYSTR line was
  corrected as it was loaded); the special entry is "maccer"; at start-up the misfiled lines move to the right contexts and the missing
  mappings are added (only where empty); the Vagos taunt and the attack taunt at CJ are added; CJ says the turf
  cheer, chosen by the text label.
- **Where:** `CAEPedSpeechAudioEntity::GetVoice`, `FixSpeechLookups` (`AEPedSpeechAudioEntity.cpp`),
  `AEPedSpeechAudioEntityData.inl`, `CFileLoader::LoadPedObject` (`FileLoader_overlay.cpp`),
  `CTaskComplexGangLeader::DoGangAbuseSpeech` and `DoGangAttackSpeech` (`TaskGangs.cpp`), `CGangWars::CheerVictory`
  (`gangwars.cpp`).
- **PR / issue:** [#5102](https://github.com/Almamu/sa_modern/pull/5102) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): the models' voice ids, the moved table entries, the new
  mappings and Maccer's entry change as described; the taunts and turf cheers by reading; nothing heard (no audio output).
- **Frame-rate related:** no.

### Peds never talk about the weather; CJ can't answer; gangsters don't reply to "where you from"

- **Symptom:** pedestrians never open a conversation about the weather; agreeing with a complaint about it gets a
  dismissal line; CJ's weather replies are silent in most moods; a gangster asking "where you from" never answers
  CJ's yes.
- **Cause:** `CPedToPlayerConversations::Update` picks the topic with an exclusive top that leaves the weather out; the
  yes to a negative opening uses the dismissal contexts; CJ's weather replies exist only in his CD and CF moods, which
  no mood falls back to; a yes to "where you from" ends the conversation before the gang's recorded reply.
- **Fix (from SilentPatch, MIT, by Silent):** the weather is in the range; agreeing says the weather reply; CJ's two
  weather replies fall back to the CD mood; the "where you from" yes waits for the gangster's final word, his reply.
- **Where:** `CPedToPlayerConversations::Update` (`conversations.cpp`), `CAEPedSpeechAudioEntity::AddSayEvent` and
  `GetSoundAndBankIDs` (`AEPedSpeechAudioEntity.cpp`).
- **PR / issue:** [#5105](https://github.com/Almamu/sa_modern/pull/5105) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading (the reply tables read with a script); not played or heard.
- **Frame-rate related:** no.

### Speech said by the wrong ped, at the wrong time or not at all: fleeing criminals, after sex, crashes, drugged homies

- **Symptom:** criminals fleeing from cops scream instead of pleading; CJ's comment after sex always comes from his
  wisecracking lines; CJ never comments on crashing a motorbike into a car; a drugged-up gang member refuses to join
  in silence.
- **Cause:** `CEventHandler::ComputePedToFleeResponse` makes the flee task scream over the plea;
  `CTaskComplexProstituteSolicit::ControlSubTask` sets the wisecracking mood before the line; the crash comments use
  `CRASH_CAR`/`CRASH_BIKE`, which not every voice has (CJ has no `CRASH_BIKE`); `CPlayerPed::MakeThisPedJoinOurGroup`
  has CJ say the gang member's `DRUGGED_IGNORE` line.
- **Fix (from SilentPatch, MIT, by Silent; the fleeing fix contributed to it by iFarbod):** the flee doesn't scream;
  the line comes before the mood; a failed crash comment falls back to `CRASH_GENERIC`; the candidate says the refusal.
- **Where:** `ComputePedToFleeResponse` (`EventHandler.cpp`), `CTaskComplexProstituteSolicit::ControlSubTask`
  (`TaskGangs.cpp`), `CAutomobile::VehicleDamage` (`Automobile.cpp`), `CBike::VehicleDamage` (`Bike.cpp`),
  `CPlayerPed::MakeThisPedJoinOurGroup` (`PlayerPed.cpp`).
- **PR / issue:** [#5109](https://github.com/Almamu/sa_modern/pull/5109) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading (the context mappings read with a script); not played or heard.
- **Frame-rate related:** no.

---

### The lowrider and dance minigames' first arrows run early, are judged missed and come back

- **Symptom:** at the start of a beat minigame (the lowrider meet in "Cesar Vialpando", the lowrider challenges, the
  club dances), the first arrows don't match the music: they cross the ring seconds early with nothing playing, count
  as "Too late!", and a few seconds in they jump back and come round again, when pressing on them counts for nothing.
- **Cause:** `CAEStreamingChannel::UpdatePlayTime` reckons the music's play time from the slot the play cursor was in
  at the last refill (`m_lastWrittenSlot`), but `PrepareStream` keeps the previous track's. When that was 1 (the radio
  or cutscene track before, about half the time) the new track's play time is a whole slot ahead: 3,072 ms for the
  32 kHz beat tracks, until the cursor has reached slot 1 and the next once-a-second read corrects it (4.0 s into
  the lowrider track). The minigames' beats (`GET_BEAT_PROXIMITY`) are read from that play time.
- **Fix:** `PrepareStream`, which fills the whole buffer with the cursor at the start of slot 0, sets
  `m_lastWrittenSlot` to 0.
- **Where:** `CAEStreamingChannel::PrepareStream`, `src/Game/Audio/AEStreamingChannel.cpp`.
- **PR / issue:** [#5448](https://github.com/Almamu/sa_modern/pull/5448) / [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux port (PC's DirectSound classes on OpenAL Soft's null output), the lowrider
  minigame's own scripts (LOWGAME, BDISPLY) started as "Cesar Vialpando" starts them, presses injected on the beats:
  with the previous track's slot at 1, the play time was 3,086-3,102 ms ahead for the first 4.0 s and beat 0 (4,375 ms)
  was judged "Too late" at 1.55 s with its press ignored; with the fix the play time stays within 6-21 ms of the
  audio cursor from the first frame and beat 0 is judged Perfect. At 0 nothing changed.
- **Frame-rate related:** no (the same at every rate; the user saw it playing uncapped).

### The beat minigames judge a press on the beat as on it, with slightly wider windows (behaviour change by request)

- **Behaviour change by request**, not a bug fix: the user found the lowrider minigame's hydraulics "a bit too
  unforgiving" and asked to "re-centre and widen slightly" (#4956 row 26).
- **What PC does:** `CAEAudioHardware::GetBeatInfo` gives the scripts each beat's time from the music's play time
  less a fixed 50 ms. The press is seen at the pad update after it. So a press exactly on the beat is judged 8-46 ms
  early at the 25-30 fps the beat minigames are held to, at the edge of the scripts' ±35 ms Perfect window: 55-75 of
  75 on-beat presses Perfect, and identical input scoring anywhere from 8,010 to 33,900.
- **Change, part 1 (game, `GTA_FIXES`):** half the last frame (the press's average input delay) is taken off instead
  of 50 ms. The arrows, drawn from the same times, reach the ring half a frame after the beat instead of 50 ms after.
- **Change, part 2 (scripts):** in Almamu/sa_scm_sources#6 the windows are slightly wider. Lowrider: Perfect ±35 → ±45 ms,
  Good ±50 → ±65, Alright ±100 → ±125. Dance: ±35 → ±45, ±60 → ±77, ±110 → ±127. The scripts' sizes are unchanged, so
  saves are unaffected.
- **Where:** `CAEAudioHardware::GetBeatInfo`, `src/Game/Audio/AEAudioHardwarePC.cpp`; `lowrider_game.sc` and
  `initial2.sc` in sa_scm_sources.
- **PR / issue:** [#5450](https://github.com/Almamu/sa_modern/pull/5450) and [sa_scm_sources#6](https://github.com/Almamu/sa_scm_sources/pull/6) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux port, the lowrider minigame's own scripts, presses injected against the audio
  cursor. Press offsets always judged Perfect: at 25 fps -10..+40 ms became -40..0; at 30 fps 0..+40 became -40..+20.
  On-beat presses: 225 of 225 Perfect at both rates (201/225 and 55-75 of 75 a run before). Identical on-beat input
  now scores 33,900 every run. The dance minigame wasn't played; its change is the same constants on the same times.
- **Frame-rate related:** the beat minigames are held to 30 fps (25 with that limit); the half-frame delay follows the
  frame either way.

### The police scanner names Temple and Queens wrong

- **Symptom:** a crime reported in Temple (Los Santos) is called by another area's name, and one in Queens (San
  Fierro) gets no area name.
- **Cause:** `CAEPoliceScannerAudioEntity`'s zone table `gszCrimeAreaNameLookup` has `????` where Queens's label
  (`WESTP`) belongs, so Queens finds only a later `WESTP` entry with no sound, and two `SUN` entries (Temple's label),
  the first of which has the sound before Temple's.
- **Fix (from SilentPatch, MIT, by Silent):** Queens's entry has the label `WESTP`, and the first `SUN` entry is `????`.
- **Where:** `gszCrimeAreaNameLookup`, `src/Game/Audio/AEPoliceScannerAudioEntity.cpp`.
- **PR / issue:** [#5078](https://github.com/Almamu/sa_modern/pull/5078) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); the zones' labels and positions read from `data/info.zon`; not
  listened to in game.
- **Frame-rate related:** no.

### CJ's chase quotes at 1 star; cops' surrender and cover lines

- **Symptom:** CJ almost never shouts his police chase quotes at 1 wanted star; cops never order CJ to give up or ask
  the others to cover them.
- **Cause:** CJ's `CHASED` lines only answer a cop's `SOLO`/`CHASE_FOOT` line in `CTaskComplexKillPedOnFootArmed`, and
  at 1 star cops arrest (`CTaskComplexArrestPed`, whose `SOLO` gets no answer). The kill task says `COVER_ME` and
  `SURROUNDED` only for a ped in a ped group, and cops aren't in one (`SURROUNDED` is a cops-only context).
- **Fix (from SilentPatch, MIT, by Silent):** CJ answers the arrest task's `SOLO` on foot (3.5 s later, probability
  0.6); a cop counts as having someone to shout to when more than one cop is in pursuit.
- **Where:** `CTaskComplexArrestPed::ControlSubTask`, `src/Game/Task/TaskPolice.cpp`;
  `CTaskComplexKillPedOnFootArmed::CreateNextSubTask`/`ControlSubTask`/`CreateSubTask`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5103](https://github.com/Almamu/sa_modern/pull/5103) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Sprayed and gassed peds' pain line

- **Symptom:** peds sprayed with a spray can or an extinguisher, or choking on tear gas, give the usual pain grunt;
  their recorded "sprayed" lines are never heard.
- **Cause:** `CONTEXT_GLOBAL_PAIN_SPRAYED` has sounds in the speech table, but nothing says it:
  `CPedDamageResponseCalculator::ComputeWillKillPed` only says `PAIN_CJ_DROWNING`, `PAIN_LOW` or `PAIN_HIGH`.
- **Fix (from SilentPatch, MIT, by Silent):** for tear gas, the spray can and the extinguisher the victim says
  `PAIN_SPRAYED`, unless the can was used to pistol-whip.
- **Where:** `CPedDamageResponseCalculator::ComputeWillKillPed`, `src/Game/Event/Events.cpp`.
- **PR / issue:** [#5107](https://github.com/Almamu/sa_modern/pull/5107) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### CJ's shooting lines on mouse and keyboard

- **Symptom:** CJ shouts at the peds he shoots only when aiming with a gamepad's lock-on, never with the mouse.
- **Cause:** `CWeapon::Fire` says `CONTEXT_GLOBAL_SHOOT` only when its target entity is a ped, and the mouse's free aim
  gives no target entity.
- **Fix (from SilentPatch, MIT, by Silent):** with no target entity, the ped under the mouse crosshair
  (`CPlayerPed::m_pMouseLockOnRecruitPed`) is the one shot at.
- **Where:** `CWeapon::Fire`, `src/Game/Weapons/Weapon.cpp`.
- **PR / issue:** [#5108](https://github.com/Almamu/sa_modern/pull/5108) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Passengers comment on running peds over, not on pushing them

- **Symptom:** passengers in the player's car comment on hitting a ped when a ped is gently pushed against a wall, but
  not when the player runs one over.
- **Cause:** the only `CAR_HIT_PED` line is in `CAutomobile::VehicleDamage`, run when a collision damages the car;
  `CPed::KillPedWithCar`, where a ped is knocked down, says nothing. The pedestrians' voices have no `CAR_HIT_PED`
  lines, only `TAXI_HIT_PED`.
- **Fix (from SilentPatch, MIT, by Silent):** a random passenger says `CAR_HIT_PED` (else `TAXI_HIT_PED`) when the
  player's vehicle knocks a ped down; `VehicleDamage` no longer says it.
- **Where:** `CPed::KillPedWithCar`, `src/Game/Peds/PedFight.cpp`; `CAutomobile::VehicleDamage`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5110](https://github.com/Almamu/sa_modern/pull/5110) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Good Citizen Bonus

- **Symptom:** stopping a criminal who is running from the cops gives nothing; the "Good Citizen Bonus" and the cops'
  thank-you line are never seen or heard.
- **Cause:** `CCrime::ReportCrime`'s bonus case tests `bBeingChasedByPolice`, a ped flag nothing in the game sets; the
  `GOODBOY` text isn't in the game's text, and the cops' `GOOD_CITIZEN` line is never said.
- **Fix (from SilentPatch, MIT, by Silent):** a ped fleeing a cop (its current event is `EVENT_PED_TO_FLEE` from a cop)
  counts. The bonus ($50 and the big message, "$50 Good Citizen Bonus!" when `GOODBOY` is missing) is given once per
  ped, and the chasing cop says `GOOD_CITIZEN`. Hitting that ped again still isn't a crime.
- **Where:** `CCrime::ReportCrime`, `src/Game/Core/Crime.cpp`.
- **PR / issue:** [#5111](https://github.com/Almamu/sa_modern/pull/5111) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

## Script fixes (main.scm and script.img)

These are bugs in the game's own scripts. They aren't game code, so they aren't under `GTA_FIXES`. They're fixed in
the scripts' source, [Almamu/sa_scm_sources](https://github.com/Almamu/sa_scm_sources), one commit per fix on top of
the PC 1.0 base. `tools/build-scm.py` compiles them, and the release archives ship the fixed `data/script/main.scm`
and `script.img`. The original game files are never patched at run time. Each entry is marked **script fix** and
says whether old saves still load: a save stores the running scripts' positions in main.scm's main part.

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

## Menus and files

### "New game" leaves the working directory in the user's folder

- **Symptom:** after the new game screen's mission pack scan, the game's own files fail to open until something sets
  the folder again. With the menu over a game playing a stream track, the beat info is read from a failed open (on
  Windows a garbage header; in the Linux port before its own fix, a crash).
- **Cause:** `CMenuManager::ProcessMissionPackNewGame` switches to the user's documents folder for the scan and never
  switches back.
- **Fix:** the working directory is set back to the game's folder after the scan.
- **Where:** `CMenuManager::ProcessMissionPackNewGame`, `src/Game/FrontEnd/Frontend_PC.cpp`.
- **PR / issue:** [#4761](https://github.com/Almamu/sa_modern/pull/4761) /
  [#4758](https://github.com/Almamu/sa_modern/issues/4758).
- **Verified:** a scripted run (load a save, wait, Esc, new game): 2,145 failed file opens with only the port's
  invalid-handle fix ([[Port fixes|Port-fixes]]), 0 with this fix too, and the new game starts.
- **Frame-rate related:** no.

### A language without its .gxt crashes at start

- **Symptom:** the game crashes at start when `gta_sa.set` holds French, German or Italian and that language's
  `.gxt` isn't in `text/`: a settings file from a European copy on the US release's files (which have only
  `american.gxt` and `spanish.gxt`), or a `.gxt` removed after choosing it.
- **Cause:** `CText::Load` opens the language's file and reads it without checking the open (a null `FILE`).
- **Fix:** a language whose file doesn't open loads English, and the language setting becomes English with it, so
  mission text, the menu and the localisation rules follow the text in use.
- **Where:** `CText::Load`, `src/Game/Text/text.cpp`.
- **PR / issue:** [#5462](https://github.com/Almamu/sa_modern/pull/5462) / [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** headless i386 port: French chosen with a test `french.gxt`, then the file removed: PC's code (the port built with `-DGTASA_FIXES=OFF`) crashes at once (SIGSEGV in game state 0, `CText::Load`); with the
  fix it starts in English, and saves English.
- **Frame-rate related:** no.

### The French and German title movie

- **Symptom:** on a French or German system (Windows' system language; the locale in the ports) the US release
  shows a black screen instead of the title movie, until a key is pressed (the ports skipped it).
- **Cause:** the title sequence asks for `movies\GTAtitlesGER.mpg` on those systems without checking it exists; the
  US release has only `GTAtitles.mpg`.
- **Fix:** `GTAtitlesGER.mpg` when it's there, else `GTAtitles.mpg`.
- **Where:** `WinMain`'s `GS_INIT_INTRO_MPEG`, `src/Game/win/osw.cpp` and `port/linux/platform/osw_linux.cpp`.
- **PR / issue:** [#5462](https://github.com/Almamu/sa_modern/pull/5462) / [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** headless i386 port, French and German locales with the US files: `GTAtitles.mpg` is opened after
  the missing `GTAtitlesGER.mpg`. Not checked with a European copy's `GTAtitlesGER.mpg`.
- **Frame-rate related:** no.

### A save with another number of gang tags fails to load

- **Symptom:** with a different number of gang tags from the save's (tags added by a mod), loading the save failed.
- **Cause:** `CTagManager::Load` saves the tags' count where it should load it (`SaveDataToWorkBuffer` for
  `LoadDataFromWorkBuffer`), so it reads as many tag alphas as the running game has, not as many as the save holds,
  and the next block's header is out of place.
- **Fix (from SilentPatch, MIT, by Silent):** the count is loaded from the save.
- **Where:** `CTagManager::Load`, `src/Game/SaveLoad/savegame_overlay.cpp`.
- **PR / issue:** [#5069](https://github.com/Almamu/sa_modern/pull/5069) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); with the original data both counts are the same, so nothing changes
  there.
- **Frame-rate related:** no.

### The stats' units: feet too long, the weight in kg wrong, stats.html's headings swapped

- **Symptom:** in imperial units, distances in feet are 1.6% too long; in metric, a weight stat shows 0kgs or a huge
  number; the exported stats.html heads the crime stats GANGS and the gang stats CRIMES.
- **Cause:** `CStats::BuildStatLine` turns metres into feet `/ 0.3` (a foot is 0.3048 m) and prints the weight in kg,
  a double, with `%d`; `CMenuManager::SaveStatsToFile` has the headings of categories 3 (crimes) and 4 (gangs) the
  wrong way round.
- **Fix (from SilentPatch, MIT, by Silent; the stats.html one by sndth):** feet are metres `/ 0.3048`; the weight is
  printed rounded with `%.0f`; the two headings are swapped back.
- **Where:** `CStats::BuildStatLine` (`src/Game/Core/Stats.cpp`), `CMenuManager::SaveStatsToFile`
  (`src/Game/FrontEnd/Frontend_PC.cpp`).
- **PR / issue:** [#5087](https://github.com/Almamu/sa_modern/pull/5087) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The map screen's cursor and the menus' line wraps scale to the resolution

- **Symptom:** on the map screen, at any resolution but 640 x 448, the yellow cross is pushed away from the place picked
  (at 1920 wide, off the screen) and its lines are 2 pixels thin; the menus' text runs to 10 pixels from the edges
  and the map's area name wraps at x 640.
- **Cause:** `CRadar::DrawBlips` clamps the cursor's 640 x 448 point with `LimitToMap`, whose bounds are in screen
  pixels; `CMenuManager::DrawStandardMenus` and `PrintMap` set their wrap margins in pixels.
- **Fix (from SilentPatch, MIT, by Silent; the cursor contributed there by Wesser):** the cursor's point is scaled
  before the clamp and its lines are scaled; the margins go through `StretchX` and the area name wraps at the screen's
  width.
- **Where:** `CRadar::DrawBlips` (`src/Game/FrontEnd/Radar.cpp`), `CMenuManager::DrawStandardMenus`,
  `CMenuManager::PrintMap` (`src/Game/FrontEnd/Frontend.cpp`).
- **PR / issue:** [#5129](https://github.com/Almamu/sa_modern/pull/5129) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

## Data fixes (the text data files)

These are bugs in the game's own data: an object's flags in an `.ide`, a placement in an `.ipl`, a car's colours or
handling. Like the scripts, they aren't game code. They're fixed in the files themselves, in
[Almamu/sa_data_files](https://github.com/Almamu/sa_data_files): every text file of PC 1.0 (`data/`'s `.dat`, `.ide`
and `.ipl` files, `handling.cfg`, the zones, `models/effects.fxp`, `stream.ini`...), with the base tagged `pc-1.0` and
one commit per fix on top. sa_modern pins it as `datafiles/sources`, and every release archive ships the fixed files at
their paths in the game's folder (`tools/data-files.py`, [#5543](https://github.com/Almamu/sa_modern/pull/5543)). The
release notes list them under "Data fixes". Each entry is marked **data fix**. None of them changes the save format.

SilentPatch's fixes that are data bugs, timecyc.dat's and peds.ide's, moved here from game code at the user's choice
(#5544): the code that worked around them goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545), so a
player's own unfixed files behave as PC's.

### The club's light beams cut away the dance marker (data fix)

- **Symptom:** in the dance club (interior 17), the red marker that starts the dance minigame loses a corner or a
  stripe wherever one of the moving light beams passes in front of it.
- **Cause:** `Light_box1` (gen_int5.ide's model 18102) has the flags 2097284 (0x200084: draw last, no shadows, no
  back-face culling) but writes the depth buffer. In an interior the alpha entities' alpha test lets every pixel
  through, so even the beams' nearly clear pixels write depth, and the marker, drawn later by `CSpecialFX::Render`,
  fails the depth test behind them. zsrv's analysis is in [#5161](https://github.com/Almamu/sa_modern/pull/5161).
- **Fix:** the line gets 0x40, "don't write the z-buffer": 2097348. The beams keep their look, and where they overlap
  they now blend through each other.
- **Where:** `data/maps/interior/gen_int5.ide`, line 115.
- **PR / issue:** [sa_data_files#1](https://github.com/Almamu/sa_data_files/pull/1) /
  [#4948](https://github.com/Almamu/sa_modern/issues/4948), tracked in
  [#5544](https://github.com/Almamu/sa_modern/issues/5544).
- **Verified:** headlessly in the Linux port, using a game folder overlay that has only this file changed. A test
  marker sat on the club floor, and 16 frames were taken from a fixed camera. Before the fix, a beam crossing the
  marker cut a dark chunk out of it twice. After it, the marker shows through every beam.
- **Frame-rate related:** no.

### timecyc.dat has no light multiplier and a broken rainy countryside evening (data fix)

- **Symptom:** cars and peds get no directional light (they look flat; a white car looks cream), and the rainy
  countryside weather at 8PM has a red tint.
- **Cause:** `CTimeCycle::Initialise` reads 52 values a line; PC's timecyc.dat has 51 on every line (no directional
  light multiplier), so the multiplier is whatever the stack held (0 in our builds). RAINY_COUNTRYSIDE's 8PM line
  (weather 16, hour 6) has one value, `255`, where the ambient colour's three belong, so the rest of it is read two
  places early.
- **Fix (from SilentPatch, MIT, by Silent):** every data line ends in `1.00`, the multiplier SilentPatch defaults to;
  the 8PM line's ambient colour is `21 21 21`, the line before's, as SilentPatch takes it. (The multiplier's scaling
  before it's stored in a byte stays a code fix, above.)
- **Where:** `data/timecyc.dat` (184 lines).
- **PR / issue:** [sa_data_files#2](https://github.com/Almamu/sa_data_files/pull/2) / [#5544](https://github.com/Almamu/sa_modern/issues/5544);
  the code it replaces goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545) (was #5094).
- **Verified:** headless Linux port, a scratch dump of every parsed line: main's code fix with the 1.0 file and no code
  fix with this file give the same 184 lines (multiplier 100); no code fix with the 1.0 file shows the shifted line
  and multiplier 0.
- **Frame-rate related:** no.

### peds.ide gives four models wrong or no voices (data fix)

- **Symptom:** BMYPIMP and WMYSGRD never speak; SBFYSTR and SWFYSTR speak with SBFYST's and SWFYST's voices.
- **Cause:** peds.ide names `VOICE_GEN_BMYPI` and `VOICE_GEN_WMYSGRAD`, which the game's voice table spells
  `VOICE_GEN_BYMPI` and `VOICE_GEN_WMYSGRD` (no voice found), and gives SBFYSTR and SWFYSTR the other models' voices
  though they have their own.
- **Fix (from SilentPatch, MIT, by Silent):** the four lines name the table's voices: `VOICE_GEN_BYMPI`,
  `VOICE_GEN_WMYSGRD`, `VOICE_GEN_SBFYSTR`, `VOICE_GEN_SWFYSTR`.
- **Where:** `data/peds.ide`, lines 108, 286, 293 and 294.
- **PR / issue:** [sa_data_files#3](https://github.com/Almamu/sa_data_files/pull/3) / [#5544](https://github.com/Almamu/sa_modern/issues/5544);
  the code it replaces goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545).
- **Verified:** headless Linux port, a scratch dump of every ped model's voices: the same 276 voice pairs with main's
  code fix and the 1.0 file as with no code fix and this file (WMYSGRD 203, BMYPIMP 33, SBFYSTR 94, SWFYSTR 126); no
  code fix with the 1.0 file gives -1, -1, 93, 125.
- **Frame-rate related:** no.
