[← Back to Fixes](Fixes)

## Crashes and hangs

**Contents (22 entries)**

- [The loading screen draws past its last splash](#the-loading-screen-draws-past-its-last-splash)
- [The game hangs after loading a save, waiting for an audio bank](#the-game-hangs-after-loading-a-save-waiting-for-an-audio-bank)
- [A line of sight to a point that's not a number hangs the game](#a-line-of-sight-to-a-point-thats-not-a-number-hangs-the-game)
- [Escalators crash the game when the streamer evicts their owner](#escalators-crash-the-game-when-the-streamer-evicts-their-owner)
- [Starting the game while another copy is exiting crashes](#starting-the-game-while-another-copy-is-exiting-crashes)
- [Closing the window during the intro movies crashes](#closing-the-window-during-the-intro-movies-crashes)
- [Going off the map corrupts the gang territories and Taxi Driver count](#going-off-the-map-corrupts-the-gang-territories-and-taxi-driver-count)
- [The game hangs on a black or loading screen entering or leaving an interior](#the-game-hangs-on-a-black-or-loading-screen-entering-or-leaving-an-interior)
- [Mashing the replay button near gang members holding things crashes](#mashing-the-replay-button-near-gang-members-holding-things-crashes)
- [Car explosions crash the game (garbage collision data on flying parts)](#car-explosions-crash-the-game-garbage-collision-data-on-flying-parts)
- [Every photo or screenshot leaks a screen-sized block of memory](#every-photo-or-screenshot-leaks-a-screen-sized-block-of-memory)
- [Skimmer doesn't spawn, or shoots up into the sky (Windows 11 24H2)](#skimmer-doesnt-spawn-or-shoots-up-into-the-sky-windows-11-24h2)
- [Minimising the game next to a mirror crashes it](#minimising-the-game-next-to-a-mirror-crashes-it)
- [Vending machines crash the game after long use](#vending-machines-crash-the-game-after-long-use)
- [A replay of CJ in other clothes or with another body type crashes](#a-replay-of-cj-in-other-clothes-or-with-another-body-type-crashes)
- [A train stored in a garage crashes the game; stored cars' and bikes' bombs are lost](#a-train-stored-in-a-garage-crashes-the-game-stored-cars-and-bikes-bombs-are-lost)
- [The effects pool is shrunk under the loaded effects (heap corruption)](#the-effects-pool-is-shrunk-under-the-loaded-effects-heap-corruption)
- [A song the Steam version removed crashes the radio](#a-song-the-steam-version-removed-crashes-the-radio)
- [A file the game can't read hangs it](#a-file-the-game-cant-read-hangs-it)
- [A modded IMG overflows the streaming buffer](#a-modded-img-overflows-the-streaming-buffer)
- [An image past the eighth, or one that can't be opened, is read from gta3.img](#an-image-past-the-eighth-or-one-that-cant-be-opened-is-read-from-gta3img)
- [A vehicle limit above 23 hangs the game; car generators take each other's model](#a-vehicle-limit-above-23-hangs-the-game-car-generators-take-each-others-model)

---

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
  two NaN fixes under [Gameplay and AI](Fixes-Gameplay-and-AI).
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

### A song the Steam version removed crashes the radio

- **Symptom:** on a Steam install's files, the game crashed now and then with an integer division by zero on the audio
  stream thread (`CAEStreamThread::MainLoop`), in free roam or on a mission, when the radio started a song
  ([#5676](https://github.com/Almamu/sa_modern/issues/5676), from a player's crash reports).
- **Cause:** `CAEStreamThread::Service` seeks each new track to `StartOffsetMs %` its length. The Steam version's
  `audio/streams` keep the 122 songs it removed (38 of Master Sounds 98.3's, and some of every other music station's)
  as Ogg Vorbis streams with no audio, 0 ms long. 1.0's streams have none.
- **Fix:** a track whose length is 0 isn't seeked: it starts at 0, which is its end, and the stream goes on to the
  track lined up after it.
- **Where:** `CAEStreamThread::Service`, `src/Game/Audio/AEStreamThread.cpp`.
- **PR / issue:** [#5678](https://github.com/Almamu/sa_modern/pull/5678) /
  [#5676](https://github.com/Almamu/sa_modern/issues/5676).
- **Verified:** the Linux port (x86-64) on the Steam install's files, with the two reports' tracks and start offsets
  (from their minidumps) played: a crash before, the next track and no crash after; 1.0's files play as before.
- **Frame-rate related:** no.


### A file the game can't read hangs it

- **Symptom:** the game hung when a file couldn't be read:
  - a read error in gta3.img (a bad sector, a removed drive, a dropped network share) froze the frame for good at 100% of a core;
  - a missing loose TXD (models\hud.txd) hung it at start-up;
  - on Windows, a missing gta3.img hung `CdStreamInit` at 0% CPU.

  None of them gave a message. A corrupt entry was read again for as long as it was wanted, and a truncated one was converted from the buffer's stale data
  ([#5711](https://github.com/Almamu/sa_modern/issues/5711)).
- **Cause:**
  - `CStreaming::RetryLoadFile` re-read a failed file in a loop with no limit and no wait.
  - `CTxdStore::LoadTxd` tried to open its file for ever.
  - `CdStreamOpen` kept `INVALID_HANDLE_VALUE` (the process's own pseudo-handle) in its slot, and `GetOverlappedResult` waited on it.
  - A failed conversion was always requested again.
  - A short read (`ReadFile`'s count, `pread` at the end of the file) wasn't an error.
- **Fix:**
  - A read is retried 8 times, then the game ends with a message naming the image and the offset. A missing TXD or gta3.img ends it with a message too.
  - Short reads are errors, except inside an image's last sector.
  - A file whose conversion fails 5 times in a row is given up: logged once and not requested again.
- **Where:**
  - `RetryLoadFile`, `ConvertBufferToObject` and `RequestModel` in `src/Game/Renderer/streaming.cpp`;
  - `CTxdStore::LoadTxd` in `src/Game/RwStuff/TxdStore.cpp`;
  - `CdStreamOpen`, `CdStreamThread` and `CdStreamInit` in `src/Game/IOP/cdstream/eecdstream_osw.cpp`, and `port/linux/platform/cdstream_linux.cpp`;
  - `psFatalErrorMessage` in `src/Game/win/osw.cpp` and `port/linux/platform/osw_linux.cpp`.
- **PR / issue:** [#5727](https://github.com/Almamu/sa_modern/pull/5727) /
  [#5711](https://github.com/Almamu/sa_modern/issues/5711).
- **Verified:** on the Linux port (x86-64 and i386, headless), with an `LD_PRELOAD` shim failing, zeroing or cutting short gta3.img's reads, and a game folder without hud.txd:
  - before: a frozen frame (4 million failed reads in 45 s), 163,718 re-reads, or a start-up hang;
  - after: the message within 0.1 s, or 5 reads and one "gave up" line.

  The Windows paths were checked by reading, and CI builds them. Normal play is unchanged.
- **Frame-rate related:** no.

### A modded IMG overflows the streaming buffer

- **Symptom:** with a modded IMG, the game corrupted memory and crashed while streaming
  ([#5712](https://github.com/Almamu/sa_modern/issues/5712)). It happened with an entry whose `realSize` is bigger than its size, a big file in player.img, or a cutscene object missing from its image.
- **Cause:**
  - The streaming buffer was sized from each entry's `size`, but the file is read with `realSize` when that isn't 0.
  - player.img's entries weren't counted.
  - `RequestSpecialModel` requested whatever `FindItem` left in its position and size when the name wasn't found: uninitialised values from the stack.
  - Nothing checked a read against the buffer's size.
- **Fix:**
  - The buffer is sized from `realSize`, and from every image's largest entry (player.img when the clothes add it).
  - An entry still too big is refused and given up.
  - A special model that isn't in the images is given up.
  - sa.ini's `StreamingBufferKB` can make the buffer bigger (0, the default, is PC's size).
- **Where:**
  - `LoadCdDirectory` and `Init2` in `src/Game/Core/FileLoader_overlay.cpp`;
  - `RequestModelStream`, `RequestSpecialModel`, `AddImageToList` and `FitStreamingBuffer` in `src/Game/Renderer/streaming.cpp`.
- **PR / issue:** [#5727](https://github.com/Almamu/sa_modern/pull/5727) /
  [#5712](https://github.com/Almamu/sa_modern/issues/5712).
- **Verified:** an AddressSanitizer build of the Linux port (x86-64) with each modded IMG:
  - before: heap-buffer-overflow writes of 4 to 5.4 MB;
  - after: no overflow, and the game plays on (or the given-up model is logged).

  1.0's data never reaches these paths.
- **Frame-rate related:** no.

### An image past the eighth, or one that can't be opened, is read from gta3.img

- **Symptom:** gta.dat with 8 images in use crashed a new game: player.img's files were read from gta3.img
  ([#5713](https://github.com/Almamu/sa_modern/issues/5713)). Images of 2 GB or more read zeros or the wrong data on Windows (above 2 GB without the overlapped reads, above 4 GB with them), and didn't open at all on the i386 port.
- **Cause:**
  - `AddImageToList` returned image 0 when its 8 slots were full.
  - `CdStreamOpen` returned 0, the first image's handle, for a failure. On Windows it also wrote past its 32 slots.
  - The Windows reads took the offset in 32 bits.
  - The i386 port's `off_t` was 32-bit.
- **Fix:**
  - A full list, or an image or SFX pak that can't be opened, ends the game with a message naming it.
  - `CdStreamOpen` returns -1 for a failure and bounds its slots.
  - Windows reads with `OffsetHigh` and `SetFilePointerEx`, and the i386 port builds with `-D_FILE_OFFSET_BITS=64`.
- **Where:**
  - `AddImageToList` in `src/Game/Renderer/streaming.cpp`;
  - `src/Game/IOP/cdstream/eecdstream_osw.cpp` and `port/linux/platform/cdstream_linux.cpp`;
  - the SFX paks in `src/Game/Audio/AEPCBankLoader.cpp`;
  - the build flag in `port/linux/CMakeLists.txt`.
- **PR / issue:** [#5727](https://github.com/Almamu/sa_modern/pull/5727) /
  [#5713](https://github.com/Almamu/sa_modern/issues/5713).
- **Verified:** on the Linux port:
  - gta.dat with 3 extra images: a crash before, the message after;
  - i386 with a 2.5 GB gta3.img: a crash at load before, plays after.

  The Windows offsets were checked by reading, and CI builds them.
- **Frame-rate related:** no.

### A vehicle limit above 23 hangs the game; car generators take each other's model

- **Symptom:** two things ([#5778](https://github.com/Almamu/sa_modern/issues/5778), measured on [#5705](https://github.com/Almamu/sa_modern/issues/5705)):
  - with stream.ini's `vehicles` line above 23 (honoured since [#5719](https://github.com/Almamu/sa_modern/pull/5719)), the game hung after a few minutes of driving or flying, once 50 vehicle models were loaded;
  - at PC's limit of 22, two car generators in range that wait for their fixed model took each other's model every few frames. That is up to 431 vehicle models let go and read again a minute in Grove Street at night, and 14 to 45 at the SF docks, whose parked boats came and went.
- **Cause:**
  - `CLoadedCarGroup` held 23 models, so `ms_vehiclesLoaded` never counted more than 23. A limit above 23 turned both limit tests off, and nothing let vehicle models go. They piled up until `CVehicleStructure`'s pool (50) was full, and the game hung in `CVehicleModelInfo::SetClump`. Past that, the ColModel pool (10150, of which the map's collision takes about 9990) would have run out, and the car env-map material pool (4096) fills at about 70 vehicle models.
  - At the limit, a newly loaded vehicle model let the least used unreferenced one go (`RemoveLoadedVehicle`). A car generator that waits for its model asks for it every 4 frames, but the model is unreferenced until the car exists. So two such generators evicted each other's model.
- **Fix:**
  - The limit is sa.ini's `[Game] StreamingVehicleModels`: 22 (PC's) to 212 (every vehicle model), 100 by default. stream.ini's `vehicles` line is ignored.
  - The sizes under it hold every vehicle model at once:
    - `CLoadedCarGroup` 212 (PC 23);
    - `NUM_VEHICLE_STRUCTURES` 212 (PC 50);
    - the ColModel pool 15000 (PC 10150; every model info there is);
    - the car env-map and spec-map material pools 16384 (PC 4096).
  - At the limit, a vehicle model asked for in the last second isn't let go for another. One that comes in while asked for stays over the limit when nothing else can go. This works at any setting, 22 included.
- **Where:**
  - `ChooseVehicleModelLimit`, `WasVehicleJustRequested`, `RequestModel`, `ProcessLoadingChannel`, `RemoveLoadedVehicle` and `RemoveAllUnusedModels` in `src/Game/Renderer/streaming.cpp`;
  - `ReadIniFile` in `src/Game/Core/Init_overlay.cpp` and `Init2` in `src/Game/Core/FileLoader_overlay.cpp`;
  - the sizes in `src/Game/Peds/population.h`, `src/Game/ModelInfo/VehicleModelInfo.h`, `src/Game/Core/Pools.h` and `src/Game/Pipes/MBR/CustomCarEnvMapPipeline.h`;
  - the setting in `src/Game/Core/UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5779](https://github.com/Almamu/sa_modern/pull/5779) / [#5778](https://github.com/Almamu/sa_modern/issues/5778).
- **Verified:** on the Linux port (x86-64, Vulkan, headless). 18 ten-minute runs for each of 22 (before), 22 with the fix, and 100: Grove Street, LS, SF, the LV Strip, the countryside and a flight over the three cities, at noon and 1 am, 30 and 144 fps.
  - The generator fight is gone at 22 and at 100.
  - Before, at limit 30, the hang came at 7.5 minutes.
  - After, at 100 and 212, eight 28- to 60-minute sessions ran with no hang and no crash.
  - A save made with all 212 vehicle models loaded loads in the old and the new build, and a new game and a mission start were run too.

  ![BEFORE / AFTER: the SF docks drive at 1 am](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5778/5778-sf-docks-before-after.jpg)
  ![BEFORE / AFTER: the hang](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5778/5778-hang-before-after.png)
  ![Evictions a minute](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5778/5778-evictions.png)
  ![Loaded vehicle models](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5778/5778-loaded.png)
- **Frame-rate related:** no: the fight's rate changed with the frame rate (when each generator's pass fell), but its cause didn't.

---

[← Back to Fixes](Fixes)
