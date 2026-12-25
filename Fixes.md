# Fixes of PC's own bugs

These are bugs the original PC game has itself: the original exe shows them too, or runs the same code that causes
them.

**Where they are on:** every sa_modern build has all of them: the Windows exes (x86 and x64, and the IDE projects'
Normal configuration), the Linux port and the macOS port. There's no switch to turn them off any more: the
`GTA_FIXES` conditionals went in [#5472](https://github.com/Almamu/sa_modern/pull/5472). The byte-matching build,
which keeps every bug of the original, is [gtasa-windows-matching](https://github.com/Almamu/gtasa-windows-matching),
sa_modern's upstream.

Fixes in the game's scripts and text data files aren't game code. They're kept in
[Almamu/sa_scm_sources](https://github.com/Almamu/sa_scm_sources) (main.scm and script.img) and
[Almamu/sa_data_files](https://github.com/Almamu/sa_data_files) (the .dat, .ide, .ipl and other text files), and each
release ships the fixed files ([Script fixes](Fixes-Script),
[Data fixes](Fixes-Data)).

Port adaptations (code that makes a port behave like PC, not a bug of PC's) are on a separate page:
[[Port fixes|Port-fixes]]. A fix's record is its entry here, the comment at the code and its pull request.

Each entry gives the symptom, the cause in PC's code, what the fix does, where it is, the pull request (PR) and
issue, how it was checked, and whether it depends on the frame rate.

The fixes are listed on one page per section:

| Page | What it covers | Entries |
| --- | --- | ---: |
| [Crashes and hangs](Fixes-Crashes-and-hangs) | Crashes, hangs, memory leaks and corruption | 22 |
| [Gameplay and AI](Fixes-Gameplay-and-AI) | Peds, cops, gangs, vehicles, garages, controls and other game rules | 46 |
| [Camera](Fixes-Camera) | The WASTED camera and the mouse camera | 2 |
| **Timing and frame rate** | Things counted per frame or in whole milliseconds, which changed with the frame rate | 47 |
| [&nbsp;&nbsp;Vehicles](Fixes-Timing-Vehicles) | Cars, bikes, boats and traffic: doors, braking, sinking, spinning, loose parts | 14 |
| [&nbsp;&nbsp;CJ and peds](Fixes-Timing-CJ-and-peds) | Swimming, sprinting, aiming, the parachute, spray weapons, pushing cars, climbing, peds' turns | 9 |
| [&nbsp;&nbsp;Camera and cutscenes](Fixes-Timing-Camera-and-cutscenes) | The pad, mouse, cinematic and idle cameras; cutscene timing | 7 |
| [&nbsp;&nbsp;Effects and sound](Fixes-Timing-Effects-and-sound) | Rain, smoke, splashes, the lock-on marker, the sun's flare; sound pitch and silence | 10 |
| [&nbsp;&nbsp;Game clock, scripts and minigames](Fixes-Timing-Clock-and-minigames) | The frame limiter, the game clock, countdowns, scripted doors, pool and dance | 7 |
| [Visuals](Fixes-Visuals) | Rendering, lighting, shadows, models and their moving parts, animations, the HUD and resolution scaling | 62 |
| [Audio](Fixes-Audio) | User tracks, speech and voices, the police scanner, the beat minigames | 15 |
| [Menus and files](Fixes-Menus-and-files) | New game, languages, saves, the stats and the menus' scaling, the loading screens, any number of saves | 8 |
| [Script fixes (main.scm and script.img)](Fixes-Script) | Bugs in the game's own scripts, fixed in sa_scm_sources | 25 |
| [Data fixes (the text data files)](Fixes-Data) | Bugs in the .dat, .ide, .ipl and other text files, and the texts (GXT), fixed in sa_data_files | 4 |
| **Total** | | **224** |
