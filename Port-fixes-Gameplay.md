[← Back to Port fixes](Port-fixes)

## Gameplay

**Contents (7 entries)**

- [Group members won't get into the player's car (file handles above 2 GB)](#group-members-wont-get-into-the-players-car-file-handles-above-2-gb)
- [The lock-on marker is missing, and heat-seekers never lock](#the-lock-on-marker-is-missing-and-heat-seekers-never-lock)
- [A cutscene's speech and music fall behind after the window loses the focus](#a-cutscenes-speech-and-music-fall-behind-after-the-window-loses-the-focus)
- [A new ped's first bone matrices are NaN](#a-new-peds-first-bone-matrices-are-nan)
- [24/7 stores and other generated interiors are empty](#247-stores-and-other-generated-interiors-are-empty)
- [Animated signs are dark on 64-bit builds](#animated-signs-are-dark-on-64-bit-builds)
- [Cutscene actors and props missing at random (64-bit)](#cutscene-actors-and-props-missing-at-random-64-bit)

---

### Group members won't get into the player's car (file handles above 2 GB)

- **Symptom:** recruited homies, Ryder and Denise follow on foot but never get into the player's car, and don't fight
  back when the player is attacked.
- **Cause:** `CFileMgr` returns the `FILE *` as a signed 32-bit handle, and PC's code tests it with `<= 0` for a failed
  open. On 32-bit Linux a `FILE` can be allocated above 2 GB, so a file that opened looked like a missing one, and
  every `.ped`/`.grp` decision maker stayed empty. PC's heap is below 2 GB.
- **Fix:** the ports' `CFileMgr` hands out the pointer shifted right by one bit (lossless, as a `FILE` is aligned),
  and shifts it back in its other functions, so PC's sign tests on handles all work unchanged.
- **Where:** `src/Game/Core/FileMgr.cpp` (`GTA_PORT`).
- **PR / issue:** [#4856](https://github.com/Almamu/sa_modern/pull/4856) /
  [#4849](https://github.com/Almamu/sa_modern/issues/4849).
- **Verified:** with glibc forced to allocate high, before: the decision maker files read as not opened, then a crash;
  after: the decision makers load and a recruited homie boards the van.
- **Frame-rate related:** no.

### The lock-on marker is missing, and heat-seekers never lock

- **Symptom:** when the player locks on to a ped (with a pad, or with the lock-on aim), no triangles are drawn around
  the target. The heat-seeking rocket launcher's and the Hydra's lock-on box are also missing, and their missiles never
  lock on. This happens on every renderer; it was first reported on Vulkan. Builds of main from #5494 to this fix have
  it. v0.2.0 doesn't.
- **Cause:** #5494 (wrapA, game timers past 2^31/2^32 ms of game clock) made `CWeaponEffects::Render`'s clear test a
  signed difference, `(Int32)(now - clearTargetTimer) > 0`, and left out 0, which means "none". `MarkTarget` sets
  the timer to -1, meaning "held". PC's unsigned `clearTargetTimer < now` never passes for that value, but the signed
  difference counts it as just past. So every mark was cleared in the same frame, before it was drawn. `m_bLockedOn`
  is only set while the marker is drawn, so `IsLockedOn` stayed false too.
- **Fix:** the clear test leaves out -1 as well as 0.
- **Where:** `CWeaponEffects::Render`, `src/Game/Weapons/WeaponEffects.cpp`.
- **PR / issue:** [#5540](https://github.com/Almamu/sa_modern/pull/5540) /
  [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** the x86-64 port on Xvfb, GL ES 2 (llvmpipe) on the left and Vulkan (lavapipe) on the right. A scene
  hook marks a target on CJ every frame, as `CPlayerPed`'s lock-on does. Before: no marker on either renderer. After:
  the pad's triangles are drawn by both, with the black outline under the health colour. The heat-seeker's box is
  drawn by both, at night with the street coronas.

  ![before](images/lock-on-marker-before.png)
  ![after](images/lock-on-marker-after.png)
  ![heat-seeker box, after](images/lock-on-flight-after.png)
- **Frame-rate related:** no.

### A cutscene's speech and music fall behind after the window loses the focus

- **Symptom:** the window loses the focus during a cutscene (alt-tab, another window clicked) and gets it back. The
  cutscene then jumps ahead by the time away, but its speech and music go on from where they paused. So for the rest
  of the cutscene, the audio is behind the picture by the whole time away. If the cutscene ends first, its last lines
  are cut off.
- **Cause:** on a focus loss the game pauses its audio (`PauseAllSounds`) and plays no frames, as PC's WinMain does.
  But nothing stopped the game's clock, so the first frame back held all the time away in its non-clipped time step.
  A cutscene's clock and its camera go by that step. PC never shows this, because it skips the cutscene in that frame:
  its `isForegroundWindow` is false until a frame has played, and that counts as the skip button. The port's isn't
  false then, so the cutscene went on, ahead of its track.
- **Fix:** the time away is left out of every game clock (`CTimer::StartWindowAway` and `EndWindowAway`, beside the
  audio's pause and resume), as a long load's time is. The game goes on from the frame it stopped at, in step with the
  audio. The script timers, the radio's station tracking and the first frame's physics step no longer jump either.
  On Windows, an alt-tab used to skip the cutscene, as on PC: `isForegroundWindow` (the skip test's "window away")
  read `bWindowActive`, which is still false in the first frame back. It reads `ForegroundApp` now, as the ports do,
  so every build carries on with the cutscene.
- **Subtitles after the return (focB):** after the return, the cutscene's subtitles, and the rest of the HUD, stayed
  hidden until the cutscenes ended. The return asked for the pause menu, which waits for the cutscene's end, and
  `CHud::Draw` draws nothing while the menu is asked for. A return during a cutscene doesn't ask for the menu now; a
  return in play still opens it. Measured: frames with a subtitle drawn by the end of the intro's second cutscene went
  from 149 (none after the return) to 1,337. [#5546](https://github.com/Almamu/sa_modern/pull/5546).
- **Where:** `CTimer`, `src/Game/Core/Timer.cpp`; the focus event in `port/linux/platform/osw_linux.cpp`;
  `WM_ACTIVATE` and `isForegroundWindow` in `src/Game/win/osw.cpp`; `CGame::InitAfterLostFocus`,
  `src/Game/Core/Game.cpp`.
- **PR / issue:** [#5541](https://github.com/Almamu/sa_modern/pull/5541) /
  [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** the x86-64 port on Xvfb (Vulkan on lavapipe, OpenAL to a wave file), the intro's first cutscene, with
  10 s away 8 s in. The cutscene's time against its track's play time after the return: **+9,998 ms** before the fix,
  and -31 to -51 ms after (the stream's fade-out). In play, the pause menu still opens on return.
- **Frame-rate related:** no.

### A new ped's first bone matrices are NaN

- **Symptom:** cops (and other peds) aiming with their whole body could get NaN head and hand positions before they
  were first drawn, and fire along NaN lines of sight.
- **Cause:** `RtAnimInterpolatorSetCurrentAnim` writes RenderWare's two key frame pointers where the animation blend
  frame keeps its rotation. On PC these are low heap addresses that read as tiny floats (the rotation stays the
  identity); on the i386 port they're high addresses that read as 1e18-1e24, and the first bone update gives NaN.
- **Fix:** the rotations are set back to the identity after `SetCurrentAnim`.
- **Where:** `CClumpModelInfo::CreateInstance`, `src/Game/ModelInfo/ClumpModelInfo.cpp` (`GTA_PORT`).
- **PR / issue:** [#4862](https://github.com/Almamu/sa_modern/pull/4862) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** a test scene in the Los Santos police station with cops and per-frame NaN checks on every ped: NaN
  lines in 5 of 6 runs before, none in 6 runs after (and none in 3 outdoor runs at 4 stars).
- **Frame-rate related:** no.

### 24/7 stores and other generated interiors are empty

- **Symptom:** the 24/7 stores look empty (no shelves, products or shopkeeper); burglary houses and offices too.
- **Cause:** `Interior_c::CalcMatrix` multiplies a matrix into itself (`RwMatrixMultiply(&m, &m, ...)`). PC's
  RenderWare uses its x87 assembly multiply, which reads each row whole before writing it. The ports use RenderWare's
  C `MatrixMultiply`, which overwrites values it then reads again, so the interior's furniture was placed 25 m away.
- **Fix:** the ports' `MatrixMultiply` works row by row, as PC's assembly does.
- **Where:** `MatrixMultiply`, `src/RenderWare/src/plcore/bamatrix.c` (`GTA_PORT`).
- **PR / issue:** [#4930](https://github.com/Almamu/sa_modern/pull/4930) /
  [#4927](https://github.com/Almamu/sa_modern/issues/4927).
- **Verified:** side-by-side frames of a 24/7 store (GL ES 2 and Vulkan) against the Windows build under wine: after
  the fix the same shelves, products and fridges in the same places.
- **Frame-rate related:** no.

### Animated signs are dark on 64-bit builds

- **Symptom:** on x86-64 and arm64, UV-animated surfaces (for example the Four Dragons' neon signs) are dark and don't
  animate.
- **Cause:** RenderWare's UV animation reads the interpolated frame through the key frame structure. The data sits at
  the same offset only with 4-byte pointers, so with 8-byte pointers every field was read one float early.
- **Fix:** the interpolated frame's own structure is read.
- **Where:** `RpUVAnimParamKeyFrameApply` (`src/RenderWare/plugin/uvanim/param.c`) and the key frame macro in
  `src/RenderWare/plugin/uvanim/rpuvanim.c` (`GTA_PORT`).
- **PR / issue:** [#4790](https://github.com/Almamu/sa_modern/pull/4790) /
  [#4719](https://github.com/Almamu/sa_modern/issues/4719).
- **Verified:** 28 side-by-side scenes on a real GPU: i386 and x86-64 within run-to-run noise of each other after
  the fix.
- **Frame-rate related:** no.

### Cutscene actors and props missing at random (64-bit)

- **Symptom:** a cutscene plays with nobody in it and none of its props (Sweet's kitchen scene without Sweet, Smoke,
  Ryder or the fridge), with different things missing on different tries of the same cutscene. Seen on the Mac.
- **Cause:** `CCutsceneObject` keeps `int32 m_boneIndex` and `RwFrame *m_pFrame` in a union, and its constructor
  clears `m_boneIndex`. On PC both are 4 bytes. On a 64-bit build the high half of `m_pFrame` keeps whatever the
  object pool slot's last object left, so `IsAttachedToMatrix()` is true and `CCutsceneMgr::SetupCutsceneToStart`
  doesn't put the object at its animation's start. A fresh game's pool is zeroed, which is why it shows only after
  some play.
- **Fix:** the constructor clears the whole union, and `AttachToBone` clears it before storing the bone's index.
- **Where:** `src/Game/Objects/CutsceneObject.cpp`, `CutsceneObject.h` (`GTA_PORT`). Every 64-bit build (Linux
  x86-64 and arm64, macOS, Windows x64); the i386 builds never had it.
- **PR / issue:** [#5200](https://github.com/Almamu/sa_modern/pull/5200) /
  [#5198](https://github.com/Almamu/sa_modern/issues/5198).
- **Verified:** with each new pool slot filled with 0xA5 (a test-only change), `sweet1b` lost every actor and prop
  on Metal (Mac) and Vulkan (Linux x86-64). With the fix, all of them drew again.

  ![before](images/cutscene-objects-before.png) ![after](images/cutscene-objects-after.png)
- **Frame-rate related:** no.

---

[← Back to Port fixes](Port-fixes)
