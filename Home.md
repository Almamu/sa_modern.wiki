Welcome to the sa_modern wiki!

**sa_modern** is *Grand Theft Auto: San Andreas* 1.0 for PC, built from its decompiled source as a modern game. It runs
on Windows (32-bit and 64-bit), Linux (i386, x86-64 and aarch64) and macOS (Apple Silicon and Intel), with PC's own
code and visuals. Beside PC's Direct3D 9 it has OpenGL and Vulkan renderers (Metal on macOS). Every build has all the
fixes of PC's own bugs, and the changes the ports need to behave like PC. These are plain code: there's no switch to
turn them off. The repository doesn't contain the game: you need your own copy (1.0 for PC) to play anything it
builds.

## Where the code comes from

- **[gtasa-windows-matching](https://github.com/Almamu/gtasa-windows-matching)** is the byte-matching decompilation:
  the game's code and the RenderWare 3.6 engine translated back to C++ and C. Built with the original's compilers, it
  rebuilds the 1.0 compact executable byte for byte, bugs included. It is sa_modern's upstream, and its changes reach
  sa_modern as merges. Matching work goes there, not here.
- **[sa_scm_sources](https://github.com/Almamu/sa_scm_sources)** has the game's scripts (main.scm and script.img) as
  PC 1.0 source, compiled with [sa_script_compiler](https://github.com/Almamu/sa_script_compiler). The scripts' own
  bugs are fixed there, one commit per fix.
- **[sa_data_files](https://github.com/Almamu/sa_data_files)** has the fixes to PC 1.0's text data files (`.dat`,
  `.ide`, `.ipl`, `handling.cfg` and the others) and texts, one commit per fix. Its tree has only the files a fix
  changes, each whole. Its history keeps all of 1.0's files, tagged `pc-1.0` ([#5955](https://github.com/Almamu/sa_modern/issues/5955)).

sa_modern pins both of those repositories. Every release ships the fixed scripts, the data files a fix changes, and
the five texts. Every other data file is the player's own.

## Building

| Platform | How |
|---|---|
| Windows x86 / x64 | In Visual Studio (2019 to 2026, with the "Desktop development with C++" workload and a Windows 10/11 SDK): open `ide/vs2025/gtasa.sln`, pick Normal and Win32 or x64, and build. Nothing else is needed: the first build downloads its prebuilt libraries itself (`windows-libs.targets`), and the exe has Direct3D 9, OpenGL and Vulkan. From a command line: `python tools/windows.py --arch x86` (or `--arch x64`), which builds what the releases ship |
| Linux | CMake on `port/linux/`, alone or in the nix shell ([docs/linux-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/linux-port.md)) |
| macOS | CMake with Homebrew's libraries ([docs/macos-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/macos-port.md#building)) |

Both Windows ways build the same units with the same three renderers, picked at every start. The exe comes with its PDB
and the DLLs it loads (D3DX9_43, OpenAL Soft, FFmpeg). [ide/README.md](https://github.com/Almamu/sa_modern/blob/main/ide/README.md)
and the [README](https://github.com/Almamu/sa_modern/blob/main/README.md#building) have the details.

## Releases

Ready-built games for Windows (x86 and x64), Linux (x86-64, i386 and aarch64) and macOS (universal) are on
[GitHub's Releases](https://github.com/Almamu/sa_modern/releases), one per `vX.Y.Z` tag, each with its debug
information. The only game files in an archive are the fixed scripts, the text data files a fix changes and the
texts. Copy it over your own 1.0 install, keeping your own files first: only the files it has are replaced.

The [Quickstart](https://github.com/Almamu/sa_modern/blob/main/docs/quickstart.md) walks through it: which archive to
take, where its files go, the first start and its settings, reporting a crash, and building it all yourself.

## On this wiki

- **[[Fixes]]**: PC's own bugs and how they're fixed, one page per section:
  [crashes and hangs](Fixes-Crashes-and-hangs), [gameplay and AI](Fixes-Gameplay-and-AI), [camera](Fixes-Camera),
  frame-rate dependence (five pages, listed on [[Fixes]]), [visuals](Fixes-Visuals), [audio](Fixes-Audio),
  [menus and files](Fixes-Menus-and-files), [script fixes](Fixes-Script) and [data fixes](Fixes-Data).
- **[[Port fixes|Port-fixes]]**: what makes the ports and the new renderers behave like PC, one page per section.
- **[Known issues kept as the original](Known-issues)**: original behaviour we know about but haven't changed yet.

## In the repository

- [Quickstart](https://github.com/Almamu/sa_modern/blob/main/docs/quickstart.md): playing a release or a build of your
  own, step by step.
- [README](https://github.com/Almamu/sa_modern/blob/main/README.md): getting started, building, the Linux port, the
  scripts, the data files, releases, the symbols file for modding.
- [CONTRIBUTING](https://github.com/Almamu/sa_modern/blob/main/CONTRIBUTING.md): the rules and pull requests.
- [ide/README.md](https://github.com/Almamu/sa_modern/blob/main/ide/README.md): the Visual Studio projects.
- [docs/linux-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/linux-port.md) and
  [docs/macos-port.md](https://github.com/Almamu/sa_modern/blob/main/docs/macos-port.md): the ports in detail.

This is an unofficial fan project, not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.
