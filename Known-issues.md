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
