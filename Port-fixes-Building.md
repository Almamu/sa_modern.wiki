[← Back to Port fixes](Port-fixes)

## Building

**Contents (2 entries)**

- [DirectDrawCreateEx at run time on x64](#directdrawcreateex-at-run-time-on-x64)
- [Built without any SDK of the original's time (no deps zip)](#built-without-any-sdk-of-the-originals-time-no-deps-zip)

---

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

---

[← Back to Port fixes](Port-fixes)
