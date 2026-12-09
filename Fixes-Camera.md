[← Back to Fixes](Fixes)

## Camera

**Contents (2 entries)**

- [The WASTED camera sinks into the ground](#the-wasted-camera-sinks-into-the-ground)
- [The mouse camera: vertical sensitivity, fade-ins, looking back in a car](#the-mouse-camera-vertical-sensitivity-fade-ins-looking-back-in-a-car)

---

### The WASTED camera sinks into the ground

- **Symptom:** after dying, the whole WASTED sequence shows one flat colour (the fog colour: gray in rain, brown in
  the evening, teal at night) instead of the body seen from above. Reproduced with the original exe on real Direct3D 9:
  4 of 28 deaths on County General hospital's walkway.
- **Cause:** when the body comes to rest with its spine bone level with or just under the ground's collision (on a
  step or a kerb), `CCam::ProcessPedsDeadBaby`'s line from the spine to the camera 2 m above hits the ground right
  at its start (the triangle test is two-sided). The camera goes to ground level, and the rise and drift tests keep it
  there for the whole sequence, looking at what's under the world.
- **Fix:** a short line from 0.25 m above the spine down to it looks for a surface over the spine; if there is one,
  the spine position used for the camera is lifted to 0.1 m above it.
- **Where:** `CCam::ProcessPedsDeadBaby`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#4926](https://github.com/Almamu/sa_modern/pull/4926) /
  [#4741](https://github.com/Almamu/sa_modern/issues/4741).
- **Verified:** on Windows with a non-matching build and a camera logger, on the same death on the same steps: before,
  the camera stays at ground height for all 343 frames; after, it rises as in the other deaths and the body is seen
  lying on the steps.
- **Frame-rate related:** no.

### The mouse camera: vertical sensitivity, fade-ins, looking back in a car

- **Symptom:** the mouse sensitivity slider changes only the horizontal speed; the camera can't be tilted with the
  mouse during fade-ins; moving the mouse while looking behind (or left/right) in a car still moves the camera.
- **Cause:** five on-foot cameras scale the vertical movement by `m_fMouseAccelVertical`, which stays at its 0.0015
  default (the slider sets `m_fMouseAccelHorzntl`); `CCam::Process_FollowPedWithMouse` pulls the pitch back to its
  default whenever the screen fades in; `CCam::Process_FollowCar_SA`'s mouse look runs whatever the look direction.
- **Fix (from SilentPatch, MIT, by Silent; the sensitivity fix contributed to it by ThirteenAG):** the vertical axis
  uses the slider's value; the pitch reset is kept only for the script's control lock; the car camera's mouse look
  needs the camera looking forward.
- **Where:** `CCam::Process_1rstPersonPedOnPC`, `Process_FollowPedWithMouse`, `Process_M16_1stPerson`,
  `Process_Rocket`, `Process_AimWeapon`, `Process_FollowCar_SA`, `src/Game/Core/Camera.cpp`.
- **PR / issue:** [#5106](https://github.com/Almamu/sa_modern/pull/5106) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)
