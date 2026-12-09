# Port fixes

These fixes make the ports and the new renderers behave like the original PC game. They are **not** bugs of PC's: PC
doesn't have them, because they come from running PC's code on another system (Linux, macOS, a 64-bit build, an
OpenGL, GL ES, Vulkan or Metal renderer, OpenAL, a modern compiler). They're plain code, either in `src/` or in the
ports' own code under `port/`. Every sa_modern build has them: the Windows exes (x86 and x64), the Linux port and the
macOS port. Each port has the fixes that apply to its platform and renderers. There's no `GTA_PORT` switch any more
([#5472](https://github.com/Almamu/sa_modern/pull/5472)). Older entries below still say "under `GTA_PORT`", which
is how the fix was first written.

Fixes of PC's own bugs are on the [[Fixes]] page.

For how the ports are built and what else they change, see
[docs/linux-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/linux-port.md) and
[docs/macos-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/macos-port.md).

**Contents**

- [Gameplay](#gameplay)
- [Rendering](#rendering)
- [Audio](#audio)
- [Crashes](#crashes)
- [Settings and input](#settings-and-input)
- [Building](#building)

---

## Gameplay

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

## Rendering

### Peds and CJ invisible on 64-bit Windows

- **Symptom:** on the IDE projects' Normal x64 and the clang x64 exe (D3D9 renderer), no ped, CJ or CJ's real-time
  shadow is drawn; buildings and cars are.
- **Cause:** RenderWare's D3D9 driver assembles its vertex shaders with DirectX 9.0b's `D3DXSHADER_SKIPVALIDATION`
  (`1 << 2`). The x64 builds link `d3dx9_43.dll`, where that bit is `D3DXSHADER_SKIPOPTIMIZATION`, and the assembler
  refuses it (`D3DERR_INVALIDCALL`). With no vertex shader, the skin pipeline draws nothing.
- **Fix:** the flag takes `d3dx9_43.dll`'s value (`1 << 1`) on 64-bit Windows.
- **Where:** `src/RenderWare/driver/d3d9/d3d9vertexshader.c` (`GTA_PORT && _WIN64`). Not the Linux port (no D3DX).
- **PR / issue:** [#4985](https://github.com/Almamu/sa_modern/pull/4985) /
  [#4982](https://github.com/Almamu/sa_modern/issues/4982).
- **Verified:** Grove Street with peds on a GTX 1050: none drawn before (MSVC 3 of 3 runs, clang 3 of 4), all drawn
  after (2 of 2 each).
- **Frame-rate related:** no.

### Coronas cut off or hidden

- **Symptom:** light coronas (bollard lights, street lamps) are cut off by a straight line across the ground, hidden
  inside their lamp, or missing, depending on the camera angle.
- **Cause:** PC's RenderWare hands Im2D's screen z to Direct3D 9 as the depth value. The ports' Im2D passed it as GL's
  clip z (-1..1), so it reached the depth buffer at about twice the corona's distance and nearer geometry hid it.
- **Fix:** Im2D's projection maps z to 2z - 1, so the 2D depth reaches the depth buffer as itself.
- **Where:** `port/linux/renderer/RWMBR/SDK/driver/mbr/baim2dgl.cpp` (GL ES 2 and Vulkan share it).
- **PR / issue:** [#4934](https://github.com/Almamu/sa_modern/pull/4934) /
  [#4931](https://github.com/Almamu/sa_modern/issues/4931).
- **Verified:** frames at the reported place and angles: the Windows build under wine draws the full glow; the port
  didn't before and does after.
- **Frame-rate related:** no.

### The HUD's weapon icon disappears on the jet pack

- **Symptom:** the weapon icon (top right) disappears when flying the jet pack, and sometimes in aircraft.
- **Cause:** the icon is drawn at a screen z of 1 unit's depth, which goes below 0 once the camera's near clip is
  further than 1 (2 on the jet pack, up to 5 in aircraft). Direct3D 9 doesn't clip pretransformed vertices in z; GL
  clipped the icon at the near plane.
- **Fix:** the ports' Im2D holds screen z to 0..1, Direct3D 9's depth range.
- **Where:** `port/linux/renderer/RWMBR/SDK/driver/mbr/baim2dgl.cpp`.
- **PR / issue:** [#4940](https://github.com/Almamu/sa_modern/pull/4940) /
  [#4938](https://github.com/Almamu/sa_modern/issues/4938).
- **Verified:** a test scene with the near clip forced to 2: the Windows build on real Direct3D 9 and under wine draws
  the icon; the port didn't before and does after.
- **Frame-rate related:** no.

### CJ's real-time shadow is upside down

- **Symptom:** CJ's real-time shadow is faint and points head first away from his feet.
- **Cause:** GL framebuffers start at the bottom row and Direct3D 9's at the top, and PC's code samples camera
  textures with Direct3D 9's coordinates. The ports' 2D passes already drew upside down; the 3D view didn't.
- **Fix:** the 3D view is turned upside down (with clockwise front faces) when drawing into a camera texture, as Im2D
  does.
- **Where:** `_rwOpenGLCameraBeginUpdate`, `port/linux/renderer/RWMBR/SDK/driver/mbr/baintogl.cpp`.
- **PR / issue:** [#4646](https://github.com/Almamu/sa_modern/pull/4646) /
  [#4636](https://github.com/Almamu/sa_modern/issues/4636).
- **Verified:** frames with the shadow on and off: before, a head-first silhouette; after, one that starts at CJ's
  feet, with PC's strength.
- **Frame-rate related:** no.

### CJ's real-time shadow is offset and unblurred

- **Symptom:** CJ's real-time shadow sits about 20 cm off in each direction and has hard edges.
- **Cause:** Direct3D 9's pixel centres are at whole coordinates, GL's and Vulkan's half way. PC's shadow passes carry
  Direct3D 9's half-texel offset to blur by sampling between texels; in the port each pass sampled a texel centre
  instead, a copy one texel over with no blur.
- **Fix:** Im2D draws half a pixel right and down, and the 3D view is shifted the same half pixel, as Direct3D 9 draws.
- **Where:** `port/linux/renderer/RWMBR/SDK/driver/mbr/baim2dgl.cpp`, `baintogl.cpp`.
- **PR / issue:** [#4754](https://github.com/Almamu/sa_modern/pull/4754) /
  [#4744](https://github.com/Almamu/sa_modern/issues/4744).
- **Verified:** the shadow texture's centre in three scenes: about 5 texels off the Windows build's before, within 0.2
  after, on GL and Vulkan.
- **Frame-rate related:** no.

### Fog clamped per vertex instead of per pixel

- **Symptom:** fog differed slightly from PC's (measured most clearly under water).
- **Cause:** PC asks Direct3D 9 for table fog, computed and clamped per pixel. The port clamped the fog factor per
  vertex.
- **Fix:** the unclamped factor is interpolated and clamped per pixel.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/es2/RQES2ShaderBuilder.cpp`.
- **PR / issue:** [#4711](https://github.com/Almamu/sa_modern/pull/4711) /
  [#4580](https://github.com/Almamu/sa_modern/issues/4580).
- **Verified:** side-by-side against the Windows build under wine: the underwater scene's difference went from 1.5 to
  0.8 (8x8-block means).
- **Frame-rate related:** no.

### GL draws could read overwritten vertices

- **Symptom:** none tied to it for certain; on the GL renderer, a draw could use vertices that had already been
  written over, when the render queue flushed between setting up the draw and drawing it.
- **Cause:** a flush copied the vertices out of the queue but left GL's vertex attributes pointing into the queue,
  which is then written over.
- **Fix:** the copy re-points the enabled attributes at the copied vertices.
- **Where:** `SetSafe`, `port/linux/renderer/RWMBR/SDK/rq/es2/RQES2Buffer.cpp` (GL ES 2 only; Vulkan copies at the
  draw and wasn't affected).
- **PR / issue:** [#4801](https://github.com/Almamu/sa_modern/pull/4801) /
  [#4741](https://github.com/Almamu/sa_modern/issues/4741).
- **Verified:** with a per-draw check and the queue's thread slowed after each flush: 97 draws read overwritten
  vertices before, 0 after.
- **Frame-rate related:** no.

### Skin reinstance with four bone weights

- **Symptom:** none seen in play (a latent bug).
- **Cause:** the renderer's skinned-geometry reinstance path, taken from the Android version, writes skin data in the
  3-weight layout, overwriting a 4-weight geometry's weights, and would have crashed reading a buffer already uploaded
  to the GPU.
- **Fix:** for a GPU-skinned geometry, the reinstance deletes the array and goes down the full instance path.
- **Where:** `port/linux/renderer/RWMBR/SDK/plugin/skin2/mbr/skinmbr.cpp`.
- **PR / issue:** [#4878](https://github.com/Almamu/sa_modern/pull/4878) /
  [#4848](https://github.com/Almamu/sa_modern/issues/4848).
- **Verified:** a unit test (`port/linux/tests/skin_reinstance.cpp`).
- **Frame-rate related:** no.

### A resolution change in play overruns the heap

- **Symptom:** changing the resolution during play crashed the Linux port (heap corruption, or a crash in the GL
  driver).
- **Cause:** the game resizes the camera raster without changing its stride, and the port's camera lock and raster
  copy trusted the old size. On PC the window's synchronous `WM_SIZE` also resizes the camera before the post effects'
  buffer is sized; in the port that message came later.
- **Fix:** the mode change sends the camera size before the post effects' buffer is set up, the camera lock takes its
  stride from the width, and the raster copy is clipped to its destination.
- **Where:** `CSettings__SetCurrentVideoMode` (`port/linux/platform/osw_linux.cpp`),
  `port/linux/renderer/RWMBR/SDK/driver/mbr/baintogl.cpp`, `basprigl.cpp`.
- **PR / issue:** [#4640](https://github.com/Almamu/sa_modern/pull/4640) /
  [#4637](https://github.com/Almamu/sa_modern/issues/4637).
- **Verified:** mode changes up and down at 2560x1440, windowed and full screen: a crash at the first change before,
  none after.
- **Frame-rate related:** no.

### Only part of the frame is colour-filtered after a resolution change (clang Windows exe)

- **Symptom:** in the clang Windows exe, after a resolution change in the menu, only a rectangle of the frame has the
  colour filter and the rest is darker or stretched.
- **Cause:** the same ordering as above: the window layer covered the monitor without a mode change, so no `WM_SIZE`
  of the new mode came and the post effects' buffer kept the old size.
- **Fix:** the window layer sends the mode's own `WM_SIZE` last, as Direct3D 9's window would.
- **Where:** `PortWindowSetVideoMode`, `port/windows/renderer/window_win32.cpp` (clang Windows exe only).
- **PR / issue:** [#4784](https://github.com/Almamu/sa_modern/pull/4784) /
  [#4780](https://github.com/Almamu/sa_modern/issues/4780).
- **Verified:** under wine with Vulkan and OpenGL: a lit 1024x1024 rectangle before; evenly filtered frames at every
  change after.
- **Frame-rate related:** no.

### The intro movies have red and blue swapped

- **Symptom:** in the intro movie, Rockstar Games' logo is blue instead of yellow and Rockstar North's is red instead
  of blue, on every port renderer (GL ES, Vulkan, Metal).
- **Cause:** the ports' movie player had FFmpeg write each frame into an 8888 raster as R, G, B, A. The ports' raster
  unlock reads a locked 8888 raster as D3D9's A8R8G8B8, which is B, G, R, A in memory, as PC's is, so it swapped red
  and blue.
- **Fix:** FFmpeg writes the frames as BGRA.
- **Where:** `port/linux/movie/dshow_ffmpeg.cpp` (the Linux and macOS ports; the Windows exes play the movies through
  PC's own DirectShow player).
- **PR / issue:** [#5160](https://github.com/Almamu/sa_modern/pull/5160) /
  [#5159](https://github.com/Almamu/sa_modern/issues/5159).
- **Verified:** the logo's colour in back buffer shots against the movie's own frame (215, 139, 2): (2, 139, 214)
  before and (214, 139, 2) after, on Linux GL ES and Vulkan and on the Mac's Metal.
- **Frame-rate related:** no.

### Periodic hitches on the Mac (Metal shader compiles)

- **Symptom:** on the macOS port (Metal), the game hitches from time to time while playing: a frame of 75 ms up to
  over half a second, often when the camera turns onto something new or the lighting changes.
- **Cause:** the Metal backend compiled each shader the first time a draw met it, on the render thread while the frame
  waited: 30-45 ms of Metal's compiler of the MSL for each of a shader's two stages. The game has 2,846 different
  shader stages (the pipelines, texture, alpha test, fog, the colour terms and 0-7 lights) and meets new ones all
  through play. Metal caches what it compiles, so only the first meeting of each hitched. The Linux port's Vulkan
  renderer hardly has the cost (shaderc takes about 1 ms a shader).
- **Fix:** as the renderer starts, background threads compile every shader the renderer can ask for (the same 2,288
  flag sets the Windows exe's Vulkan table is made of), the most common first; the draws find them ready. The first
  start of a new install fills Metal's cache in the background for a couple of minutes; later starts take about a
  second. `GTASA_PORT_METAL_PRECOMPILE=0` turns it off.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/metal/RQMTLShader.mm` (the macOS port only).
- **PR / issue:** [#5182](https://github.com/Almamu/sa_modern/pull/5182) /
  [#5171](https://github.com/Almamu/sa_modern/issues/5171).
- **Verified:** a headless 131 s fly-through of Los Santos on an M4 Pro, frame limit 120: before, 9.4 frames of 25 ms
  or more a minute and a worst frame of 610 ms (first start), 0.9 a minute and 252 ms (second start); after, 4.1 a
  minute and 100 ms on the first start (new pipeline states, which Metal also caches), and none on the second (worst
  18.9 ms).
- **Frame-rate related:** no.

---

## Audio

### Sounds hop between speakers (EAX reverb)

- **Symptom:** voices and other sounds seemed to jump from one speaker to the other, especially between syllables.
- **Cause:** the port's EAX-on-OpenAL reverb was 7.8 dB too loud (the dry path's level was left out of the send, and a
  stereo source fed the reverb twice in phase), and OpenAL Soft's decorrelated reverb tails swung from side to side.
- **Fix:** the 3D samples carry their -4.8 dB again, the send takes 1/√2, and both tails' pans are focused towards
  the front (`GTASA_PORT_EAX_FOCUS`, 0-1, sets how much). The presets' levels, delays and decays are unchanged.
- **Where:** `port/linux/audio/dsound_openal.cpp`.
- **PR / issue:** [#4928](https://github.com/Almamu/sa_modern/pull/4928) /
  [#4923](https://github.com/Almamu/sa_modern/issues/4923).
- **Verified:** a test harness (`port/linux/tools/eaxtail.py`) through the port's audio code: in five test cases
  the gaps between syllables went from 31-46 blocks leaning more than 3 dB to one side to 0-1.
- **Frame-rate related:** no.

---

## Crashes

### File calls on an invalid handle crash

- **Symptom:** the Linux port crashed (in `ReadFile`) when starting a new game from the pause menu after loading a
  save.
- **Cause:** PC's own code reads from a file that failed to open (see "New game leaves the working directory" on the
  [[Fixes]] page). Windows fails such a call with `ERROR_INVALID_HANDLE`; the port's Win32 layer used the handle as a
  pointer.
- **Fix:** `ReadFile`, `WriteFile`, `SetFilePointer`, `GetFileSize`, `CloseHandle`, `FindNextFileA` and `FindClose`
  fail with `ERROR_INVALID_HANDLE` for an invalid, closed or wrong-kind handle, as on Windows.
- **Where:** `port/linux/platform/win32.cpp`; test `port/linux/tests/win32_handles.cpp`.
- **PR / issue:** [#4761](https://github.com/Almamu/sa_modern/pull/4761) /
  [#4758](https://github.com/Almamu/sa_modern/issues/4758).
- **Verified:** the reported sequence scripted: a crash before, the new game starts after; the unit test runs in CI.
- **Frame-rate related:** no.

### Taking a photo crashes 64-bit builds

- **Symptom:** on x86-64 and arm64, taking a photo with the in-game camera crashes the game.
- **Cause:** the game's `jpeglib.h` declares libjpeg's structures with i386's layout. Against a 64-bit libjpeg, the
  structure size check fails and the error path writes past the game's error manager.
- **Fix:** the ports compile `jpeg.cpp` against libjpeg's own header.
- **Where:** `src/Game/jpeg/jpeglib.h` (`GTASA_PORT_IJG_JPEGLIB`, set by `port/linux/CMakeLists.txt`).
- **PR:** [#4777](https://github.com/Almamu/sa_modern/pull/4777).
- **Verified:** on x86-64, a photo taken under a debugger: a crash before; a valid `gallery1.jpg` after.
- **Frame-rate related:** no.

### Stack overflow in the gamma ramp's lock

- **Symptom:** the port crashed at start-up right after the renderer started (unoptimised builds), or could race on
  the gamma table (optimised builds, where the compiler may drop the call).
- **Cause:** the gamma ramp's lock and unlock functions called themselves instead of locking their mutex.
- **Fix:** they lock and unlock the mutex.
- **Where:** `port/linux/renderer/glue/rwmbr_os.cpp`.
- **PR:** [#4757](https://github.com/Almamu/sa_modern/pull/4757).
- **Verified:** an unoptimised x86-64 build that crashed before runs through the logo movie into the game.
- **Frame-rate related:** no.

---

## Settings and input

### 16:9 and 21:9 resolutions missing on Windows; first start at 800x600 and 60 Hz

- **Symptom:** the Windows exes' start-up dialog and Display Setup offered only 4:3, 5:4, 5:3 and 16:10 modes, so a
  16:9 display (1280x720, 1366x768, 1600x900, 1920x1080, 2560x1440, 3840x2160) or a 21:9 one had none of its own
  sizes. The menu also hid modes over a video-memory test. A first start picked 800x600, and every full-screen mode
  ran at its lowest refresh rate of 60 Hz and up (a 144 Hz display at 60).
- **Cause:** PC's `Resolutions` and `GetVideoModeStringArray_` test the height:width ratio against four fixed values
  and the front buffer against 45 MB of DirectDraw's video-memory total; `DialogInitDialog` looks for 800x600x32;
  `GetRefreshRate` takes the lowest rate.
- **Fix:** every full-screen mode of 640x480 and up, each size and depth once; a first start takes the desktop's size
  (the ports too); the refresh rate is the desktop's when the mode has it.
- **Where:** `src/Game/win/osw.cpp`; `port/linux/platform/osw_linux.cpp`, `window_sdl2.cpp`.
- **PR / issue:** [#5555](https://github.com/Almamu/sa_modern/pull/5555) /
  [#5554](https://github.com/Almamu/sa_modern/issues/5554).
- **Verified:** the x86 exe on a GTX 1050 laptop with a 1920x1080 desktop, first start (no `gta_sa.set`): before, 800x600
  chosen and no 16:9 size listed; after, 1920x1080 chosen, every size once.

  Before (left, red BEFORE caption) and after (right, green AFTER caption):

  ![before and after](images/widescreen/pr5555/windows-dialog-before-after.png)
- **Frame-rate related:** no.

### A pad's stick held itself down on 64-bit builds

- **Symptom:** on x86-64 and arm64 with any pad attached, CJ ran off by himself, movies were skipped, and a teleported
  player wouldn't stay put.
- **Cause:** the port's stand-in `dinput.h` spelled `DIPROP_RANGE` as DirectInput does, a reference to address 4. That
  is undefined behaviour, and clang compiled the pad's `SetProperty` to a bare "not implemented", so the axes stayed at
  0..65535 and a centred stick read as pushed.
- **Fix:** the property ids are real `GUID` objects (and `GUID` is 16 bytes on 64-bit builds too).
- **Where:** `port/linux/include/prerelease/dinput.h`, `port/linux/include/guiddef.h`,
  `port/linux/platform/dinput_port.cpp`.
- **PR / issue:** [#4790](https://github.com/Almamu/sa_modern/pull/4790) /
  [#4719](https://github.com/Almamu/sa_modern/issues/4719).
- **Verified:** play on x86-64 with a pad, and under qemu on arm64: the player stays in place.
- **Frame-rate related:** no.

### Key bindings reset on the first start with a Windows `gta_sa.set`

- **Symptom:** a `gta_sa.set` copied from a Windows install lost its key bindings on the port's first start.
- **Cause:** when the start-up selection window's resolution differed from the file's, the port saved the settings at
  once, before the controls had been read from the file, writing the default controls over them. PC's `WinMain` makes
  no save at that point.
- **Fix:** the change is only marked, and saved after the controls are read.
- **Where:** `psSelectDevice` and `WinMain`, `port/linux/platform/osw_linux.cpp`.
- **PR:** [#4760](https://github.com/Almamu/sa_modern/pull/4760).
- **Verified:** with a copy of a Windows `gta_sa.set`: 9 bindings reset before; the controls section identical to the
  Windows file after.
- **Frame-rate related:** no.

### The European release's languages (French, German, Italian)

- **Symptom:** PC 1.0's US exe offers only English and Spanish in Options > Language, so the European release's
  `french.gxt`, `german.gxt` and `italian.gxt` can't be chosen even when copied into `text/`.
- **Cause:** not a bug: the US exe's language screen (`aScreens`'s screen 28) has two entries, and
  `InitialiseLanguage` takes Spanish for a Spanish user, else English. The code behind them handles all five
  languages (`ProcessPCMenuOptions`, `CText::Load`).
- **Fix:** `InitialiseLanguages` (`GTA_PORT`) lists every language whose GXT is in `text/` in the language screen
  (PC's order, English always, Back last), and the locale (Linux, macOS) or the user's language (Windows) picks its
  language at start when its file is there, else English. A saved language in `gta_sa.set` wins, as on PC. The
  German and French rules stay PC's: French text sets the French game, German text the normal one (PC's German
  rules follow `m_SystemLanguage`, which this exe never sets). The two PC bugs found on the way are on [[Fixes]]
  ("A language without its .gxt crashes at start", "The French and German title movie").
- **Where:** `InitialiseLanguages`, `src/Game/FrontEnd/Frontend_PC.cpp`; `InitialiseLanguage` in
  `port/linux/platform/osw_linux.cpp` and `src/Game/win/osw.cpp`.
- **PR:** [#5462](https://github.com/Almamu/sa_modern/pull/5462) (#4427).
- **Verified:** headless i386 port with the US files under gdb: French, German and Spanish locales give English,
  English and Spanish, the screen listing English, Spanish and Back; with a test `italian.gxt` (a copy of
  `spanish.gxt`) the Italian locale gives Italian and the screen lists Italian; picking French with a test
  `french.gxt` loads it (its text), sets the French game, saves `gta_sa.set`, and the next start comes back in French.
  Needs the European files for a check with real French, German and Italian text. The 32-bit Windows release
  (with `GTA_PORT` since [#5465](https://github.com/Almamu/sa_modern/pull/5465)) on Windows 11 with a test
  `german.gxt`: the screen lists English, German and Spanish, and German can be chosen.
- **Frame-rate related:** no.

---

## Building

### DirectDrawCreateEx at run time on x64

- **Symptom:** the IDE projects' Normal x64 configuration couldn't link: there is no x64 `ddraw.lib` in the Windows
  SDK 7.0A/7.1 or the June 2010 DirectX SDK.
- **Cause:** `ddrawGetAvailableVidMem` calls `DirectDrawCreateEx` directly.
- **Fix:** on 64-bit Windows builds it gets `DirectDrawCreateEx` from `DDRAW.DLL` at run time, as
  `GetDirectXVersion` already does.
- **Where:** `ddrawGetAvailableVidMem`, `src/Game/win/osw.cpp` (`GTA_PORT` and `_WIN64`).
- **PR / issue:** [#4920](https://github.com/Almamu/sa_modern/pull/4920) /
  [#4900](https://github.com/Almamu/sa_modern/issues/4900).
- **Verified:** VS2010 and VS2025 Normal x64 build on Windows 11, the exe has no DDRAW.dll import, and the game reaches
  Grove Street.
- **Frame-rate related:** no.

### Built without any SDK of the original's time (no deps zip)

- **Symptom:** every sa_modern build needed `gtasa-buildtools.zip`'s third-party SDKs: RenderWare 3.6's headers,
  DirectX 9.0b, VS.NET 2002's C runtime, QuickTime 6, the Windows Media Format SDK, Ogg Vorbis, and EAX.
- **Cause:** the decompiled source was written against them, as the original was.
- **Fix:**
  - RenderWare's public headers are sa_modern's own (`src/RenderWare/include`), written from `src/RenderWare` and
    Android's RWMBR headers and checked against the SDK's sizes, offsets and compiled objects.
  - The Windows exes, x86 and x64, are built by MSVC with the Windows SDK (`tools/windows.py`).
  - The 32-bit exe takes the ports' OpenAL audio and FFmpeg user tracks, as the 64-bit one did. Movies stay
    DirectShow.
  - `eax.h` is a minimal one of our own.
  - D3DX, OpenAL Soft and FFmpeg are downloaded from their publishers with pinned sha256s.
- **Where:** `src/RenderWare/include`, `src/Game/Audio/eax.h`, `tools/windows.py`, `tools/windows_libs.py`,
  `tools/windowsrender.py`, `ide/vs2025`; docs/renderware-headers.md and docs/third-party.md.
- **PR / issue:** [#5484](https://github.com/Almamu/sa_modern/pull/5484) /
  [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:**
  - The objects built against the new headers are identical to the SDK's on Linux i386 (604 of 605) and 32-bit
    Windows (464 of 470); the rest differ only where an equivalent float conversion is written differently.
  - CI and a release dry run pass.
  - On the laptop, both MSVC exes reach the menu (through the intro movies), load a save, and drive a car on D3D9.
  - The user tracks play through FFmpeg: `.mp3` and `.wma` on x86, `.m4a` on x64.
- **Frame-rate related:** no.
