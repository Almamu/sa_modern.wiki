[← Back to Port fixes](Port-fixes)

## Crashes

**Contents (3 entries)**

- [File calls on an invalid handle crash](#file-calls-on-an-invalid-handle-crash)
- [Taking a photo crashes 64-bit builds](#taking-a-photo-crashes-64-bit-builds)
- [Stack overflow in the gamma ramp's lock](#stack-overflow-in-the-gamma-ramps-lock)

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
