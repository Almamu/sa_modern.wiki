[← Back to Port fixes](Port-fixes)

## Building

**Contents (3 entries)**

- [DirectDrawCreateEx at run time on x64](#directdrawcreateex-at-run-time-on-x64)
- [Built without any SDK of the original's time (no deps zip)](#built-without-any-sdk-of-the-originals-time-no-deps-zip)

- [Generated GL loader without a direct GLES link](#generated-gl-loader-without-a-direct-gles-link)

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

### Generated GL loader without a direct GLES link

- **Symptom:** Linux builds depended on system GLES development files and a direct GLES link, while Windows used
  lazy per-call wrappers and newer GL features had separate manual lookups.
- **Cause:** core functions, extensions and feature checks followed different loading paths.
- **Fix:** vendor reproducible GLAD 2.0.8 output and load a fresh table after SDL/WGL makes a context current. Use
  generated API/extension flags, remove the direct GLES link and Windows stubs, and preserve desktop ES shader
  compatibility. Diagnostic probes retain independent temporary contexts. Driver runtime libraries can still be
  required by SDL; macOS uses Metal and the null/headless window creates no GL context.
- **Where:** `thirdparty/glad`, `port/linux/platform/gl_loader.*`, SDL/WGL windows, renderer feature checks,
  CMake and Visual Studio projects. The SPIR-V host generator also uses GLAD headers, invalidates its cache
  when they change and reports compiler failures.
- **PR / issue:** [#5745](https://github.com/Almamu/sa_modern/pull/5745) /
  [#5726](https://github.com/Almamu/sa_modern/issues/5726).
- **Verified:** Linux x86-64/i386 and headless/null builds; loader regression tests; real ES 2.0/3.2 and desktop GL
  compatibility shader/FBO tests; byte-identical menu captures on radeonsi and llvmpipe with MSAA, FXAA and Smooth
  Gradients; saved-game gameplay smoke test. Windows syntax checks pass; full Windows/macOS CI and Windows runtime
  verification remain pending at publication. The initial CI run subsequently passed Windows x86/x64, every Linux
  build and macOS arm64. Its SPIR-V include-path failure is fixed in the PR; a fresh host generator and full
  CI-shell generation pass locally, with byte-identical shader output.
- **Frame-rate related:** no.

No visible change: loading and capability detection change while preserving rendered output.

---

[← Back to Port fixes](Port-fixes)
