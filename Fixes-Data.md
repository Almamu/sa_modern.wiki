[← Back to Fixes](Fixes)

## Data fixes (the text data files)

These are bugs in the game's own data: an object's flags in an `.ide`, a placement in an `.ipl`, a car's colours or
handling. Like the scripts, they aren't game code. They're fixed in the files themselves, in
[Almamu/sa_data_files](https://github.com/Almamu/sa_data_files). Its base is every text file of PC 1.0 (`data/`'s `.dat`, `.ide`
and `.ipl` files, `handling.cfg`, the zones, `models/effects.fxp`, `stream.ini`...), tagged `pc-1.0`, with one commit
per fix on top. sa_modern pins it as `datafiles/sources` (`tools/data-files.py`, [#5543](https://github.com/Almamu/sa_modern/pull/5543)).

**Only the files a fix changes are shipped**, each one whole: the 1.0 file with its fix, at its path in the game's
folder ([#5955](https://github.com/Almamu/sa_modern/issues/5955)). Every other data file is the player's own, and the
game reads it as it is. sa_data_files' tree has only those changed files; its history keeps the whole 1.0 base. A fix
to a file that isn't in the tree yet comes in two commits: the 1.0 file as it is, then the fix.

The release notes list the fixes under "Data fixes". Each entry is marked **data fix**. None of them changes the save
format.

SilentPatch's fixes that are data bugs, timecyc.dat's and peds.ide's, moved here from game code at the user's choice
(#5544): the code that worked around them goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545), so a
player's own unfixed files behave as PC's.

**The texts** (all five of PC's: american, french, german, italian and spanish `.gxt`) are in sa_data_files as sources
too: one UTF-8 file per GXT table under `text/<language>/`. Their bases are tagged `pc-1.0-text` (american, spanish)
and `pc-1.0-text-eu` (french, german, italian, from the European 1.0 release), and each compiles to PC 1.0's files
byte for byte. The tree has only the tables with fixes or new texts (today each language's `MAIN.txt`). sa_modern's
`tools/gxt.py` compiles them, with the base's other tables, into the release's five whole `.gxt` files. Tracked in
[#5562](https://github.com/Almamu/sa_modern/issues/5562).

**Contents (5 entries)**

- [The club's light beams cut away the dance marker (data fix)](#the-clubs-light-beams-cut-away-the-dance-marker-data-fix)
- [timecyc.dat has no light multiplier and a broken rainy countryside evening (data fix)](#timecycdat-has-no-light-multiplier-and-a-broken-rainy-countryside-evening-data-fix)
- [peds.ide gives four models wrong or no voices (data fix)](#pedside-gives-four-models-wrong-or-no-voices-data-fix)
- [The Good Citizen Bonus has no text (data fix, text)](#the-good-citizen-bonus-has-no-text-data-fix-text)
- [VGHSM2's inside is flagged as a burglary house (data fix)](#vghsm2s-inside-is-flagged-as-a-burglary-house-data-fix)

---

### The club's light beams cut away the dance marker (data fix)

- **Symptom:** in the dance club (interior 17), the red marker that starts the dance minigame loses a corner or a
  stripe wherever one of the moving light beams passes in front of it.
- **Cause:** `Light_box1` (gen_int5.ide's model 18102) has the flags 2097284 (0x200084: draw last, no shadows, no
  back-face culling) but writes the depth buffer. In an interior the alpha entities' alpha test lets every pixel
  through, so even the beams' nearly clear pixels write depth, and the marker, drawn later by `CSpecialFX::Render`,
  fails the depth test behind them. zsrv's analysis is in [#5161](https://github.com/Almamu/sa_modern/pull/5161).
- **Fix:** the line gets 0x40, "don't write the z-buffer": 2097348. The beams keep their look, and where they overlap
  they now blend through each other.
- **Where:** `data/maps/interior/gen_int5.ide`, line 115.
- **PS2 asset set:** the PS2 disc's copy of the file has the same line, and is fixed the same way in sa_data_files' `ps2/` set ([sa_data_files#30](https://github.com/Almamu/sa_data_files/pull/30), [#5949](https://github.com/Almamu/sa_modern/issues/5949)).
- **PR / issue:** [sa_data_files#1](https://github.com/Almamu/sa_data_files/pull/1) /
  [#4948](https://github.com/Almamu/sa_modern/issues/4948), tracked in
  [#5544](https://github.com/Almamu/sa_modern/issues/5544).
- **Verified:** headlessly in the Linux port, using a game folder overlay that has only this file changed. A test
  marker sat on the club floor, and 16 frames were taken from a fixed camera. Before the fix, a beam crossing the
  marker cut a dark chunk out of it twice. After it, the marker shows through every beam.
- **Frame-rate related:** no.

### timecyc.dat has no light multiplier and a broken rainy countryside evening (data fix)

- **Symptom:** cars and peds get no directional light (they look flat; a white car looks cream), and the rainy
  countryside weather at 8PM has a red tint.
- **Cause:** `CTimeCycle::Initialise` reads 52 values a line; PC's timecyc.dat has 51 on every line (no directional
  light multiplier), so the multiplier is whatever the stack held (0 in our builds). RAINY_COUNTRYSIDE's 8PM line
  (weather 16, hour 6) has one value, `255`, where the ambient colour's three belong, so the rest of it is read two
  places early.
- **Fix (from SilentPatch, MIT, by Silent):** every data line ends in `1.00`, the multiplier SilentPatch defaults to;
  the 8PM line's ambient colour is `21 21 21`, the line before's, as SilentPatch takes it. (The multiplier's scaling
  before it's stored in a byte stays a code fix, above.)
- **Where:** `data/timecyc.dat` (184 lines).
- **PR / issue:** [sa_data_files#2](https://github.com/Almamu/sa_data_files/pull/2) / [#5544](https://github.com/Almamu/sa_modern/issues/5544);
  the code it replaces goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545) (was #5094).
- **Verified:** headless Linux port, a scratch dump of every parsed line: main's code fix with the 1.0 file and no code
  fix with this file give the same 184 lines (multiplier 100); no code fix with the 1.0 file shows the shifted line
  and multiplier 0.
- **Frame-rate related:** no.

### peds.ide gives four models wrong or no voices (data fix)

- **Symptom:** BMYPIMP and WMYSGRD never speak; SBFYSTR and SWFYSTR speak with SBFYST's and SWFYST's voices.
- **Cause:** peds.ide names `VOICE_GEN_BMYPI` and `VOICE_GEN_WMYSGRAD`, which the game's voice table spells
  `VOICE_GEN_BYMPI` and `VOICE_GEN_WMYSGRD` (no voice found), and gives SBFYSTR and SWFYSTR the other models' voices
  though they have their own.
- **Fix (from SilentPatch, MIT, by Silent):** the four lines name the table's voices: `VOICE_GEN_BYMPI`,
  `VOICE_GEN_WMYSGRD`, `VOICE_GEN_SBFYSTR`, `VOICE_GEN_SWFYSTR`.
- **Where:** `data/peds.ide`, lines 108, 286, 293 and 294.
- **PR / issue:** [sa_data_files#3](https://github.com/Almamu/sa_data_files/pull/3) / [#5544](https://github.com/Almamu/sa_modern/issues/5544);
  the code it replaces goes with [#5545](https://github.com/Almamu/sa_modern/pull/5545).
- **Verified:** headless Linux port, a scratch dump of every ped model's voices: the same 276 voice pairs with main's
  code fix and the 1.0 file as with no code fix and this file (WMYSGRD 203, BMYPIMP 33, SBFYSTR 94, SWFYSTR 126); no
  code fix with the 1.0 file gives -1, -1, 93, 125.
- **Frame-rate related:** no.

### The Good Citizen Bonus has no text (data fix, text)

- **Symptom:** the Good Citizen Bonus's big message (re-enabled in [#5111](https://github.com/Almamu/sa_modern/pull/5111))
  has no text of its own: the code's English fallback shows in every language.
- **Cause:** `CCrime::ReportCrime` shows `TheText.Get("GOODBOY")`, and PC 1.0's `american.gxt` and `spanish.gxt` have no
  `GOODBOY` key (as SilentPatch notes).
- **Fix (text from SilentPatch, MIT, by Silent, for English):** a new key `GOODBOY` (`0xC5AC3009`) at the end of MAIN.
  English is `$50 Good Citizen Bonus!`; Spanish is `^Bonificación de buen ciudadano: 50 $!` (`^` is the game's own ¡).
  French is `Prime de bon citoyen_: 50$_!` (its `_` is the space before `:` and `!`), German is
  `Bonus für vorbildliche Bürger: $50!`, and Italian is `Bonus buon cittadino: 50 $!`, each in its language's own style.
- **Where:** `text/<language>/MAIN.txt` for all five languages.
- **PR / issue:** [sa_data_files#5](https://github.com/Almamu/sa_data_files/pull/5) and
  [#7](https://github.com/Almamu/sa_data_files/pull/7) (the sources:
  [sa_data_files#4](https://github.com/Almamu/sa_data_files/pull/4) and [#6](https://github.com/Almamu/sa_data_files/pull/6); the tool and release:
  [#5563](https://github.com/Almamu/sa_modern/pull/5563)) / [#5562](https://github.com/Almamu/sa_modern/issues/5562).
- **Verified:** headless Linux port (x86-64), with game folder overlays that differ only in `text/`. A scratch hook has
  the player hit a civilian fleeing a cop through `ReportCrime`'s own case. In Spanish the message changes from the
  English fallback to the Spanish text. In English it's the same words, now from the GXT. In French, German and
  Italian (`LANG` set to each) the language loads and its own text replaces the fallback.

  ![GOODBOY before and after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/text-fixes/goodboy-before-after.png)

  ![GOODBOY in French, German and Italian, before and after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/text-fixes/goodboy-eu-before-after.png)
- **Frame-rate related:** no.

---

### VGHSM2's inside is flagged as a burglary house (data fix)

- **Symptom:** none on its own. VGHSM2's inside (three Las Venturas burglary houses) is switched off whenever the
  burglary mission isn't on. Once a door links only to an enabled pair ([#5900](https://github.com/Almamu/sa_modern/issues/5900)),
  its doors streamed in by day would lead nowhere in a burglary.
- **Cause:** `gen_intb.ipl` gives that interior flag 4096 (`EEFLAG_BURGLARY_HOUSE`), the only one of the 20
  burglary-house interiors with it. Only the houses' doors are meant to carry it.
- **Fix:** the flag is 0. The inside is always on, like the other 19, and its exit marker shows only in its own area.
- **Where:** `data/maps/interior/gen_intb.ipl`, line 16.
- **PS2 asset set:** the PS2 disc's copy of the file has the same line, and is fixed the same way in sa_data_files' `ps2/` set ([sa_data_files#30](https://github.com/Almamu/sa_data_files/pull/30), [#5949](https://github.com/Almamu/sa_modern/issues/5949)).
- **PR / issue:** [sa_data_files#28](https://github.com/Almamu/sa_data_files/pull/28) (pinned in
  [#5942](https://github.com/Almamu/sa_modern/pull/5942)) / [#5900](https://github.com/Almamu/sa_modern/issues/5900).
- **Verified:** with [#5942](https://github.com/Almamu/sa_modern/pull/5942), see
  [Gameplay and AI](Fixes-Gameplay-and-AI#a-link-to-pair-entry-exit-can-link-to-a-disabled-pair).
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)
