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

The port fixes are listed on one page per section:

| Page | What it covers | Entries |
| --- | --- | ---: |
| [Gameplay](Port-fixes-Gameplay) | Game behaviour that broke on the ports or 64-bit builds | 7 |
| [Rendering](Port-fixes-Rendering) | The new renderers, 64-bit drawing, shadows, fog, coronas, resolution changes, widescreen, smooth gradients, mirrors, pipeline hitches, the render queue, windows, MSAA blending, draw submission | 27 |
| [Audio](Port-fixes-Audio) | OpenAL and EAX reverb | 1 |
| [Crashes](Port-fixes-Crashes) | Crashes and hangs found only on the ports or 64-bit builds, the log, Vulkan's swapchain on AMD, the exit's audio wait | 7 |
| [Settings and input](Port-fixes-Settings-and-input) | Resolutions, pads, key bindings, languages, vertical sync, Discord Rich Presence and the settings file (sa.ini), menu Back and startup skipping, F12 screenshots | 11 |
| [Building](Port-fixes-Building) | Building without the original SDKs; generated GL loading | 3 |
| **Total** | | **56** |
