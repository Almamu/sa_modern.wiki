# Known issues kept as the original

Behaviour of the original PC game that the project knows about but hasn't changed yet. Each one is also an issue on the
repository; when one is fixed, it moves to [Fixes](Fixes) or [Port fixes](Port-fixes).

## Club light beams cut away the dance minigame's marker

- **What you see:** in the dance club (area 17, around 477, -18, 1001), the moving light beams and spotlight cones hide
  the part of the red marker that starts the dancing minigame wherever they pass in front of it, instead of blending over it.
- **Original?** Yes. The same view on real D3D9 (Windows), under wine, and on the Linux port's GL ES 2 and Vulkan
  renderers all look the same.
- **Why:** the beams are an animated model, `Light_box1` (model 18102, gen_int5.ide). Its flags (0x200084: draw last,
  no shadows, no back-face culling) don't include "don't write the z-buffer" (0x40). It's drawn among the transparent
  objects before the 3D markers. In interiors the alpha-test reference is 0, so even nearly invisible beam pixels write
  depth, and the marker drawn later fails the depth test behind them.
- **Possible fix (later):** under `GTA_FIXES`, draw `Light_box1` without depth writes, as if its data had 0x40.
- **Issue:** [#4948](https://github.com/Almamu/gtasa-pc-matching/issues/4948).

## The pool game's shots barely move the balls at high frame rates

- **What you see:** with the frame limiter off, a pool shot hardly moves the cue ball: the same mouse stroke gives
  1.63 m/s at 25 fps, 1.36 at 30, 0.13 at 140, 0.05 at 300 and nearly nothing uncapped ("balls do not move").
- **Original?** Yes: it's in the pool mission script (main.scm's POOL2), and PC's own exe does the same at those frame
  rates.
- **Why:** the script draws the cue a third of the way to the mouse's position every frame and snaps it there when
  it's close; the shot's speed is how far the drawn cue lags behind. Above about 31 fps the cue snaps every frame, so a
  shot is one frame's mouse movement and shrinks with the frame rate. The script also damps slow balls by 0.9 and the
  english by 0.98 every frame. The game's ball physics are not frame-rate dependent.
- **Possible fix (later):** in main.scm's source (the main.scm project), time-based cue following and damping. The
  game doesn't patch script bytes, and no change in the game's own code fixes it without changing other scripts.
- **Issue:** [#5055](https://github.com/Almamu/gtasa-pc-matching/issues/5055) (and #4956).

## The gym's weights and level menu at high frame rates

- **What you see:** with the frame limiter off, the bench press and dumbbells lift faster. A rep takes 1.36 s at
  25 fps and 1.18 s at 300, so muscle comes up to 16% faster and the day's limit comes sooner: 57 s of lifting against
  49 s. The day's total is the same 200 points. Getting on any machine can also fail: holding RETURN for more than 20
  frames closes the level menu at once and CJ gets off. That's 800 ms at 25 fps, 67 ms at 300 and a few
  milliseconds uncapped.
- **Not affected:** the stat gains and the daily limit. The treadmill and bike give the same stamina a minute, and
  reach the limit at the same time, at every rate (with `GTA_FIXES`' clock fix, #4942).
- **Original?** Yes: it's in the machines' scripts (script.img's `gymbench`, `gymdumb`, `gymtread`, `gymbike`), and
  PC's own exe does the same at those frame rates.
- **Why:** the weights move the drawn lift halfway to the power bar every frame, and a rep waits for the drawn lift to
  arrive. The level menu counts its RETURN debounce in frames (20).
- **Possible fix (later):** in the scripts' source (the main.scm project), time-based catch-up and debounce. No change
  in the game's own code fixes them.
- **Issue:** [#5055](https://github.com/Almamu/gtasa-pc-matching/issues/5055) (gym1's findings there), #4956 item 41.
