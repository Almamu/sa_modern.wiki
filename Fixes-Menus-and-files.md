[← Back to Fixes](Fixes)

## Menus and files

**Contents (8 entries)**

- ["New game" leaves the working directory in the user's folder](#new-game-leaves-the-working-directory-in-the-users-folder)
- [A language without its .gxt crashes at start](#a-language-without-its-gxt-crashes-at-start)
- [The French and German title movie](#the-french-and-german-title-movie)
- [A save with another number of gang tags fails to load](#a-save-with-another-number-of-gang-tags-fails-to-load)
- [The stats' units: feet too long, the weight in kg wrong, stats.html's headings swapped](#the-stats-units-feet-too-long-the-weight-in-kg-wrong-statshtmls-headings-swapped)
- [The map screen's cursor and the menus' line wraps scale to the resolution](#the-map-screens-cursor-and-the-menus-line-wraps-scale-to-the-resolution)
- [The title shown through a game's load instead of the loading screens](#the-title-shown-through-a-games-load-instead-of-the-loading-screens)
- [Any number of saves](#any-number-of-saves)

---

### "New game" leaves the working directory in the user's folder

- **Symptom:** after the new game screen's mission pack scan, the game's own files fail to open until something sets
  the folder again. With the menu over a game playing a stream track, the beat info is read from a failed open (on
  Windows a garbage header; in the Linux port before its own fix, a crash).
- **Cause:** `CMenuManager::ProcessMissionPackNewGame` switches to the user's documents folder for the scan and never
  switches back.
- **Fix:** the working directory is set back to the game's folder after the scan.
- **Where:** `CMenuManager::ProcessMissionPackNewGame`, `src/Game/FrontEnd/Frontend_PC.cpp`.
- **PR / issue:** [#4761](https://github.com/Almamu/sa_modern/pull/4761) /
  [#4758](https://github.com/Almamu/sa_modern/issues/4758).
- **Verified:** a scripted run (load a save, wait, Esc, new game): 2,145 failed file opens with only the port's
  invalid-handle fix ([[Port fixes|Port-fixes]]), 0 with this fix too, and the new game starts.
- **Frame-rate related:** no.

### A language without its .gxt crashes at start

- **Symptom:** the game crashes at start when `gta_sa.set` holds French, German or Italian and that language's
  `.gxt` isn't in `text/`: a settings file from a European copy on the US release's files (which have only
  `american.gxt` and `spanish.gxt`), or a `.gxt` removed after choosing it.
- **Cause:** `CText::Load` opens the language's file and reads it without checking the open (a null `FILE`).
- **Fix:** a language whose file doesn't open loads English, and the language setting becomes English with it, so
  mission text, the menu and the localisation rules follow the text in use.
- **Where:** `CText::Load`, `src/Game/Text/text.cpp`.
- **PR / issue:** [#5462](https://github.com/Almamu/sa_modern/pull/5462) / [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** headless i386 port: French chosen with a test `french.gxt`, then the file removed: PC's code (the port built with `-DGTASA_FIXES=OFF`) crashes at once (SIGSEGV in game state 0, `CText::Load`); with the
  fix it starts in English, and saves English.
- **Frame-rate related:** no.

### The French and German title movie

- **Symptom:** on a French or German system (Windows' system language; the locale in the ports) the US release
  shows a black screen instead of the title movie, until a key is pressed (the ports skipped it).
- **Cause:** the title sequence asks for `movies\GTAtitlesGER.mpg` on those systems without checking it exists; the
  US release has only `GTAtitles.mpg`.
- **Fix:** `GTAtitlesGER.mpg` when it's there, else `GTAtitles.mpg`.
- **Where:** `WinMain`'s `GS_INIT_INTRO_MPEG`, `src/Game/win/osw.cpp` and `port/linux/platform/osw_linux.cpp`.
- **PR / issue:** [#5462](https://github.com/Almamu/sa_modern/pull/5462) / [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** headless i386 port, French and German locales with the US files: `GTAtitles.mpg` is opened after
  the missing `GTAtitlesGER.mpg`. Not checked with a European copy's `GTAtitlesGER.mpg`.
- **Frame-rate related:** no.

### A save with another number of gang tags fails to load

- **Symptom:** with a different number of gang tags from the save's (tags added by a mod), loading the save failed.
- **Cause:** `CTagManager::Load` saves the tags' count where it should load it (`SaveDataToWorkBuffer` for
  `LoadDataFromWorkBuffer`), so it reads as many tag alphas as the running game has, not as many as the save holds,
  and the next block's header is out of place.
- **Fix (from SilentPatch, MIT, by Silent):** the count is loaded from the save.
- **Where:** `CTagManager::Load`, `src/Game/SaveLoad/savegame_overlay.cpp`.
- **PR / issue:** [#5069](https://github.com/Almamu/sa_modern/pull/5069) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); with the original data both counts are the same, so nothing changes
  there.
- **Frame-rate related:** no.

### The stats' units: feet too long, the weight in kg wrong, stats.html's headings swapped

- **Symptom:** in imperial units, distances in feet are 1.6% too long; in metric, a weight stat shows 0kgs or a huge
  number; the exported stats.html heads the crime stats GANGS and the gang stats CRIMES.
- **Cause:** `CStats::BuildStatLine` turns metres into feet `/ 0.3` (a foot is 0.3048 m) and prints the weight in kg,
  a double, with `%d`; `CMenuManager::SaveStatsToFile` has the headings of categories 3 (crimes) and 4 (gangs) the
  wrong way round.
- **Fix (from SilentPatch, MIT, by Silent; the stats.html one by sndth):** feet are metres `/ 0.3048`; the weight is
  printed rounded with `%.0f`; the two headings are swapped back.
- **Where:** `CStats::BuildStatLine` (`src/Game/Core/Stats.cpp`), `CMenuManager::SaveStatsToFile`
  (`src/Game/FrontEnd/Frontend_PC.cpp`).
- **PR / issue:** [#5087](https://github.com/Almamu/sa_modern/pull/5087) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The map screen's cursor and the menus' line wraps scale to the resolution

- **Symptom:** on the map screen, at any resolution but 640 x 448, the yellow cross is pushed away from the place picked
  (at 1920 wide, off the screen) and its lines are 2 pixels thin; the menus' text runs to 10 pixels from the edges
  and the map's area name wraps at x 640.
- **Cause:** `CRadar::DrawBlips` clamps the cursor's 640 x 448 point with `LimitToMap`, whose bounds are in screen
  pixels; `CMenuManager::DrawStandardMenus` and `PrintMap` set their wrap margins in pixels.
- **Fix (from SilentPatch, MIT, by Silent; the cursor contributed there by Wesser):** the cursor's point is scaled
  before the clamp and its lines are scaled; the margins go through `StretchX` and the area name wraps at the screen's
  width.
- **Where:** `CRadar::DrawBlips` (`src/Game/FrontEnd/Radar.cpp`), `CMenuManager::DrawStandardMenus`,
  `CMenuManager::PrintMap` (`src/Game/FrontEnd/Frontend.cpp`).
- **PR / issue:** [#5129](https://github.com/Almamu/sa_modern/pull/5129) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The title shown through a game's load instead of the loading screens

- **Symptom:** after a fast start-up (the movies and the title skipped, or a high refresh rate), starting a new game
  or loading a save showed the title splash (the "GTA San Andreas" logo with the legal text) through the whole load,
  with no loading screen or bar. It stayed on screen until the game's first frame.
- **Cause:** `CLoadingScreen::NewChunkLoaded` moves from the title to the first loading screen only once 5.5 s have
  passed since `CLoadingScreen::Init`, which runs before the start-up's load. On PC at 60 Hz, the title's frame-counted
  fades and hold (about 5 s) and the menu always used that time up. The skip ([#5539](https://github.com/Almamu/sa_modern/issues/5539)),
  or a refresh fast enough to run those frames sooner, reaches the game's load within the 5.5 s. The load's last
  change then faded the title in again, not out, because `m_bFadeInNextSplashFromBlack` was still set from the
  title's fade out.
- **Fix:** the title's time counts as passed once it has faded out, so a game's load starts on a loading screen. The
  rest is PC's.
- **Where:** `CLoadingScreen::DoPCTitleFadeOut`, `src/Game/FrontEnd/loadingscreen.cpp`.
- **PR / issue:** [#5618](https://github.com/Almamu/sa_modern/pull/5618) / [#5617](https://github.com/Almamu/sa_modern/issues/5617).
- **Verified:** headless x86-64 Linux port (Vulkan, lavapipe, 800x600), with keys pressed through the start-up. New
  Game and Load Game were each run with the frame limiter off and on. Before the fix all four runs showed the title
  through the load; after it, all four showed a loading screen. v0.2.1 and v0.2.2 show the title too.
- **Frame-rate related:** yes: the title's hold and fades are counted in frames.

![Load Game, before and after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5617/load-grid.png)
![New Game, before and after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5617/newgame-grid.png)

Videos: [Load Game](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5617/load-before-after.mp4), [New Game](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5617/new-before-after.mp4).

---

[← Back to Fixes](Fixes)

---

### Any number of saves

- **Symptom:** PC has eight save slots, and saving again means overwriting one of them.
- **Cause:** PC's fixed slots: `C_PcSave::PopulateSlotInfo` tries `GTASAsf1.b` to `GTASAsf8.b` into eight-row arrays,
  and the Load, Delete and Save pages have eight fixed rows.
- **Fix:** the user's request (2026-12-17).
  - **The files.** `GTASAsf1-8.b` stay slots 1-8, in PC's format, so saves still move between this build and PC 1.0.
    More saves are `GTASAsf9.b`, `GTASAsf10.b` and so on, with no limit.
  - **New saves.** A new save takes the lowest number no file has, so someone with fewer than eight saves only writes
    files PC reads.
  - **The list.** The user folder is listed once, gaps included, newest first by each save's own time. The checksum PC
    ran on every slot as the menu opened is now run for a row when it's first shown.
  - **The pages.** In both menu styles, PC's eight rows scroll over the list:
    - keyboard: arrows, Page Up/Down, Home/End;
    - pad: d-pad/stick, LB/RB;
    - mouse: wheel, hover and click;
    - a scroll bar shows where you are.
  - **The rows.** Save Game starts with a "New Save File" row. Load and Delete with no saves say "No Save Files
    Present". Both texts are in sa_data_files#18.
- **Where:** `src/Game/SaveLoad/PCSave.cpp` (`PopulateSlotInfo`, `CheckSlot`), `GenericGameStorage.cpp` (the list,
  `CompareSaveSlots`, `GetFreeSaveSlot`), `src/Game/FrontEnd/Frontend_PC.cpp` (`UpdateSaveListRows`,
  `SaveListUserInput`, `DrawSaveListScrollBar`), `Frontend.cpp` (the rows and the chosen slot).
- **PR / issue:** [#5739](https://github.com/Almamu/sa_modern/pull/5739) /
  [#5738](https://github.com/Almamu/sa_modern/issues/5738) (draft for the user to test).
- **Verified** headless on the Linux port, in both menus:
  - 0, 8, 9, 40 and 500 saves, and gaps;
  - a new save and an overwrite, a delete;
  - loads from slots 1, 8, 9, 40 and the user's own saves, whose files stay byte for byte the same;
  - scrolling with keys, pad and mouse.
- **Frame-rate related:** no.

![PC Load Game before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5738/pc-load.png)
![PC Save Game before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5738/pc-save.png)
![PS2 menu style, Load Game before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5738/ps2-load.png)
![scrolling](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5738/pc-scroll.gif)
