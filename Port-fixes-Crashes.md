[← Back to Port fixes](Port-fixes)

## Crashes

**Contents (7 entries)**

- [File calls on an invalid handle crash](#file-calls-on-an-invalid-handle-crash)
- [Taking a photo crashes 64-bit builds](#taking-a-photo-crashes-64-bit-builds)
- [Stack overflow in the gamma ramp's lock](#stack-overflow-in-the-gamma-ramps-lock)
- [A renderer that crashed while starting locked out the device selection (Windows)](#a-renderer-that-crashed-while-starting-locked-out-the-device-selection-windows)
- [A stderr nobody reads froze the game](#a-stderr-nobody-reads-froze-the-game)
- [Vulkan stopped at its start on AMD's Windows driver](#vulkan-stopped-at-its-start-on-amds-windows-driver)
- [Quitting hung on an audio probe stuck in ALSA's PipeWire plugin](#quitting-hung-on-an-audio-probe-stuck-in-alsas-pipewire-plugin)

---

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

[← Back to Port fixes](Port-fixes)

### A renderer that crashed while starting locked out the device selection (Windows)

- **Symptom:** on the Windows exes, if the saved renderer (OpenGL or Vulkan, say) crashed while it opened, the game
  ended on every start before any window appeared. The device selection dialog, where another renderer can be chosen,
  was never reached.
- **Cause:** the dialog runs on the saved renderer's RenderWare driver, which is opened before it. The
  "stopped the game while starting" note (from the registry's `RendererStarting`) was only shown inside that dialog.
- **Fix:** when `RendererStarting` is still set at start, a message box says which renderer stopped the game, and that
  start opens with Direct3D 9: the dialog appears with Direct3D 9 chosen and the note, so OK starts the game and the
  other renderer can still be picked. If Direct3D 9 itself stopped, it is tried again and the message points to the
  README's troubleshooting. `$GTASA_RENDERER` (d3d9, opengl, vulkan) picks the renderer for one start, as on Linux.
  Manual reset: `reg delete "HKCU\Software\Rockstar North Ltd\GTA:San Andreas" /v Renderer /f`.
- **Where:** `SelectSavedRenderer`, `CheckRendererCrash`, `src/Game/win/osw.cpp`; README.md and the Windows release
  notes.
- **PR / issue:** [#5601](https://github.com/Almamu/sa_modern/pull/5601) /
  [#5600](https://github.com/Almamu/sa_modern/issues/5600).
- **Verified:** on a Windows 11 laptop (GTX 1050), a crash simulated in the registry: before, no window; after, the
  message, the dialog on Direct3D 9 with the note, and the game.

  ![before/after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5600/rfix-before-after.png)
- **Frame-rate related:** no.

---

### A stderr nobody reads froze the game

- **Symptom:** started with its output going to a pipe nobody reads (a launcher that captures the output and stops
  reading it, `gta_sa 2>&1 | something-that-hangs`, or a full or slow log destination), the game froze for good once
  the pipe's buffer was full, and didn't quit. With the trace on, a busy frame's lines could also cost the main and
  render threads milliseconds.
- **Cause:** the ports' messages were `fprintf(stderr, ...)` on whatever thread had something to say. stderr isn't
  buffered, so each was a `write()` made by that thread, the main and render threads included, and a `write()` to a
  full pipe waits until there's room.
- **Fix:** the ports' log (`PortLogInfo`/`Warn`/`Error`, `port/linux/platform/portlog.h`): each line is formatted
  where it's logged (the same text as before) and queued in [fmtlog](https://github.com/MengRao/fmtlog)'s per-thread
  queues, and a thread of its own writes it on stderr (and, opt-in with `sa.ini`'s `[Game] LogFile=1`, to
  `gta_sa.log` next to `sa.ini`). A full queue drops the line
  and counts it (`log: N lines dropped`), never blocks. The fatal-error box, the crash and hang reports, the aborts and
  the quit flush it first, so nothing is lost and the order is kept. 294 call sites in `port/` and `src/` moved to it.
- **Where:** `port/linux/platform/portlog.cpp` and the call sites; `thirdparty/fmtlog-2.3.0`, `thirdparty/fmt-11.1.3`.
  See [docs/linux-port.md#the-log](https://github.com/Almamu/sa_modern/blob/main/docs/linux-port.md#the-log).
- **PR / issue:** [#5797](https://github.com/Almamu/sa_modern/pull/5797) /
  [#5733](https://github.com/Almamu/sa_modern/issues/5733).
- **Verified:** the Linux x86-64 build (GL ES on llvmpipe, trace on) with stderr a 4 KB pipe nobody reads: before,
  stopped at its first screen with the main thread in `pipe_write`; after, it plays on and quits normally. With
  stderr to a file, no game thread writes to stderr any more (strace), and the text is the same. A log line costs the
  caller about 0.4 µs instead of 1 to 1.5 µs (several ms at worst before, under load).

  ![before/after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5733/blocked-pipe-before-after.png)
- **Frame-rate related:** no.


### Vulkan stopped at its start on AMD's Windows driver

- **Symptom:** on the Windows exes (reported on v0.3.2 x64, an RX 550 and an RX 5700 XT), choosing Vulkan stopped the
  game at once, with the AMD driver's error popup; Direct3D 9 and OpenGL ran.
- **Cause:** the window's first Vulkan swapchain (made as the renderer opens, 640x480, no vertical sync) worked, but
  the second, a frame later for the game's video mode (another size and present mode, made with the first as
  `oldSwapchain`), failed in AMD's driver, and the renderer aborted on any Vulkan failure while the game ran. NVIDIA's,
  Intel's and RADV make it.
- **Fix:** a swapchain the driver doesn't make is tried again, each failure logged with its VkResult: without the
  full-screen exclusive info and present timing's flag; at the same size the old swapchain is kept; else the old one
  is destroyed first and the new one made without it (and every later one too), and last with FIFO and the fewest
  images. Only a driver that makes none of them still stops the game. `GTASA_PORT_VULKAN_TEST_MASK`'s
  `swapchainOld`, `swapchainExtras` and `swapchainMode` force those failures on any driver.
- **Where:** `port/linux/renderer/RWMBR/SDK/rq/vulkan/RQVKDevice.cpp` (`MakeSwapchain`, `CreateSwapchain`).
- **PR / issue:** [#5803](https://github.com/Almamu/sa_modern/pull/5803) /
  [#5802](https://github.com/Almamu/sa_modern/issues/5802).
- **Verified:** no AMD Windows machine here: every retry forced with the test mask on the x64 exe under wine on an
  RX 5700 XT (RADV) and on a GTX 1050 and an HD 630 (Windows 11): the menus run, the log names each failure and the
  swapchain made. Without the mask nothing changes. Confirmation on AMD's driver is the reporter's.

  ![before/after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5802/5802-swapchain-before-after.png)
- **Frame-rate related:** no.

---

### Quitting hung on an audio probe stuck in ALSA's PipeWire plugin

- **Symptom:** on the Linux port, a game that started without sound ("no audio device: the game starts silently and
  plays on the first output") sometimes never ended when you quit. The hang watchdog showed the main thread in
  `Device::Release()` ← `CAEAudioHardware::Terminate()`, and the audio watcher in `alcOpenDevice` → `snd_pcm_open` →
  `_snd_pcm_pipewire_open` → `pw_thread_loop_stop`.
- **Cause:** with no output, the watcher tries the default output once a second. Where ALSA's default PCM is
  PipeWire's plugin but PipeWire isn't running (no `pipewire-0` socket), about one `snd_pcm_open` in a thousand never
  returns. After a quarter of an hour or so of play, one try is stuck for good. The exit joined the watcher with no
  time limit.
- **Fix:** `Device::Release` stops the watcher with a bounded wait (2 s). A watcher still in the backend is detached,
  and the device is left alive and never freed, since the process is exiting. If it gets back later, it stops without
  using anything. A watcher that isn't stuck is joined as before. The code is shared, so Windows and macOS have the
  same bounded wait.
- **Where:** `StopWatching`, `port/linux/audio/dsound_openal.cpp`; docs/linux-port.md's "No output at the start".
- **PR / issue:** [#5860](https://github.com/Almamu/sa_modern/pull/5860) /
  [#5859](https://github.com/Almamu/sa_modern/issues/5859).
- **Verified:** headless x86-64 port on the game's files, no PipeWire socket. A test-only shim speeds up the
  watcher's tries through the real plugin.
  - **BEFORE:** the exit hung until it was killed (240 s), with the user's stacks.
  - **AFTER:** exit code 0, 2.1 s after the last frame (four runs), with the try still stuck in the plugin.
  - A working device (`ALSOFT_DRIVERS=null`), no device, and an output appearing mid-run ("an audio device is there")
    exit as before.
- **Frame-rate related:** no.

---

[← Back to Port fixes](Port-fixes)
