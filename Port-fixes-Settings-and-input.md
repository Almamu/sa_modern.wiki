[← Back to Port fixes](Port-fixes)

## Settings and input

**Contents (11 entries)**

- [16:9 and 21:9 resolutions missing on Windows; first start at 800x600 and 60 Hz](#169-and-219-resolutions-missing-on-windows-first-start-at-800x600-and-60-hz)
- [A pad's stick held itself down on 64-bit builds](#a-pads-stick-held-itself-down-on-64-bit-builds)
- [Key bindings reset on the first start with a Windows `gta_sa.set`](#key-bindings-reset-on-the-first-start-with-a-windows-gta_saset)
- [The European release's languages (French, German, Italian)](#the-european-releases-languages-french-german-italian)
- [Vertical Sync in the menu](#vertical-sync-in-the-menu)
- [Discord Rich Presence](#discord-rich-presence)
- [Pads through SDL2 on Windows: triggers, right stick, Start, hot-plug, rumble](#pads-through-sdl2-on-windows-triggers-right-stick-start-hot-plug-rumble)
- [Every setting in one readable `sa.ini`](#every-setting-in-one-readable-saini)
- [Key bindings reset at every start on the Windows exes](#key-bindings-reset-at-every-start-on-the-windows-exes)

- [Menu Back and startup skipping wait for release](#menu-back-and-startup-skipping-wait-for-release)
- [F12 saves a screenshot](#f12-saves-a-screenshot)

---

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


### Vertical Sync in the menu

- **Symptom:** the flip in play never tears (#5322), and a player who wanted the least input latency could turn vsync
  off only by hand, with settings.ini's (the registry's) `AllowTearing=1` (#5524) or `$GTASA_PORT_VSYNC=0`, read
  at start. #5486 asked for it as an in-game setting.
- **Cause:** not a bug: PC's menu has no such entry, and Display Setup > Advanced's Widescreen row had just gone
  (widescreen is always on, #5559).
- **Fix:** Display Setup > Advanced has a **Vertical Sync** row in the Widescreen row's old place, On by default
  (#5322's flip: vsync, or MAILBOX above the refresh). Off shows each frame as soon as it's drawn and may tear: Vulkan
  IMMEDIATE (else MAILBOX, FIFO_RELAXED, FIFO), GL swap interval 0, Metal `displaySyncEnabled` off, D3D9
  `D3DPRESENT_INTERVAL_IMMEDIATE`. It applies at once on every renderer (no restart). It's kept as `AllowTearing` in
  settings.ini (the Windows registry), 1 for Off, so older settings carry over. Display Setup's Restore Defaults sets
  it On. Its label is the new text `FED_VSY` in all five languages (sa_data_files, in each release's `text/`).
  `$GTASA_PORT_VSYNC=1` is left as a test override.
- **Where:** `src/Game/FrontEnd/Frontend_PC.cpp` (`GetVerticalSync`), `Frontend.cpp`, `Menus.cpp`; `PlayFlipFlags` in
  `port/linux/platform/osw_linux.cpp` and `src/Game/win/osw.cpp`.
- **PR / issue:** [#5590](https://github.com/Almamu/sa_modern/pull/5590) /
  [#5486](https://github.com/Almamu/sa_modern/issues/5486) (#4427).
- **Verified:** the x86-64 Linux port headless (Vulkan on lavapipe, GL on llvmpipe). Turning the row off and on in the
  pause menu switched the present mode between FIFO_RELAXED and IMMEDIATE (GL's swap interval between 1 and 0) on the
  next frame. The choice persisted across a restart, and Restore Defaults turned it back on.

  Before (left), after (middle) and after with the row toggled off (right):

  ![before and after](images/5486/vsync-menu-before-after.png)
- **Frame-rate related:** yes: Off takes away the wait for the display's refresh; the frame limiter still sets the
  rate.




### Discord Rich Presence

![BEFORE / AFTER (on) / AFTER (toggled off): Display Setup > Advanced](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5599/discord-menu-before-after.png)

- **Symptom:** the player's Discord profile showed nothing of the game (#5599 asked for Rich Presence).
- **Cause:** not a bug: PC's game has no Discord support.
- **Fix:** with the Discord app running, the profile shows the mission's name in the game's language ("Big Smoke"),
  or "On a mission" before its title is shown, "Free roam", "In the main menu" or "Paused"; the zone and its city
  from the GXT ("Ganton, Los Santos"); and the time played. On Linux, macOS and the Windows exes, through our own
  client of Discord's local IPC (no library): a thread of its own, retrying every 20 s, sending only on a change and
  at most every 15 s, silent without Discord. On by default; Display Setup > Advanced's **Discord Presence** row
  (`FED_DRP`, all five languages) turns it off at once, kept as `DiscordPresence` in settings.ini (the Windows
  registry), 1 or 0. Restore Defaults sets it on.
- **Where:** `port/linux/platform/discord_presence.cpp`; hooks in `src/Game/Core/Main.cpp` (`AppEventHandler`),
  `src/Game/Control/script.cpp` (`PRINT_BIG`), `Frontend.cpp`, `Frontend_PC.cpp`, `Menus.cpp`.
- **PR / issue:** [#5602](https://github.com/Almamu/sa_modern/pull/5602) /
  [#5599](https://github.com/Almamu/sa_modern/issues/5599).
- **Verified:** the x86-64 Linux port headless against a fake Discord IPC server (the main menu, free roam, the zone
  changing, Big Smoke's real trigger, the pause menu, the rate limit, the switch, the game's end, no Discord at all),
  and the Windows x64 and x86 exes on real Windows against a fake named-pipe server. Not yet with a real Discord client.

### Pads through SDL2 on Windows: triggers, right stick, Start, hot-plug, rumble

- **Symptom:** on the Windows exes an Xbox pad's triggers and right stick did nothing, the pad's Start didn't pause, a
  pad plugged in after the start was never seen, and no pad ever shook.
- **Cause:** PC reads pads through DirectInput by the driver's numbers. An Xbox pad there has both triggers on one Z axis
  and its right stick on Rx/Ry (SDL_GameControllerDB: `lefttrigger:+a2,righttrigger:-a2,rightx:a3,righty:a4`), and
  `CapturePad` reads triggers only as buttons and the right stick only from Z and Rz. Start isn't PC's JOY12. WinMain
  finds the pads once, and `CPad::StartShake`'s `ShakeDur`/`ShakeFreq` are never played.
- **Fix:** the Windows exes take the Linux and macOS ports' SDL2 pad layer (`pads_sdl2.cpp`, `dinput_pads.cpp`,
  `PadDevices.cpp`), giving SDL's game controllers to PC's pad code as DirectInput devices in PC's PlayStation 2
  adapter layout:
  - every pad SDL knows (XInput, PlayStation, Switch, the database's), or one in a `gamecontrollerdb.txt` in the user
    folder;
  - each trigger a button of its own, and the right stick read;
  - Start pauses;
  - hot-plug, and two pads;
  - the shake on the pad's motors (`SDL_GameControllerRumble`; on the ports too), with a **Vibration** row in
    Controller Setup (on by default) that sets PC's own `m_PrefsUseVibration`. The row's label is PC's own `FEC_VIB`
    text. The setting is kept in settings.ini / the registry as `Vibration`, and Restore Defaults turns it on.

  The window, keyboard and mouse stay Win32/DirectInput. `SDL2.dll` (2.32.10, zlib) ships next to the exe and is
  delay-loaded: without it the exe reads PC's DirectInput pads.
- **Where:** `port/linux/platform/pads_sdl2.cpp`, `pads.h`, `dinput_pads.cpp`; `src/Game/win/PadDevices.cpp`,
  `osw.cpp` (`diPadEnum`, `initPads`, the loop's `PortPadsPump`); `src/Game/FrontEnd/Frontend.cpp`
  (`PadStartJustDown`); `ide/vs2025/windows-libs.targets`, `gtasa.vcxproj`.
- **PR / issue:** [#5639](https://github.com/Almamu/sa_modern/pull/5639) /
  [#5638](https://github.com/Almamu/sa_modern/issues/5638).
- **Verified:** the x86 exe on a GTX 1050 laptop with SDL's virtual game controller (a test-only hook):
  - the menus and play by the pad alone;
  - R2, R2, L2 step the weapon forward, forward, back (the triggers apart);
  - R1 aims, and the right stick turns;
  - Start opens and closes the pause menu;
  - firing a pistol starts the motors (32896 each, 240 ms);
  - hot-plug and a second pad;
  - without `SDL2.dll` it runs on DirectInput.

  x64 builds and loads `SDL2.dll`. Not yet checked with a physical pad on Windows.

  Before (top, red BEFORE caption) and after (below, green AFTER caption):

  ![triggers before and after](images/5638/triggers-before-after.png)
  ![menus and play before and after](images/5638/play-before-after.png)
  ![rumble and hot-plug log](images/5638/rumble-hotplug-log.png)
  ![the Vibration row](images/5638/vibration-row-before-after.png)
- **Frame-rate related:** no (the shake counts down in real time).

### Every setting in one readable `sa.ini`

- **Symptom:** the settings were in three places none of them easy to edit: PC's binary `gta_sa.set` (the menu's
  settings and the controls), and the builds' own settings in the Windows registry
  (`HKCU\Software\Rockstar North Ltd\GTA:San Andreas`) or the ports' `settings.ini`. #5664 asked for one `sa.ini`
  that players can edit.
- **Cause:** not a bug: PC's format, and the registry the builds added to.
- **Fix:** every setting is in `sa.ini` in the user folder, on every platform, in sections (`[Display]`, `[Audio]`,
  `[Controls]`, `[Bindings]`, `[Game]`, `[Port]`) of readable keys: `Resolution=1920x1080x32`, booleans 0/1, a comment
  with each key's range, and one line an action for the controls (`PED_FIREWEAPON=Key:Num0, Key2:LCtrl, Mouse:Left,
  Pad:RB`). The first start with no `sa.ini` imports `gta_sa.set` (with PC's checks) and every registry / `settings.ini`
  value; after that only `sa.ini` is read and written (through `sa.ini.new` and a rename), and the old files are left as
  they are. Hand edits are kept (comments, unknown keys); a value the game can't read gets its default, with a line on
  its output. Every key: [docs/settings.md](https://github.com/Almamu/sa_modern/blob/main/docs/settings.md).
- **Where:** `src/Game/Core/UserSettings.cpp`; `CMenuManager::SaveSettings`/`LoadSettings` (`Frontend_PC.cpp`);
  `ControllerConfig.cpp`; osw.cpp's registry functions; `port/linux/platform/settings.cpp`.
- **PR / issue:** [#5682](https://github.com/Almamu/sa_modern/pull/5682) /
  [#5664](https://github.com/Almamu/sa_modern/issues/5664).
- **Verified:** on the Linux port and the Windows x86 exe, an old folder's `gta_sa.set` and settings (22 menu values, 4
  bindings and 12 port settings changed from the defaults) imported equal in all 103 values, and the menus show what
  origin/main's builds show from the old files; hand edits, a damaged file, Restore Defaults and a menu change written
  back checked on Linux; ctest `user_settings`.

  ![files before / after](images/5664/files-before-after.png)

  ![Windows menus before / after](images/5664/menus-windows.png)
- **Frame-rate related:** no.

### Key bindings reset at every start on the Windows exes

- **Symptom:** on the Windows exes, the player's own key, mouse and pad bindings were back to the defaults at every
  start.
- **Cause:** the same as the Linux port's before #4760: `psSelectDevice` saved the settings as soon as the device
  selection's mode differed from the menu's `m_PrefsResolution`, which it always does at the start (0 until then), and
  at that point the bindings in memory were still WinMain's defaults, so they were written over the player's. PC's
  `WinMain` makes no save there.
- **Fix:** the save waits until WinMain has read the saved controls (`LoadSavedControls`), as the Linux port's does.
- **Where:** `psSelectDevice` and `WinMain`, `src/Game/win/osw.cpp`.
- **PR / issue:** [#5682](https://github.com/Almamu/sa_modern/pull/5682) /
  [#5664](https://github.com/Almamu/sa_modern/issues/5664).
- **Verified:** on the Windows x86 exe (GTX 1050 laptop): origin/main's exe turned four rebound actions back to their
  defaults in one start; with the fix they're kept.

  ![Windows controls before / after](images/5664/windows-controls-before-after.png)
- **Frame-rate related:** no.

---

[← Back to Port fixes](Port-fixes)


### Menu Back and startup skipping wait for release

- **Symptom:** Triangle/Y closed the PS2-style pause menu while still held, so resuming gameplay could make CJ
  leave the vehicle. Holding a controller button during startup could skip the logo, intro movie and loading title
  straight through to the main menu.
- **Cause:** menu Back used the press edge; startup skipping also accepted the mapped pad's held state.
- **Fix:** Triangle Back waits for release throughout the menus. Startup screens wait for a keyboard, mouse or
  physical controller button release. Each press-and-release backs out one level or skips one screen. In-game
  cutscene skipping, Escape/Start and the automatic SkipIntro setting keep their existing behavior.
- **Where:** `src/Game/Core/Pad.cpp`, `Pad.h`; `src/Game/FrontEnd/Frontend_PC.cpp`, `Frontend_PS2.cpp`,
  `loadingscreen.cpp`; `src/Game/win/osw.cpp`; `port/linux/platform/osw_linux.cpp`.
- **PR:** [#5744](https://github.com/Almamu/sa_modern/pull/5744), proposed; reported and validated by the user in chat.
- **Verified:** Linux x86-64 build; sandboxed SDL offscreen/llvmpipe at 800x600 with a virtual pad and scratch user
  files. Menu captures show holding stays in the tabs/page and releasing backs out once. Startup state traces for
  Triangle/Y, Return and left mouse button show the logo remains while held, release advances to the intro movie,
  and that movie remains without further input. The user also confirmed both fixes in Vulkan on an RX 5700 XT
  with an Xbox Series X controller. Windows/macOS were not played locally; PR CI covers their builds.

![Menu Back before and after](images/5744/triangle-release.png)

![Startup skipping before and after](images/5744/startup-release.png)

### F12 saves a screenshot

![BEFORE / AFTER: the screen and F12's PNG, Vulkan at Render Scale 2](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5829/linux-vulkan-scale2.png)

- **Symptom:** no key saved a screenshot (#5829 asked for one on F12).
- **Cause:** not a bug: PC had `RwGrabScreen` (the front buffer to a BMP), but nothing ever called it.
- **Fix:** F12 saves what's on screen as a PNG: the HUD, menus and text included, after the colour filter, FXAA and the
  brightness. It goes to `Screenshots/gta-sa_YYYY-MM-DD_HH-MM-SS.png` in the user folder (`_2`, `_3`... for more than
  one in a second). The size is the larger of the render and screen resolutions: at Render Scale 1 or below it's the
  back buffer's; above 1, that frame draws its HUD and menus into Render Scale's scene at the scene's size, and the
  scene is what gets saved. The renderer reads the frame at its swap through its own present pass, and a separate
  thread writes the PNG with the game's zlib. The log always says so; in play, the help box does too (`FEC_SSV`,
  sa_data_files#23, all five languages).
- **Where:** `src/Game/Core/Screenshot.cpp`; `src/Game/win/event.cpp` (the key), `src/Game/Core/Main.cpp` (the frame);
  RWMBR's `bawines2.cpp` and `rqScreenshot` in `rwmbr_gl.cpp`, `RQVKDevice.cpp`, `RQMTLDevice.mm`; D3D9's
  `d3d9device.c`.
- **PR / issue:** [#5830](https://github.com/Almamu/sa_modern/pull/5830) /
  [#5829](https://github.com/Almamu/sa_modern/issues/5829).
- **Verified:** the Linux port x86-64 (Vulkan and GL at Render Scale 0.5, 1 and 2; the pause menu and the main menu at
  2), each PNG compared with the compositor's capture of the screen; the Mac (Metal at 0.5, 1 and 2); the Windows x86
  exe on a GTX 1050 (D3D9, OpenGL and Vulkan at 0.5, 1 and 2, borderless, each PNG compared with a capture of the
  screen; D3D9 in exclusive full screen, where the PNG gets the brightness ramp the display has, and windowed, at the
  client area's size).
- **Frame-rate related:** no (one frame waits for the read).

![BEFORE / AFTER: Vulkan, Render Scale 1](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5829/linux-vulkan-scale1.png)

![BEFORE / AFTER: the Windows exe's three renderers](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5829/windows.png)

![BEFORE / AFTER: the help box](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5829/help-box.png)
