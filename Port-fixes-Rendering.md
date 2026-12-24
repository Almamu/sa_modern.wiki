[← Back to Port fixes](Port-fixes)

## Rendering

**Contents (21 entries)**

- [Widescreen: the radar's player arrow narrow and skewed on wide screens](#widescreen-the-radars-player-arrow-narrow-and-skewed-on-wide-screens)
- [SubUrban's mirror shows a squashed picture instead of the reflection](#suburbans-mirror-shows-a-squashed-picture-instead-of-the-reflection)
- [Widescreen: the minigames' full-screen screens show the world at the sides](#widescreen-the-minigames-full-screen-screens-show-the-world-at-the-sides)
- [Widescreen: the HUD far out at the sides of wide screens](#widescreen-the-hud-far-out-at-the-sides-of-wide-screens)
- [Widescreen: the menus and the map screen stretched on wide screens](#widescreen-the-menus-and-the-map-screen-stretched-on-wide-screens)
- [Widescreen: the HUD, loading screens and movies stretched on wide screens](#widescreen-the-hud-loading-screens-and-movies-stretched-on-wide-screens)
- [Widescreen: the world stretched on wide screens (Hor+ field of view)](#widescreen-the-world-stretched-on-wide-screens-hor-field-of-view)
- [Peds and CJ invisible on 64-bit Windows](#peds-and-cj-invisible-on-64-bit-windows)
- [Coronas cut off or hidden](#coronas-cut-off-or-hidden)
- [The HUD's weapon icon disappears on the jet pack](#the-huds-weapon-icon-disappears-on-the-jet-pack)
- [CJ's real-time shadow is upside down](#cjs-real-time-shadow-is-upside-down)
- [CJ's real-time shadow is offset and unblurred](#cjs-real-time-shadow-is-offset-and-unblurred)
- [Fog clamped per vertex instead of per pixel](#fog-clamped-per-vertex-instead-of-per-pixel)
- [GL draws could read overwritten vertices](#gl-draws-could-read-overwritten-vertices)
- [Skin reinstance with four bone weights](#skin-reinstance-with-four-bone-weights)
- [A resolution change in play overruns the heap](#a-resolution-change-in-play-overruns-the-heap)
- [Only part of the frame is colour-filtered after a resolution change (clang Windows exe)](#only-part-of-the-frame-is-colour-filtered-after-a-resolution-change-clang-windows-exe)
- [The intro movies have red and blue swapped](#the-intro-movies-have-red-and-blue-swapped)
- [Periodic hitches on the Mac (Metal shader compiles)](#periodic-hitches-on-the-mac-metal-shader-compiles)
- [Smooth Gradients: colour banding in skies, fog and skin (a setting)](#smooth-gradients-colour-banding-in-skies-fog-and-skin-a-setting)
- [A property's price over its pickup drawn dark and outlined](#a-propertys-price-over-its-pickup-drawn-dark-and-outlined)

---

### Widescreen: the radar's player arrow narrow and skewed on wide screens

- **Symptom:** on a wide screen, the radar's player arrow was narrower than it was high (0.75 on 16:9, 0.56 on 21:9),
  and as it turned it became a skewed diamond. The map screen's legend icons were narrowed too. Every HUD Aspect and
  HUD Scale was affected.
- **Cause:** PC sizes the arrow `SCALE_HUD_X` both ways (the legend icons `HUD_MULT_X` both ways), so they are square on
  its stretched screen. The HUD's 4:3 transform (below) narrows x and not y, so they came out narrow. Everything sized X
  across and Y down (the disc, its mask, blips, north) already kept PC's 4:3 shape.
- **Fix:** always on: their height is the width's length on the screen (`CSprite2d::SquareHeight`: the width times the
  transform's x scale over its y scale; 1 outside it, PC's), so they are square at every aspect and HUD setting, and
  the arrow turns as a square.
- **Where:** `src/Game/FrontEnd/Radar.cpp` (`CRadar::DrawBlips`, `CRadar::DrawLegend`), `src/Game/Renderer/sprite2d.h`.
- **PR / issue:** [#5700](https://github.com/Almamu/sa_modern/pull/5700) /
  [#5675](https://github.com/Almamu/sa_modern/issues/5675).
- **Verified:** the x86-64 Linux port, on foot and in a car, at 1440x1080 (4:3), 1920x1080 and 2560x1080, HUD Aspect
  4:3 and Widescreen, HUD Scale 100 and 150%, three headings, with the arrow's corners logged as drawn. Before, its
  sides were 0.81 : 1 at 79 deg (16:9) and 0.67 : 1 at 68 deg (21:9). After, they are 1 : 1 at 90 deg everywhere, the
  4:3 screen's to a hundredth of a pixel. Before is on the left (red "BEFORE"), after on the right (green "AFTER").

  ![on foot](images/5675/radar-arrow-on-foot.jpg)

  ![in a car](images/5675/radar-arrow-in-car.jpg)

  ![map legend](images/5675/map-legend.png)

- **Frame-rate related:** no.

### SubUrban's mirror shows a squashed picture instead of the reflection

- **Symptom:** the mirror at the end of the SubUrban shops' changing corridor showed a squashed, sideways picture with
  black around it on every port renderer (GL ES, Vulkan, Metal), where PC shows the corridor reflected with CJ in it.
- **Cause:** `CMirrors::RenderMirrorBuffer` draws the reflection over the screen, then (for SubUrban) an Im3D quad on
  the mirror's plane with vertex alpha off and blend ZERO / ONE, only to write its depth. D3D9's Im3D submit turns
  vertex alpha blending on for any draw not flagged `rwIM3D_ALLOPAQUE`, so the colour stays; the ports' Im3D submit
  (Android's) kept the caller's "off", and the quad painted the mirror's buffer over the reflection.
- **Fix:** always on: the ports' Im3D submit sets vertex alpha blending as D3D9's does (on unless
  `rwIM3D_ALLOPAQUE`, and left so).
- **Where:** `port/linux/renderer/RWMBR/SDK/src/pipe/p2/mbr/nodeOpenGLSubmitNoLight.cpp`.
- **PR / issue:** [#5698](https://github.com/Almamu/sa_modern/pull/5698) /
  [#5697](https://github.com/Almamu/sa_modern/issues/5697).
- **Verified:** the x86-64 Linux port with the scene hook, the camera in the corridor facing the mirror: Vulkan on RADV
  and lavapipe and GL ES, before and after, against the Windows x86 exe's D3D9 on a GTX 1050; other scenes unchanged.

  ![BEFORE (top) / AFTER (middle), PC D3D9 below](images/5697/suburban-mirror.png)

- **Frame-rate related:** no.

### Widescreen: the minigames' full-screen screens show the world at the sides

- **Symptom:** on a wide screen, a minigame's own full-screen picture sat in the 4:3 box in the middle with the 3D
  world at its sides, and what it draws past PC's screen (the bee game's sky, Duality's and Go Go Space Monkey's tiles,
  enemies flying in) showed there too: the arcade games, video poker (blue sides), the Inside Track betting screen, the
  bike, boat, driving and flight schools' menus and the airport's ticket machine.
- **Cause:** the HUD's 4:3 box (below) takes the scripts' sprites and rectangles in; only a rectangle across the whole
  screen still covered it.
- **Fix:** always on: when a script's opaque sprites and rectangles cover the 640 x 448 screen between them (tiles
  included), the sides outside the box are black for that frame, drawn over them as the menus' are. Normal play, the
  table games (blackjack, roulette, slots, pool) and the lowrider and dance contests keep the world at the sides. At
  4:3 nothing changes.
- **Where:** `src/Game/Control/script.cpp` (`CTheScripts::DrawScriptSpritesAndRectangles`).
- **PR / issue:** [#5633](https://github.com/Almamu/sa_modern/pull/5633) /
  [#5632](https://github.com/Almamu/sa_modern/issues/5632).
- **Verified:** the Linux port at 1280x720 and 2560x1080, each screen reached with a test script; 1024x768 unchanged
  (0 pixels apart). Before is on the left (red "BEFORE"), after on the right (green "AFTER"), 16:9 on top, 21:9 below.

  Let's Get Ready to Bumble:

  ![Let's Get Ready to Bumble](images/5632/bee-play.jpg)

  Go Go Space Monkey:

  ![Go Go Space Monkey](images/5632/monkey-play.jpg)

  Video poker:

  ![Video poker](images/5632/videopoker.jpg)

  Bike school's menu:

  ![Bike school's menu](images/5632/bikeschool.jpg)

  Normal play (unchanged):

  ![Normal play (unchanged)](images/5632/normal-play-unchanged.jpg)

- **Frame-rate related:** no.

### Widescreen: the HUD far out at the sides of wide screens

- **Symptom:** after the HUD stopped stretching (below), it was anchored to the screen's edges: on 21:9 or 32:9 the
  radar, the money, the weapon and the wanted stars sat far out at the sides, out of view. The text-only loading
  screens (`MessageScreen`, TxdLoad's progress screen) still stretched.
- **Cause:** each element kept its place measured from the left or right edge of the whole screen (`HUD_X`,
  `HUD_RIGHT_X` on a 4:3-shaped scale).
- **Fix:** always on: the HUD and every in-game 2D element (radar, player info, stars, vehicle and area names, timers,
  help box, subtitles, mission text, crosshairs and scopes, the scripts' text, rectangles, sprites and menus), the
  loading screens, `MessageScreen` and TxdLoad's screen are laid out as on PC and drawn as a 4:3 screen in the middle,
  through the same 2D transform as the menus (`CSprite2d::BeginCentred43`). The 3D world still fills the screen. The
  cutscene borders, the scopes' black surround, the fades, a script's full-screen rectangle, the video cameras'
  overlays and the loading screens' black sides still cover the whole screen. The 3rd-person aim follows the crosshair
  into the box. At 4:3 nothing changes.
- **Where:** `src/Game/Renderer/sprite2d.cpp`, `Sprite.cpp`, `specialfx.cpp`, `src/Game/Core/Main.cpp`
  (`Render2dStuff`), `Camera.cpp` (the aim), `dma.h`, `src/Game/FrontEnd/hud.cpp`, `loadingscreen.cpp`,
  `Frontend.cpp` (`MessageScreen`), `src/Game/RwStuff/TxdLoad.cpp`, the scripts' commands.
- **PR / issue:** [#5573](https://github.com/Almamu/sa_modern/pull/5573) /
  [#5554](https://github.com/Almamu/sa_modern/issues/5554).
- **Verified:** the port at 1280x720, 2560x1080 and 3840x1080 (1024x768 unchanged); the aim's ray lands on the
  crosshair at every size. Before is on the left (red "BEFORE" caption: edge-anchored HUD), after on the right (green
  "AFTER" caption: centred 4:3), one row per resolution.

  On foot (before left, after right):

  ![on foot](images/widescreen/step5-hud-centred/onfoot.jpg)

  In a car (before left, after right):

  ![car](images/widescreen/step5-hud-centred/car.jpg)

  Sniper scope (before left, after right):

  ![sniper](images/widescreen/step5-hud-centred/sniper.jpg)

  Message screen (before left, after right):

  ![message screen](images/widescreen/step5-hud-centred/msgscreen.jpg)

  Videos (after): [16:9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/widescreen/step5-hud-centred/after-16x9-1280x720.mp4), [21:9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/widescreen/step5-hud-centred/after-21x9-2560x1080.mp4).
- **Frame-rate related:** no.

### Widescreen: the menus and the map screen stretched on wide screens

- **Symptom:** on a wide screen the menus, the map screen and the mouse pointer were stretched over the whole width.
- **Cause:** the front end is laid out on a 640-wide screen scaled by the screen's width (`CMenuManager::StretchX`).
- **Fix:** the front end is laid out as on PC and drawn as a 4:3 screen in the middle with black at the sides: a 2D
  transform on every vertex `CSprite2d` makes (`CSprite2d::ScreenX`), set around `DrawFrontEnd`. The mouse is taken
  back through it, so hovering, clicks, sliders and the map's drag line up. Always on, as the rest of widescreen.
- **Where:** `src/Game/Renderer/sprite2d.cpp`, `src/Game/Core/Main.cpp` (`drawMenu`),
  `src/Game/FrontEnd/Frontend_PC.cpp`.
- **PR / issue:** [#5559](https://github.com/Almamu/sa_modern/pull/5559) /
  [#5554](https://github.com/Almamu/sa_modern/issues/5554).
- **Verified:** the port at 1280x720 and 2560x1080 (and 1024x768 unchanged); the pointer drawn where the real one is.
  Before (left, red "BEFORE" caption: menus stretched) and after (right, green "AFTER" caption):

  Pause menu (before left, after right):

  ![pause](images/widescreen/step3b-frontend/pause.jpg)

  Map screen (before left, after right):

  ![map](images/widescreen/step3b-frontend/map.jpg)
- **Frame-rate related:** no.

### Widescreen: the HUD, loading screens and movies stretched on wide screens

- **Symptom:** with the Hor+ world (below), the HUD still stretched with the screen: an oval
  radar and scopes, wide text and icons. The loading screens' art and the intro movies were stretched too.
- **Cause:** the HUD is laid out on a 640 x 448 screen scaled by the screen's width (`HUD_MULT_X`); the splashes and
  the movies are drawn over the whole screen.
- **Fix:** always on: on a screen wider than 4:3, the HUD's horizontal scale is a 4:3 screen's as high as this
  one, so every element keeps its shape and its left or right anchor. Subtitles and the scripts' text, menus and panels
  are placed about the middle. The splashes and the movies keep their shape with black at the sides.
- **Where:** `src/Game/Core/dma.h`, `src/Game/FrontEnd/hud.cpp`, `Radar.cpp`, `loadingscreen.cpp`, the scripts'
  commands (`script4.cpp`, `script10.cpp`, `script12.cpp`), `src/Game/win/osw.cpp` (movies),
  `port/linux/movie/dshow_ffmpeg.cpp`.
- **PR / issue:** [#5558](https://github.com/Almamu/sa_modern/pull/5558) /
  [#5554](https://github.com/Almamu/sa_modern/issues/5554).
- **Verified:** the port at 1280x720, 2560x1080 and 3840x1080 (and 1024x768 unchanged), and the Windows exe's movie at
  1920x1080. In each grid, before is on the left (red "BEFORE" caption: the HUD stretched) and after on the right
  (green "AFTER" caption), one row per resolution:

  On foot (before left, after right):

  ![on foot](images/widescreen/step3-hud/onfoot.jpg)

  Sniper scope (before left, after right):

  ![sniper](images/widescreen/step3-hud/sniper.jpg)

  Loading screen (before left, after right):

  ![loading](images/widescreen/step3-hud/loading.jpg)

  Intro movie, Windows exe (before left, after right):

  ![movie](images/widescreen/step3-hud/movie-windows.jpg)
- **Frame-rate related:** no.

### Widescreen: the world stretched on wide screens (Hor+ field of view)

- **Symptom:** on a 16:9, 21:9 or 32:9 screen the world was 4:3's view stretched (PC's Widescreen row off), or a
  fixed 16:9 that cut height (the row on). CJ and the cars looked wide, coronas oval.
- **Cause:** `CameraSize` sets the view window from a 4:3 (or the row's 16:9) aspect, not the screen's; the frustum,
  the 3rd-person aim, the sprites' screen size and the sky assume the same 4:3 width.
- **Fix:** always on (the user's choice; Display Setup's Widescreen row is gone since
  [#5559](https://github.com/Almamu/sa_modern/pull/5559)): Hor+, 4:3's vertical field of view with the horizontal one
  widened by the screen's aspect over 4:3's in the view window, the frustum, the aim, the camera collision, the sprites
  and the sky. At 4:3 that's PC's picture, but cutscenes lose PC's 5:4 squash. The cutscene borders are always drawn.
- **Where:** `src/Game/Renderer/Draw.cpp`, `src/Game/RwStuff/RwCam.cpp`, `src/Game/Core/Camera.cpp`, `player.cpp`,
  `Sprite.cpp`, `occlusion.cpp`, `clouds.cpp`.
- **PR / issue:** [#5557](https://github.com/Almamu/sa_modern/pull/5557) /
  [#5554](https://github.com/Almamu/sa_modern/issues/5554).
- **Verified:** the port at 1024x768, 1280x720, 2560x1080 and 3840x1080: off unchanged; on, 4:3 unchanged and wider
  screens show more at the sides; the aim ray lands on the crosshair. In each grid, before is on the left (red
  "BEFORE: widescreen off" caption: PC's picture) and after on the right (green "AFTER: widescreen on" caption: the
  picture now, with no setting), one row per resolution:

  On foot (before left, after right):

  ![on foot](images/widescreen/step2-hor-plus/onfoot.jpg)

  In a car (before left, after right):

  ![car](images/widescreen/step2-hor-plus/car.jpg)

  The intro cutscene (before left, after right):

  ![cutscene](images/widescreen/step2-hor-plus/cutscene.jpg)
- **Frame-rate related:** no.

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

### Smooth Gradients: colour banding in skies, fog and skin (a setting)

![BEFORE / AFTER: the night sky, Linux OpenGL](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-gl-sky-night.png)

- **Symptom:** visible bands in the sky's gradients, fog, dark scenes and on characters close up, on every renderer
  (the user's report, #5614).
- **Cause:** PC's own, not a port bug (#5614's measurements): the frame is 8 bits a channel, and
  `CPostEffects::ColourFilter` adds the front buffer's copy to it twice, a gain of 1.5 to 2.1, which leaves 40-60% of
  the levels empty; the brightness ramp then re-quantises it at 8 bits. The ports match PC's D3D9 to a quarter of a
  level.
- **Fix (a setting, on by default):** Display Setup > Advanced's **Smooth Gradients** row (`FED_SMG`, all five
  languages). On, the back buffer and the camera textures the post effects copy it into are 16 bits a channel (unorm,
  clamped as PC's 8-bit ones: the same maths at more precision), and the swap dithers the 8-bit output by up to one
  level (the ports also read the gamma ramp at its 16 bits). Direct3D 9 draws into a 16-bit target standing in for
  its back buffer and dithers it with a pixel shader at the flip. A device without 16-bit targets gets the dither
  alone (GL, Vulkan) or PC's frame (D3D9), said by the trace and the diagnostics line. It applies at the next frame
  on every renderer, with no restart, and is kept as `SmoothGradients` in settings.ini (the Windows registry); it's
  on by default (the user's choice after testing it), `SmoothGradients=0` is off, and off is PC's picture, unchanged.
- **Where:** `port/linux/renderer/glue/smooth_glsl.h`, `rwmbr_gl.cpp`, `rwmbr_os.cpp`, `rq/es2/RQES2Texture.cpp`,
  `rq/vulkan/` (Device, State, Texture, GLSL), `rq/metal/`; `src/RenderWare/driver/d3d9/d3d9device.c`,
  `src/Game/RwStuff/d3d9raster.c`; the row in `src/Game/FrontEnd/` (Frontend_PC.cpp's `GetSmoothGradients`).
- **PR / issue:** [#5616](https://github.com/Almamu/sa_modern/pull/5616) (draft) / [#5614](https://github.com/Almamu/sa_modern/issues/5614) (sa_data_files#11 for
  the text).
- **Verified:** Linux x86-64 GL and Vulkan (RX 5700 XT) and the Windows x86 exe's D3D9, GL and Vulkan (GTX 1050):
  with the row on, the sky boxes' empty levels go from 8-39% to 0% and the steps of 2 or more from 24-79% to 0.1-0.6%,
  CJ's vest at 23:30 from 38-54% empty to 0%; the look is otherwise unchanged (8x8 block means within 0.2-0.6 of a level).
  Off, the main menu is identical to main's pixel for pixel, and the scenes' still parts too. The menu's toggle switched
  each Windows renderer at once. Not yet run on a Mac (Metal builds in CI).

  Crops are contrast-stretched alike (the bands show), and point-scaled:

  ![BEFORE / AFTER: the sunset sky, Linux OpenGL](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-gl-sky-sunset.png)
  ![BEFORE / AFTER: CJ at night, Linux OpenGL](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-gl-cj-night.png)
  ![BEFORE / AFTER: CJ at night, real contrast](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-gl-cj-night-plain.png)
  ![BEFORE / AFTER: CJ close up, Linux OpenGL](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-gl-cj-close.png)
  ![BEFORE / AFTER: the sunset sky, Windows Direct3D 9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-d3d9-sky-sunset.png)
  ![BEFORE / AFTER: CJ at night, Windows Direct3D 9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-d3d9-cj-night.png)
  ![BEFORE / AFTER: the night sky, Windows Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-vulkan-sky-night.png)
  ![BEFORE / AFTER: the night sky, Linux Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-vulkan-sky-night.png)
  ![BEFORE / AFTER: CJ at night, Linux Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/linux-vulkan-cj-night.png)
  ![BEFORE / AFTER: the night sky, Windows Direct3D 9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-d3d9-sky-night.png)
  ![BEFORE / AFTER: CJ close up, Windows Direct3D 9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-d3d9-cj-close.png)
  ![BEFORE / AFTER: CJ at night, Windows OpenGL](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/win-opengl-cj-night.png)
  ![BEFORE / AFTER: the menu row](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/menu-before-after.png)
  ![AFTER: a fresh user folder, on by default](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5614/menu-fresh-default-on.png)
- **Frame-rate related:** a little: the 16-bit targets cost bandwidth (Windows Vulkan on the GTX 1050 at 1920x1080:
  200-246 fps off, 173-237 on; see the PR).

### A property's price over its pickup drawn dark and outlined

- **Symptom:** the price over a property for sale (the "$30000" over the Santa Maria Beach house's pickup) was drawn,
  from time to time, dark, opaque and with a black outline, where 1.0 draws a translucent pink that fades with
  distance. The number itself was right. From v0.2.2.
- **Cause:** `CPickups::RenderPickUpText` sets the colour, scale, style and alignment but not the outline, drop shadow
  or the font's other settings: it prints with whatever the last text left. PC printed it at the top of
  `Render2dStuff`, ahead of the HUD; the widescreen HUD box (#5573) moved it after the HUD, so it took the HUD's last
  text's settings, the outline among them.
- **Fix:** it is still printed after the HUD (outside the 4:3 box), but with the font settings as they stood where PC
  printed it (a copy of `CFont::Details` taken there); the HUD's settings are put back after it.
- **Where:** `src/Game/Core/Main.cpp` (`Render2dStuff`), `src/Game/Renderer/font.cpp` / `font.h`
  (`CFont::GetDetails`, `SetDetails`).
- **PR / issue:** [#5625](https://github.com/Almamu/sa_modern/pull/5625) /
  [#5624](https://github.com/Almamu/sa_modern/issues/5624).
- **Verified:** a test script putting CJ at three Los Santos properties for sale, on the US 1.0 exe under wine and on
  the x86-64 Linux port (Vulkan, 1024x768), main and the fix: the fix draws the price as 1.0 at every frame sampled.

  ![PC 1.0 / BEFORE / AFTER: the price zoomed](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5624/price-before-after.png)
  ![PC 1.0 / BEFORE / AFTER: the Verona Beach apartment](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5624/full-ven.png)

  Clips: [BEFORE](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5624/beach-before.mp4), [AFTER](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5624/beach-after.mp4).

### Rare hitches of 0.1-0.9 s while streaming on the GL renderer

- **Symptom:** now and then, on the GL ES renderer, one frame took 0.1-0.9 s while new textures streamed in. It was
  rare (a few times an hour), and never happened on Vulkan.
- **Cause:** the GL backend gave Mesa each mip from the game's memory, and Mesa copied it through upload staging
  buffers of its own. Now and then that needed a new 2 MB buffer from the kernel. When the system's memory was
  fragmented, the kernel compacted memory before handing one out, and that could take hundreds of milliseconds. The
  render queue's thread waited in `glCompressedTexImage2D`, and the main thread waited for it. Vulkan's backend
  already copies through staging memory it allocated once.
- **Fix:** mips go through a 16 MB pixel unpack buffer, made at the first upload and used as a ring of four parts
  with a fence each. The bytes uploaded are the same. Contexts without GL ES 3.0 (or desktop GL 3.2) buffer
  mapping, and mips over 4 MB, upload as before.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/es2/RQES2Texture.cpp` (`UploadRingCopy`, `RQ_Command_rqTextureMip`).
  It applies to the GL renderer on Linux and on the Windows exes.
- **PR / issue:** [#5725](https://github.com/Almamu/sa_modern/pull/5725) /
  [#5722](https://github.com/Almamu/sa_modern/issues/5722).
- **Verified:** x86-64 Linux port on an RX 5700 XT (GL ES and Vulkan), with flights and a drive at 30 and 144 fps.
  Summed over the GL ES runs: frames over 50 ms 6 -> 0, TXD conversion max 82 ms -> 2.8 ms, and Mesa's GTT
  allocations in play 1,810 -> 48. Vulkan is unchanged.

  ![BEFORE / AFTER: TXD conversion and frame times](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5722/txd-conversion-and-frame-ccdf.png)
  ![BEFORE / AFTER: a 30 fps drive](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5722/hitch-timeline-drive-30fps.png)

### Hitches of 11-67 ms on Vulkan on a first start and at night (pipelines made at draws)

- **Symptom:** on the Vulkan renderer, a first start (or the first after a driver update) stuttered for about ten
  seconds after the load, with frames of 11-67 ms; and on later starts, new kinds of scene (Grove Street at night)
  still gave frames of 40-60 ms, late frames at the 30 fps cap too.
- **Cause:** a Vulkan pipeline missing at a draw was made there, on the render queue's thread, 3-9 ms each without the
  driver's cache. The pipeline list made at the start didn't help: its warm-up ran when the shaders were prebuilt, at
  640x480 with one sample and 8-bit colour, so with antialiasing or Smooth Gradients none of its pipelines matched the
  draws; the compiled-in list was a one-sample play-through's and had no night shaders. A cold start made 150
  pipelines at draws (540 ms), Grove Street at night 205.
- **Fix:** the warm-up makes its pipelines for the samples and colour format the settings ask for, and again when the
  back buffer changes; the compiled-in lists hold 422 pipelines and 139 shader sets (night included). Where the
  driver has `VK_EXT_graphics_pipeline_library` (RADV, NVIDIA, ANV), the warm-up also makes each shader's parts, and
  a draw whose pipeline isn't made yet links one from them in a fraction of a millisecond; the whole one replaces
  it. Elsewhere a draw into the back buffer is left out for the frame or two its pipeline takes. Nothing a player
  sees changes.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/vulkan/RQVKState.cpp` (`WarmTargetsChanged`, `LinkForDraw`,
  `PrepareDraw`), `RQVKDevice.cpp`, `RQVKPipelineDefaults.h`, `gl2toes2/ImplShaderDefaults.h`. It applies to the
  Vulkan renderer on Linux and the Windows exes.
- **PR / issue:** [#5790](https://github.com/Almamu/sa_modern/pull/5790) /
  [#5785](https://github.com/Almamu/sa_modern/issues/5785).
- **Verified:** x86-64 Linux port on an RX 5700 XT (RADV), 2560x1440, MSAA 4, Smooth Gradients. Cold start: 150 -> 0
  pipelines made at draws, worst frame 64.6 -> 16 ms. Grove Street at midnight: 205 -> 0, worst frame 57 -> 28 ms
  uncapped, and 60.5 -> 34.5 ms (no late frames) at 30 fps. A 30-minute flight, video mode changes, a save loaded.

  ![BEFORE / AFTER: Vulkan cold start](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5785/5785-cold-start.png)
  ![BEFORE / AFTER: Grove Street at midnight, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5785/5785-night-30fps.png)

### Frames spent waiting on the render queue (GL and Vulkan)

- **Symptom:** in busy views (flying over a city, driving through LS) the GL and Vulkan renderers ran well below what
  the GPU could do, with stretches of 15-50 ms frames.
- **Cause:** the renderers' render queue (Android's) was a 1 MB buffer filled from its start. A busy frame of PC's
  queues 8-9 MB, so the main thread filled it 7-9 times a frame and each time waited until the render thread had run
  all of it; and both threads took one lock at every command, 2,000-3,700 times a frame.
- **Fix:** the queue is an 8 MB ring: the main thread writes into what the render thread has already run and waits
  only when it's a whole ring ahead. The two threads hand it over with atomic loads and stores instead of the lock.
  Readbacks, the renderer's close and each frame's end still wait for the queue as before. Nothing a player sees
  changes.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/RenderQueue.cpp` and `.h` (every renderer but D3D9, on Linux, Windows
  and macOS), `port/windows/renderer/win32_compat.h`.
- **PR / issue:** [#5792](https://github.com/Almamu/sa_modern/pull/5792) /
  [#5786](https://github.com/Almamu/sa_modern/issues/5786).
- **Verified:** x86-64 Linux port on an RX 5700 XT, 2560x1440, MSAA 4, draw distance 4, uncapped: Vulkan flight
  169 -> 236 fps (p99 17.6 -> 7.7 ms, worst frame 49.7 -> 12.2 ms), GL ES 2 flight 204 -> 304 fps (p99 13.6 -> 8.0
  ms), LS drive and Grove Street 40-65% faster on both; at the 30 fps cap no change. 30-minute flights on both
  renderers, video mode changes, saves loaded; screenshots at fixed points match.

  ![BEFORE / AFTER: Vulkan flight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5786/5786-vulkan-flight.png)
  ![BEFORE / AFTER: GL ES 2 flight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5786/5786-gles2-flight.png)

### A ghosted copy of the frame in `$GTASA_PORT_WINDOWED`'s window (Retina Macs, or after a resize)

- **Symptom:** in a window opened with `$GTASA_PORT_WINDOWED` (not the Display Mode's Windowed), the colour filter
  blended a second copy of the frame over the scene, scaled up and shifted: on a Retina Mac at once (scale1's Metal
  evidence for render scale), on Linux after the window was resized.
- **Cause:** since #5809 the SDL window layer drew the game at the window's size in pixels for that window too (2560x1440
  for a Retina window of 1280x720 points), but the game's Display Mode stayed Full Screen, so PC's per-frame
  `CameraSize(camera, NULL)` put the mode's size back on the camera. The camera's copy of the frame for the post
  effects then covered only part of the back buffer and was drawn back over all of it.
- **Fix:** only the Display Mode's Windowed (or a mode that isn't full screen) draws the game at the window's pixels;
  `$GTASA_PORT_WINDOWED`'s window of a full-screen mode is drawn at the mode's size and scaled to the window, as before
  #5808 and as the docs describe it. The Metal backend and `RwCam.cpp` are unchanged.
- **Where:** `port/linux/platform/window_sdl2.cpp` (`ShowMode`, `PortWindowPollEvent`): the Linux and macOS ports.
- **PR / issue:** [#5823](https://github.com/Almamu/sa_modern/pull/5823) /
  [#5822](https://github.com/Almamu/sa_modern/issues/5822).
- **Verified:** Mac (M4 Pro, Metal), the scene hook's Grove Street: `$GTASA_PORT_WINDOWED` at the default size and
  resized to 1000x700 points (ghosted before, clean after); the Display Mode's Windowed at the default size (2560x1440)
  and resized (2000x1400), Full Screen and Borderless: clean before and after.

  ![BEFORE / AFTER: GTASA_PORT_WINDOWED on a Retina Mac](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5822/mac-env.jpg)

### Blending on Vulkan with MSAA cost 3.5 times GL ES 2's (clouds, rain, smoke)

- **Symptom:** on Vulkan with Antialiasing (MSAA), every alpha-blended layer was slow: 0.46 ms for a screen-covering
  one at 2560x1440 with 4x and Smooth Gradients on an RX 5700 XT, against 0.18 ms on GL ES 2. Flying into PC's
  volumetric cloud bank went to 35 ms a frame, and rain was 11 ms.
- **Cause:** the Vulkan backend drew the multisampled back buffer in `VK_IMAGE_LAYOUT_GENERAL`. In that layout RADV
  keeps a multisampled image's colour compression (FMASK) off, so every blend read and wrote all four samples of
  every pixel.
- **Fix:** the multisampled back buffer is drawn in `COLOR_ATTACHMENT_OPTIMAL` and resolved from
  `TRANSFER_SRC_OPTIMAL`. The format, the resolve and the image are unchanged.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/vulkan/RQVKDevice.cpp` (`CreateBackImages`, `BeginRendering`,
  `ResolveBack`): the Vulkan renderer on Linux and Windows.
- **PR / issue:** [#5835](https://github.com/Almamu/sa_modern/pull/5835) /
  [#5826](https://github.com/Almamu/sa_modern/issues/5826).
- **Verified:** x86-64 Linux port, RX 5700 XT (RADV), 2560x1440, MSAA 4x, FXAA, Smooth Gradients, uncapped. Per
  blended layer: 0.459 -> 0.128 ms (GL ES 2: 0.175); with 8-bit targets and 4x: 0.179 -> 0.027 ms (GL ES 2: 0.083);
  without MSAA unchanged (0.108). Whole frames: cloud-bank flight worst second 34.9 -> 10.8 ms (GL ES 2: 13.3), rain
  11.2 -> 3.5 ms, sandstorm 7.7 -> 4.6 ms, Grove Street at night 4.6 -> 3.6 ms. Screenshots of the same frame match
  (no pixel more than 1-2% apart). The Khronos validation layer gave no messages.

  ![BEFORE / AFTER: per-layer blend cost](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5826/5826-layer-cost.png)
  ![BEFORE / AFTER: cloud-bank flight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5826/5826-flight.png)
  ![BEFORE / AFTER: Grove Street at night, same image](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5826/5826-street-identical.jpg)

### 1.5-2 ms a frame of draw submission over a city in clear weather (sorted list, Vulkan pipeline lookup)

- **Symptom:** flying over Los Santos in clear weather (#5827: 250 m at 18:30 in the 13 → 7 blend), 9-15 ms a frame
  while the GPU had time to spare. It was put down to the low clouds, but they and the other cloud, sky, fog and mist
  passes made 0.5 ms or less. The cost follows the weather and the place, not the height: DrawDistanceToFog
  ([#5729](https://github.com/Almamu/sa_modern/issues/5729)) draws out to the fog, about 2,000 draws a frame over
  downtown in EXTRASUNNY_COUNTRYSIDE, 1,100 of them in the sorted alpha list (palms and other draw-last models, and
  fading ones).
- **Cause:** the frame was bound by submitting those draws on the main thread and the render queue's thread, not by
  the GPU (the same at Render Scale 0.5 or without MSAA). Two parts of that grew with the count:
  - PC's `CLinkList::InsertSorted`, which `CVisibilityPlugins` uses for the sorted entity list, walks the list from
    its nearest entry on every insert. That was 1.5 ms of the main thread with 1,100 entries;
  - the Vulkan backend's `PrepareDraw` built each draw's pipeline key as a heap string and looked it up in a map of
    strings, a fifth of the render queue's thread.
- **Fix:** the sorted entity list's insert finds its place by bisection over an array of the list's links in order.
  It finds the place `InsertSorted` finds, so the list and the draw order are PC's. The Vulkan backend checks a
  64-slot cache of the pipelines draws found lately, matched on the shader and the state byte for byte, before the key
  and the map. It's emptied when the warm-up's whole pipeline replaces a linked one. Nothing drawn changes.
- **Where:** `src/Game/RwStuff/VisibilityPlugins.cpp` (`InsertIntoAlphaEntityList`) and `src/Game/Templates/LinkList.h`
  (`InsertBefore`), every build; `port/linux/renderer/RWMBR/SDK/rq/vulkan/RQVKState.cpp` (`DrawPipelineSlot`), Vulkan
  on Linux, Windows and macOS.
- **PR / issue:** [#5839](https://github.com/Almamu/sa_modern/pull/5839) /
  [#5827](https://github.com/Almamu/sa_modern/issues/5827).
- **Verified:** x86-64 Linux port on an RX 5700 XT, Vulkan, 2560x1440, MSAA 4x, Smooth Gradients, Draw Distance 4,
  uncapped. Camera held 250 m over downtown in EXTRASUNNY_COUNTRYSIDE at 18:30: 11.4 → 9.5 ms a frame (medians of 4
  alternating windows each). The issue's flight: 9.6 → 8.9 ms over downtown, 7.1 → 6.4 ms over the whole flight. The
  held frame with the volumetric clouds off (their placement is random) is the same pixel for pixel. The rest of the
  cost is DrawDistanceToFog's draws themselves (4.3 ms with it off at the same spot).

  ![BEFORE / AFTER: the held frame](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5827/5827-frame.png)
  ![BEFORE / AFTER: frame time over the flight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5827/5827-flight.png)

---

[← Back to Port fixes](Port-fixes)
