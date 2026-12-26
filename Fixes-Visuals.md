[← Back to Fixes](Fixes)

## Visuals

**Contents (63 entries)**

- [The Hydra's jet thrusters are sometimes missing](#the-hydras-jet-thrusters-are-sometimes-missing)
- [A gang member's photo with the sniper rifle out shows the sniper scope](#a-gang-members-photo-with-the-sniper-rifle-out-shows-the-sniper-scope)
- [Shooting stars are black](#shooting-stars-are-black)
- [Race checkpoint arrows have the wrong colours until an entry marker is shown](#race-checkpoint-arrows-have-the-wrong-colours-until-an-entry-marker-is-shown)
- [The weapon icon vanishes on the jet pack (and in aircraft) while a crosshair shows](#the-weapon-icon-vanishes-on-the-jet-pack-and-in-aircraft-while-a-crosshair-shows)
- [Peds and vehicles get no directional light; the rainy countryside evening is red](#peds-and-vehicles-get-no-directional-light-the-rainy-countryside-evening-is-red)
- [Lights on vehicles come and go with their materials](#lights-on-vehicles-come-and-go-with-their-materials)
- [Wet roads don't reflect lights](#wet-roads-dont-reflect-lights)
- [The Hunter's interior vanishes through its glass door](#the-hunters-interior-vanishes-through-its-glass-door)
- [The "streaming memory bug": ped animation artefacts with high memory use](#the-streaming-memory-bug-ped-animation-artefacts-with-high-memory-use)
- [Car windows vanish from inside when the lights are on](#car-windows-vanish-from-inside-when-the-lights-are-on)
- [Vehicle lights go dark after they were first lit](#vehicle-lights-go-dark-after-they-were-first-lit)
- [Weapons are invisible through a car window, and a held weapon lights other objects](#weapons-are-invisible-through-a-car-window-and-a-held-weapon-lights-other-objects)
- [Parts that fly off a car are black, unlit and one-sided](#parts-that-fly-off-a-car-are-black-unlit-and-one-sided)
- [Blown-up cars keep their colour and shine](#blown-up-cars-keep-their-colour-and-shine)
- [Car paint glows at night once the sunlight is fixed](#car-paint-glows-at-night-once-the-sunlight-is-fixed)
- [A fence hides its own model's floor and walls behind the mesh](#a-fence-hides-its-own-models-floor-and-walls-behind-the-mesh)
- [A clip's last bullet has no muzzle flash](#a-clips-last-bullet-has-no-muzzle-flash)
- [The health triangle over a recruitable ped points the wrong way](#the-health-triangle-over-a-recruitable-ped-points-the-wrong-way)
- [Dirty cars never get clean](#dirty-cars-never-get-clean)
- [Every car of a model has the same number plate; bikes have none](#every-car-of-a-model-has-the-same-number-plate-bikes-have-none)
- [extra6 is never picked; asked-for extras carry over (lightless taxis, bikes without engines)](#extra6-is-never-picked-asked-for-extras-carry-over-lightless-taxis-bikes-without-engines)
- [LODs show far too early with an RC vehicle (Supply Lines)](#lods-show-far-too-early-with-an-rc-vehicle-supply-lines)
- [The world flickers looking down at a high draw distance](#the-world-flickers-looking-down-at-a-high-draw-distance)
- [Shadows and lights on objects rotated about X land on them](#shadows-and-lights-on-objects-rotated-about-x-land-on-them)
- [The glow under fires and pickups shows](#the-glow-under-fires-and-pickups-shows)
- [The parachute keeps its skin pipeline (its animations show)](#the-parachute-keeps-its-skin-pipeline-its-animations-show)
- [Model frames named with a typo aren't found (DFT-30 wheel, Dumper suspension, Uranus tail lights, boat radars)](#model-frames-named-with-a-typo-arent-found-dft-30-wheel-dumper-suspension-uranus-tail-lights-boat-radars)
- [Moving parts never move (Phoenix scoop, Sweeper brushes, Newsvan dish, plane flaps); engine parts turn with the engine off](#moving-parts-never-move-phoenix-scoop-sweeper-brushes-newsvan-dish-plane-flaps-engine-parts-turn-with-the-engine-off)
- [Weapons and the jetpack cast shadows](#weapons-and-the-jetpack-cast-shadows)
- [The Rhino has no lights](#the-rhino-has-no-lights)
- [The credits scale to the resolution](#the-credits-scale-to-the-resolution)
- [The heat haze and the underwater ripple scale to the resolution](#the-heat-haze-and-the-underwater-ripple-scale-to-the-resolution)
- [Dual rear wheels don't show](#dual-rear-wheels-dont-show)
- [The HUD's sprites and texts scale to the resolution](#the-huds-sprites-and-texts-scale-to-the-resolution)
- [The Quadbike: no wind on CJ's clothes, handlebars turning on their own](#the-quadbike-no-wind-on-cjs-clothes-handlebars-turning-on-their-own)
- [The radio change moves CJ's whole body, and plays in the Kart](#the-radio-change-moves-cjs-whole-body-and-plays-in-the-kart)
- [A ped jumps at a van's rear doors; CJ sinks into a bike jumped on from the front](#a-ped-jumps-at-a-vans-rear-doors-cj-sinks-into-a-bike-jumped-on-from-the-front)
- [A car's rear left light ignores its own damage](#a-cars-rear-left-light-ignores-its-own-damage)
- [The moon has no phases](#the-moon-has-no-phases)
- [A loaded replay's bikes, helicopters, planes and trains pop in late](#a-loaded-replays-bikes-helicopters-planes-and-trains-pop-in-late)
- [The world streams in at the frame rate: pop-in at low frame rates](#the-world-streams-in-at-the-frame-rate-pop-in-at-low-frame-rates)
- [Trees and props stay blank when flying high](#trees-and-props-stay-blank-when-flying-high)
- [Models still in view are let go and read again: a 50 MB streaming memory](#models-still-in-view-are-let-go-and-read-again-a-50-mb-streaming-memory)
- [Models are asked for too late when moving fast, and distant buildings off to the side stay blank](#models-are-asked-for-too-late-when-moving-fast-and-distant-buildings-off-to-the-side-stay-blank)
- [Things pop in at the fog's edge when moving fast](#things-pop-in-at-the-fogs-edge-when-moving-fast)
- [Street lights and traffic lights pop in close by at night](#street-lights-and-traffic-lights-pop-in-close-by-at-night)
- [Street lamps can't be seen from the air at night](#street-lamps-cant-be-seen-from-the-air-at-night)
- [The grass ends close by at a high Draw Distance](#the-grass-ends-close-by-at-a-high-draw-distance)
- [Cars and people end 160 m and 50 m away whatever the Draw Distance (two settings)](#cars-and-people-end-160-m-and-50-m-away-whatever-the-draw-distance-two-settings)
- [Distant buildings are cut off with a straight edge at the far clip](#distant-buildings-are-cut-off-with-a-straight-edge-at-the-far-clip)
- [A lamp's pool of light shows through the ground onto a road below it (the Queens tunnel)](#a-lamps-pool-of-light-shows-through-the-ground-onto-a-road-below-it-the-queens-tunnel)
- [Shadows of things in a park fall through the ground onto the road of the tunnel under it](#shadows-of-things-in-a-park-fall-through-the-ground-onto-the-road-of-the-tunnel-under-it)
- [The water turns almost white from above at dawn in San Fierro](#the-water-turns-almost-white-from-above-at-dawn-in-san-fierro)
- [The grass comes in over the first frames after a teleport, a load or an entry/exit](#the-grass-comes-in-over-the-first-frames-after-a-teleport-a-load-or-an-entryexit)
- [PS2 Visuals: the PlayStation 2's post effects and time cycle colours (an option, off by default)](#ps2-visuals-the-playstation-2s-post-effects-and-time-cycle-colours-an-option-off-by-default)
- [A day and night building's environment map follows its vertex colour, not its shininess](#a-day-and-night-buildings-environment-map-follows-its-vertex-colour-not-its-shininess)
- [PS2 assets: the map, models and textures of the player's own PS2 disc (an option, off by default)](#ps2-assets-the-map-models-and-textures-of-the-players-own-ps2-disc-an-option-off-by-default)

---

### The Hydra's jet thrusters are sometimes missing

- **Symptom:** the Hydra's jet exhaust flames don't show, now and then.
- **Cause:** `CPlane::PreRender` gives each nozzle's effect the product of the plane's and the nozzle's matrices.
  `CMatrix`'s `operator*` fills the rotation and position but leaves the RenderWare flags word as the stack had it, and
  the effect copies that with the matrix. Where it held `rwMATRIXINTERNALIDENTITY`, `RwMatrixMultiply` took the
  nozzle's matrix for the identity and the thrust was drawn by the map's origin.
- **Fix (from SilentPatch, MIT, by Silent; by B1ack_Wh1te):** the product's flags are cleared before the effect gets it.
- **Where:** `CPlane::PreRender`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5049](https://github.com/Almamu/sa_modern/pull/5049) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a Hydra with its engine on in the non-matching exe: the product's flags word was stack
  garbage (3f800000, then 08f56b94) in both builds, with the identity bit clear in those runs, so the missing thrust
  itself wasn't seen; the identity shortcut is read from `RwMatrixMultiply`.
- **Frame-rate related:** no.

### A gang member's photo with the sniper rifle out shows the sniper scope

- **Symptom:** when a gang member takes a photo during a mission while the player holds the sniper rifle, the camera's
  frame is drawn wrong (the sniper scope's texture).
- **Cause:** with the script's camera effect on, `CHud::DrawCrossHairs` uses the camera's frame sizes but takes the
  texture from the player's weapon's info.
- **Fix (from SilentPatch, MIT, by Silent; by Wesser):** with the camera effect on, the camera's weapon info is used.
- **Where:** `CHud::DrawCrossHairs`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5063](https://github.com/Almamu/sa_modern/pull/5063) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not drawn.
- **Frame-rate related:** no.

### Shooting stars are black

- **Symptom:** the shooting stars of clear early-morning skies are black streaks.
- **Cause:** `CClouds::Render` draws the star as an untextured line but leaves the texture the sprites before it set,
  so the line samples it and comes out black.
- **Fix (from SilentPatch, MIT, by Silent):** the texture is unset before the star is drawn.
- **Where:** `CClouds::Render`, `src/Game/Renderer/clouds.cpp`.
- **PR / issue:** [#5070](https://github.com/Almamu/sa_modern/pull/5070) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; a headless probe didn't reach the star.
- **Frame-rate related:** no.

### Race checkpoint arrows have the wrong colours until an entry marker is shown

- **Symptom:** the arrows over race checkpoints aren't coloured right if no entry/exit marker has been seen yet.
- **Cause:** `C3dMarkers::DirectionArrowsDraw` sets the arrows' material colours, but the geometry only uses them once
  `rpGEOMETRYMODULATEMATERIALCOLOR` is set, which only `C3dMarker::AddMarker` does (an entry/exit marker).
- **Fix (from SilentPatch, MIT, by Silent):** the arrows' geometry gets the flag before they're drawn.
- **Where:** `C3dMarkers::DirectionArrowsDraw`, `src/Game/Renderer/specialfx.cpp`.
- **PR / issue:** [#5079](https://github.com/Almamu/sa_modern/pull/5079) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading; a headless probe found the flag already set by Grove Street's entry markers in both builds.
- **Frame-rate related:** no.

### The weapon icon vanishes on the jet pack (and in aircraft) while a crosshair shows

- **Symptom:** the HUD's weapon icon disappears while flying the jet pack or aiming from an aircraft, whenever a
  crosshair is drawn.
- **Cause:** `CHud::DrawCrossHairs` turned the depth writes off at its start and back on at its end, so the rest of
  the HUD drew with them on. With the depth test off and writes on, RenderWare's D3D9 driver turns the depth buffer on
  (compare ALWAYS), and the weapon icon, a sprite at the depth of a point 1 unit away, is clipped once the camera's near
  clip is past 1 (2 on the jet pack, up to 5 in aircraft). The Linux port's own clip of the same sprite was
  [#4940](https://github.com/Almamu/sa_modern/pull/4940).
- **Fix (from SilentPatch, MIT, by Silent):** the crosshairs leave the depth writes as the HUD set them (off).
- **Where:** `CHud::DrawCrossHairs`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5092](https://github.com/Almamu/sa_modern/pull/5092) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, the scene hook with an M4, the script's crosshair on and the icon's near clip at 2: the
  depth writes were on at the icon and the icon missing in PC's build; off and drawn with `--fixes`.
- **Frame-rate related:** no.

### Peds and vehicles get no directional light; the rainy countryside evening is red

- **Symptom:** cars and peds look flat (no sunlight on them; a white car looks cream), and the rainy countryside
  weather at 8PM has a red tint.
- **Cause:** `CTimeCycle::Initialise` reads 52 values a line from timecyc.dat, the last the directional light
  multiplier, but PC's file has 51 on every line, so the multiplier kept whatever was on the stack (0 in our build).
  It was also stored in a byte before being scaled by 100, dropping any fraction. And the RAINY_COUNTRYSIDE 8PM line
  has one value where the ambient colour's three belong, so every value after it was read two places early.
- **Fix (from SilentPatch, MIT, by Silent):** the multiplier is scaled before it's stored. The file's own two bugs, the
  missing multiplier and the short 8PM line, are now [data fixes](Fixes-Data#timecycdat-has-no-light-multiplier-and-a-broken-rainy-countryside-evening-data-fix)
  in the shipped timecyc.dat. Until then (#5094) the code defaulted the multiplier to 1.0 and read a line three or more
  values short again without its first value, with the previous line's ambient colour; that goes with
  [#5545](https://github.com/Almamu/sa_modern/pull/5545).
- **Where:** `CTimeCycle::Initialise`, `src/Game/Core/Init_overlay.cpp`.
- **PR / issue:** [#5094](https://github.com/Almamu/sa_modern/pull/5094) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a probe logging the loaded table: every multiplier 0 and the 8PM line shifted in PC's
  build, every multiplier 100 and the line right with `--fixes`; grove-hud's car and CJ lit by the sun with `--fixes`.
- **Frame-rate related:** no.

### Lights on vehicles come and go with their materials

- **Symptom:** a nearby light (headlights, a fire) lights some of a car's parts and not others, or flickers on it.
- **Cause:** for each mesh with a specular map, `CCustomCarEnvMapPipeline::CustomPipeRenderCB` set its specular light
  as D3D9 device light 1, which RenderWare had given one of the atomic's own lights (the first extra directional, the
  game's stand-in for a nearby point light), and switched light 1 off after the mesh, so it stayed off for the rest of
  the atomic's meshes. The Linux port's copy of the pipeline does the same on purpose.
- **Fix (from SilentPatch, MIT, by Silent):** the specular light is device light 8, past every light RenderWare
  numbers; the port keeps RenderWare's light 1 on.
- **Where:** `CCustomCarEnvMapPipeline::CustomPipeRenderCB`, `src/Game/Pipes/MBR/CustomCarEnvMapPipeline.cpp`;
  `PortPipeSetSpecular`, `port/linux/renderer/glue/rwmbr_custompipes.cpp`.
- **PR / issue:** [#5097](https://github.com/Almamu/sa_modern/pull/5097) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only (RenderWare's light numbering and caches, and the pipeline's calls); not drawn.
- **Frame-rate related:** no.

### Wet roads don't reflect lights

- **Symptom:** in the rain, the roads never show the reflections of street lights and car lights.
- **Cause:** `CCoronas::RenderReflections` passes `RwIm2DGetNearScreenZ()` (0 on D3D9) as each reflection sprite's
  distance, and `CSprite::RenderBufferedOneXLUSprite` divides by it, so the sprites got an infinite screen z.
- **Fix (from SilentPatch, MIT, by Silent):** the reflections are drawn at a distance of 1, as the HUD's sprites are.
- **Where:** `CCoronas::RenderReflections`, `src/Game/Renderer/Coronas.cpp`.
- **PR / issue:** [#5099](https://github.com/Almamu/sa_modern/pull/5099) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, rain at night with the roads forced wet and a probe working out each reflection
  sprite's screen z: -inf for every one in PC's build, 0.70-0.90 with `--fixes` (the reflections were off the frame,
  so the frames don't show them).
- **Frame-rate related:** no.

### The Hunter's interior vanishes through its glass door

- **Symptom:** looking at a Hunter from its right side, the cockpit's interior disappears behind the glass door.
- **Cause:** the Hunter's left front door opens upwards like the Rustler's, but the helicopters' frame table marks
  door_lf a left-side part, so `CVisibilityPlugins` sorts it as if it were on the far side of the body when seen from
  the right.
- **Fix (from SilentPatch, MIT, by Silent):** for vehicles with the Rustler's animations, door_lf's atomics lose the
  left-side flag when the model is set up.
- **Where:** `CVehicleModelInfo::SetClump`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5100](https://github.com/Almamu/sa_modern/pull/5100) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a Hunter seen from its right side: the cockpit glass is flat grey in PC's build, and the seats
  and instruments show through it with `--fixes`.
- **Frame-rate related:** no.

### The "streaming memory bug": ped animation artefacts with high memory use

- **Symptom:** with a large streaming memory setting or a long session, new peds and objects can appear with skewed
  bones for a moment.
- **Cause:** `CClumpModelInfo::CreateInstance` sets up a skinned clump's dummy animation with
  `RtAnimInterpolatorSetCurrentAnim`, which writes two key frame pointers at each interpolated frame's start; the
  animation blending's frames have no room for them, so the pointers land on the rotation's x and y. Low heap addresses
  read as tiny floats; higher ones skew the rotation.
- **Fix (from SilentPatch, MIT, by Silent):** each frame is interpolated again after `SetCurrentAnim`, so the frames
  keep the identity rotation (what SilentPatch's link-less copy of `SetCurrentAnim` leaves).
- **Where:** `CClumpModelInfo::CreateInstance`, `src/Game/ModelInfo/ClumpModelInfo.cpp`.
- **PR / issue:** [#5101](https://github.com/Almamu/sa_modern/pull/5101) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off, the ports' own `GTA_PORT` reset from #4843 taken out):
  a new ped clump's rotations are up to 4.9e19 off the identity without the fix (the heap's addresses as floats), the
  identity with it.
- **Frame-rate related:** no.

### Car windows vanish from inside when the lights are on

- **Symptom:** with a car's headlights on, its windows can't be seen from inside the car.
- **Cause:** `CVehicle::DoHeadLightBeam`, drawn from the car's `Render` before its windows (`RenderAlphaAtomics`),
  ended by setting fixed render states, the cull mode back to cull-back among them, where the car is drawn with culling
  off: the windows lost their back faces.
- **Fix (from SilentPatch, MIT, by Silent):** the beam puts back the states it changed as they were.
- **Where:** `CVehicle::DoHeadLightBeam`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5113](https://github.com/Almamu/sa_modern/pull/5113) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car with its lights forced on at night: the cull mode at its windows was cull-back in
  PC's build and cull-none with `--fixes`. The inside view wasn't drawn.
- **Frame-rate related:** no.

### Vehicle lights go dark after they were first lit

- **Symptom:** once a car's lights have been on, its light glass looks dark when they're off.
- **Cause:** `CVehicleModelInfo::SetEditableMaterialsCB` saved only the first of a lit light material's three surface
  properties (ambient) before replacing all three, so the reset after the draw left its diffuse at 0.
- **Fix (from SilentPatch, MIT, by Silent):** the specular and diffuse are saved and restored too.
- **Where:** `CVehicleModelInfo::SetEditableMaterialsCB`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5114](https://github.com/Almamu/sa_modern/pull/5114) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car with its lights forced on: the light material's diffuse before each draw was 0.00
  in PC's build and 1.00 with `--fixes`.
- **Frame-rate related:** no.

### Weapons are invisible through a car window, and a held weapon lights other objects

- **Symptom:** a ped's weapon can't be seen through a vehicle's window; some objects drawn after a ped holding a weapon
  are lit wrongly.
- **Cause:** `CPed::Render` only queued the ped; `CVisibilityPlugins::RenderWeaponPedsForPC` drew every weapon after
  the whole scene, behind the windows' depth, and set up each ped's lighting without removing it.
- **Fix (from SilentPatch, MIT, by Silent):** the weapon is drawn with the ped, under its lighting; the late pass draws
  only muzzle flashes and removes each ped's lighting after its own.
- **Where:** `CPed::Render`, `src/Game/Peds/Ped.cpp`; `CVisibilityPlugins::RenderWeaponPedsForPC`,
  `src/Game/RwStuff/VisibilityPlugins.cpp`.
- **PR / issue:** [#5115](https://github.com/Almamu/sa_modern/pull/5115) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, CJ with an M4 at night: the directional light was left on after the weapon pass in PC's
  build and off with `--fixes`; the M4 is drawn in both. A weapon behind a window wasn't drawn.
- **Frame-rate related:** no.

### Parts that fly off a car are black, unlit and one-sided

- **Symptom:** a bonnet, boot or door knocked off a car is black (or dark green) instead of the car's colour, and
  vanishes from behind.
- **Cause:** `CObject::Render` set the car's colours on the model info but never applied them to the part's
  materials, drew it with back faces culled, and the part had no `bLightObject`, so no lights were set up for it.
- **Fix (from SilentPatch, MIT, by Silent):** the part's materials get the car's colours for the draw, culling is off
  around it, and `SpawnFlyingComponent` makes it a lit object.
- **Where:** `CObject::Render`, `src/Game/Objects/Object.cpp`; `CAutomobile::SpawnFlyingComponent`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5116](https://github.com/Almamu/sa_modern/pull/5116) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a red car's bonnet spawned as a flying part: placeholder green-black and culled in PC's
  build, red, unculled and lit with `--fixes` (frames and probe).
- **Frame-rate related:** no.

### Blown-up cars keep their colour and shine

- **Symptom:** at Visual FX quality High and up, a burnt-out wreck still shows its paint colour and shines.
- **Cause:** the car pipeline skips a wreck's environment maps but not its specular pass at High and up, and the
  specular light (ambient 0.75) lit the wreck far above its scorched darkness.
- **Fix (from SilentPatch, MIT, by Silent):** a scorched wreck gets no specular pass.
- **Where:** `CCustomCarEnvMapPipeline::CustomPipeRenderCB`, `src/Game/Pipes/MBR/CustomCarEnvMapPipeline.cpp`, and
  the Linux port's copy.
- **PR / issue:** [#5118](https://github.com/Almamu/sa_modern/pull/5118) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, a car blown up at FX quality High: its meshes got the specular pass in PC's build and
  none with `--fixes`; the wreck is darker in the frame.
- **Frame-rate related:** no.

### Car paint glows at night once the sunlight is fixed

**Symptom (with the fixes on):** a white car at 23:00 glows bright white. **Cause:** PC's vehicle specular light (`CClouds::RenderHorizon`'s `specularLight`) carries 0.75 ambient and 0.25 diffuse on top of its highlight, which stood in for the directional sunlight cars never got on PC (the timecycle's multiplier was 0, fixed in #5094); with that fixed, the paint is lit twice. **Fix (from SilentPatch, by aap; `GTA_FIXES`, #5123):** the specular light adds only its highlight, in PC's pipeline and the port's copy. **Checked:** under wine, the night scene's white Infernus goes from glowing white to grey.

### A fence hides its own model's floor and walls behind the mesh

- **Symptom:** looking through a chain-link fence, parts of the same building behind it (a footbridge's floor, ramp
  and frames, a house's walls) are missing behind the strands, and the tracks, ground or sky that were drawn earlier
  show through instead. It's worst up close, where the strands are magnified and their soft edges wide. Seen on the
  caged footbridge over the tracks near Unity Station, Los Santos (`lasbrid1_LAS`), and at fences in front of houses.
- **Cause:** a model's meshes are drawn in the order of its DFF's mesh list. The footbridge's has the fence
  (`lasjmfence1`, a soft-edged alpha mask) second of six, before the walkway's concrete, floor and ramps. The fence's
  texels between the alpha test's reference and opaque write depth, so the meshes drawn after them fail the depth test
  behind every strand. RenderWare's own mesh builder puts translucent materials last (`SortPolygons`), but a streamed
  DFF keeps the exporter's order. The original exe draws it the same.
- **Fix:** each atomic model's meshes are put in the builder's order once, as the model is set up: solid materials
  first, translucent ones (a raster format with alpha, or material alpha below 255) after, each group keeping its
  order.
- **Where:** `CAtomicModelInfo::SetAtomic` and its helper, `src/Game/ModelInfo/AtomicModelInfo.cpp`.
- **PR / issue:** [#5422](https://github.com/Almamu/sa_modern/pull/5422) /
  [#5421](https://github.com/Almamu/sa_modern/issues/5421).
- **Verified:** with the scene hook on the footbridge, D3D9 (the non-matching exe under wine) and the Linux port's
  Vulkan drew the same cut-away frames before the fix; after it, the frames and parapet behind the mesh are whole, in
  D3D9, Vulkan and Metal (3456x2234, the user's settings). Top: Vulkan at noon; bottom: Metal at night.

  ![before](images/fence-mesh-order-before.png) ![after](images/fence-mesh-order-after.png)
- **Frame-rate related:** no.

### A clip's last bullet has no muzzle flash

- **Symptom:** every shot of a gun shows a muzzle flash except the one that empties the clip.
- **Cause:** `CTaskSimpleUseGun::FireGun` shows the flash only when the weapon's state after `CWeapon::Fire` is
  "firing", and the shot that empties a clip leaves it "reloading".
- **Fix (from SilentPatch, MIT, by Silent):** the flash follows `Fire`'s result: whether the gun fired.
- **Where:** `CTaskSimpleUseGun::FireGun`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5047](https://github.com/Almamu/sa_modern/pull/5047) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The health triangle over a recruitable ped points the wrong way

- **Symptom:** aiming at a Grove Street member CJ can recruit shows the health triangle pointing up, like any ped,
  while aiming at a Ballas member shows it upside down, the recruitable peds' marker.
- **Cause:** `CPlayerPed::DrawTriangleForMouseRecruitPed` turns the triangle over for ped type `PEDTYPE_GANG1` (the
  Ballas), where every other recruiting test takes `PEDTYPE_GANG2` (Grove Street).
- **Fix (from SilentPatch, MIT, by Silent):** the triangle is turned over for `PEDTYPE_GANG2`.
- **Where:** `CPlayerPed::DrawTriangleForMouseRecruitPed`, `src/Game/Peds/PlayerPed.cpp`.
- **PR / issue:** [#5056](https://github.com/Almamu/sa_modern/pull/5056) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Dirty cars never get clean

- **Symptom:** a car's dirt never changed: washing (rain, water) or a respray left it as dirty as its model's texture.
- **Cause:** `CCarFXRenderer::RemapDirt` gives a model's dirt materials (`CVehicleModelInfo::m_aDirtMaterials`) the
  texture of the vehicle's dirt level before each render, but PC's `FindEditableMaterialList` never fills that list.
- **Fix (from SilentPatch, MIT, by Silent):** `FindEditableMaterialList` collects the model's and its extras'
  "vehiclegrunge256" materials, as Android's does (32 slots; the stock models have 27 at most), and `RemapDirt` goes
  through all of them.
- **Where:** `CVehicleModelInfo::FindEditableMaterialList`, `CCarFXRenderer::RemapDirt`,
  `src/Game/ModelInfo/VehicleModelInfo.cpp`, `src/Game/Pipes/CarFXRenderer.cpp`.
- **PR / issue:** [#5074](https://github.com/Almamu/sa_modern/pull/5074) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### Every car of a model has the same number plate; bikes have none

- **Symptom:** all the cars of a model showed the same plate text; a script's or car generator's custom plate was
  dropped when the model wasn't loaded yet, and showed on only one of a model's plate materials; bikes never showed a
  plate of their own.
- **Cause:** `CVehicleModelInfo::SetCarCustomPlate` puts one random plate on the model's "carplate" material when it
  loads and keeps only the last such material, which `CVehicle::CustomCarPlate_TextureCreate` hands every vehicle
  without a custom plate; `CustomCarPlatingAvailable` (needed to take a custom plate) is false until the model is
  loaded; `SetupRender`/`ResetAfterRender` swap the plate on cars only.
- **Fix (from SilentPatch, MIT, by Silent):** each vehicle makes its own plate (the custom text, or a random one), and
  while it renders, any vehicle's every "carplate" material shows it and every "carpback" its design.
- **Where:** `CVehicleModelInfo::SetCarCustomPlate`, `CVehicle::CustomCarPlate_TextureCreate`,
  `SetupRender`/`ResetAfterRender`, `src/Game/ModelInfo/VehicleModelInfo.cpp`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5084](https://github.com/Almamu/sa_modern/pull/5084) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### extra6 is never picked; asked-for extras carry over (lightless taxis, bikes without engines)

- **Symptom:** a model whose extras rule is "any" never showed its sixth extra; after a stored car or a script asked
  for extras for a model without any, the next taxi could come without its roof light, or a bike without its engine.
- **Cause:** `COMPRULE_ANY` picks with `GetRandomNumberInRange(0, 5)`, which is 0 to 4; and
  `CVehicleModelInfo::CreateInstance` uses up `SetComponentsToUse`'s request only for a model with extras, so it
  stayed for the next vehicle that has some.
- **Fix (from SilentPatch, MIT, by Silent):** the pick covers all six extras, and a model without extras clears the
  request too.
- **Where:** `CVehicleModelInfo::ChooseComponent`, `CreateInstance`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5085](https://github.com/Almamu/sa_modern/pull/5085) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### LODs show far too early with an RC vehicle (Supply Lines)

- **Symptom:** driving an RC vehicle (as in "Supply Lines...") with CJ outside the main map, the world shows its
  low-detail models up close.
- **Cause:** `CRenderer::ConstructRenderList` scales the LOD distances by the camera's height and decides whether the
  player is in the sky only when the player is in the main map, and takes CJ for the player even when the camera
  follows his RC vehicle.
- **Fix (from SilentPatch, MIT, by Silent):** a remote-controlled vehicle is taken in CJ's place for those tests.
- **Where:** `CRenderer::ConstructRenderList`, `src/Game/Core/Renderer.cpp`.
- **PR / issue:** [#5088](https://github.com/Almamu/sa_modern/pull/5088) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The world flickers looking down at a high draw distance

- **Symptom:** looking down from high up at a high draw distance, buildings and objects flicker.
- **Cause:** `CStreaming`'s list of the buildings and objects that have their RenderWare object held 1000; with more
  in view, making one's object deleted another's still in view, which came back a frame later.
- **Fix (from SilentPatch, MIT, by Silent):** the list holds 1250.
- **Where:** `NUM_RW_OBJECT_INSTANCES`, `CStreaming::Init2`, `src/Game/Renderer/Streaming.h`.
- **PR / issue:** [#5089](https://github.com/Almamu/sa_modern/pull/5089) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Shadows and lights on objects rotated about X land on them

- **Symptom:** on a map object tilted about its X or Y axis (a ramp, a slanted roof or deck), shadows and the light
  patches drawn like them land beside the surface or float above or under it.
- **Cause:** `CShadows::CastShadowEntityXY` takes the shadow's cut polygon back to the world with only the object's
  right and forward vectors' x and y, and adds its height unturned, which is the inverse only for an object turned
  about Z.
- **Fix (from SilentPatch, MIT, by Silent):** the points go back through the object's whole matrix.
- **Where:** `CShadows::CastShadowEntityXY`, `src/Game/Renderer/Shadows.cpp`.
- **PR / issue:** [#5112](https://github.com/Almamu/sa_modern/pull/5112) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The glow under fires and pickups shows

- **Symptom:** the coloured light on the ground under a fire and under a pickup never shows on PC.
- **Cause:** those are additive shadows stored with a brightness, the vertices' alpha, of 0, and `RenderScene` draws
  the static and stored shadows with the alpha test on (`CShadows` sets its reference to 0), so every pixel of them is
  thrown away.
- **Fix (from SilentPatch, MIT, by Silent):** `RenderScene` draws the static and stored shadows with the alpha test
  off, and puts it back after them.
- **Where:** `RenderScene`, `src/Game/Core/Main.cpp`.
- **PR / issue:** [#5117](https://github.com/Almamu/sa_modern/pull/5117) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The parachute keeps its skin pipeline (its animations show)

- **Symptom:** the parachute doesn't animate: it's drawn rigid, in its bind pose.
- **Cause:** at load `CCustomBuildingRenderer::AtomicSetup` gives any atomic whose geometry has the day-night extra
  vertex colours the day-night building pipeline, replacing a skinned atomic's skin pipeline.
- **Fix (from SilentPatch, MIT, by Silent):** an atomic with the skin plugin's pipeline keeps it.
- **Where:** `CCustomBuildingRenderer::AtomicSetup`, `src/Game/Pipes/CustomBuildingRenderer.cpp`.
- **PR / issue:** [#5119](https://github.com/Almamu/sa_modern/pull/5119) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### Model frames named with a typo aren't found (DFT-30 wheel, Dumper suspension, Uranus tail lights, boat radars)

- **Symptom:** the DFT-30 had no middle left wheel, the Dumper's suspension didn't move, the Uranus's tail light
  coronas lit up inside the car, the Predator's and Tropic's radars didn't turn, the Dodo's elevator didn't move (and
  the Sweeper's brushes couldn't be animated).
- **Cause:** the vehicle frame tables name `wheel_lm_dummy`, `transmission_f`/`_r`, `taillights`/`taillights2`,
  `misc_a`/`misc_b`, `boat_moving_hi` and `elevator_r`, but those models' frames are `wheel_lm`, `transmision_f`/`_r`,
  `tailights`/`tailights2`, `misca`/`miscb`, `boat_moving` and `elevator`, and
  `CClumpModelInfo::FindFrameFromNameWithoutIdCB` compares the names exactly (case aside).
- **Fix (from SilentPatch, MIT, by Silent):** the compare also accepts those model names for the table's.
- **Where:** `CClumpModelInfo::FindFrameFromNameWithoutIdCB`, `src/Game/ModelInfo/ClumpModelInfo.cpp`.
- **PR / issue:** [#5120](https://github.com/Almamu/sa_modern/pull/5120) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; frame names read from the install's `gta3.img`;
  not tried in game.
- **Frame-rate related:** no.

### Moving parts never move (Phoenix scoop, Sweeper brushes, Newsvan dish, plane flaps); engine parts turn with the engine off

- **Symptom:** the Phoenix's hood scoop, the Sweeper's brushes, the Newsvan's dish, the Beagle's second elevator half
  and the Stuntplane's upper ailerons never moved; BF Injection's, Bandito's and Hotknife's engine parts kept turning
  with the engine off.
- **Cause:** `CAutomobile::PreRender` and `CPlane::PreRender` have no code for those frames, and the engine parts'
  rotation is the time step whether the engine runs or not.
- **Fix (from SilentPatch, MIT, by Silent):** the scoop opens with the throttle and flutters, the brushes turn (engine
  on) and the dish turns round; the Beagle's `gear_l` frame and the Stuntplane's `misc_a`/`misc_b` copy the rotation
  of `elevator_r` and the ailerons; the engine parts' step is 0 with the engine off.
- **Where:** `CAutomobile::PreRender`, `CPlane::PreRender`, `src/Game/Vehicles/Automobile.cpp`,
  `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5121](https://github.com/Almamu/sa_modern/pull/5121) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### Weapons and the jetpack cast shadows

- **Symptom:** a ped's shadow has empty hands, and CJ's has no jetpack.
- **Cause:** `CRealTimeShadow::Update` renders only the ped's own clump into the shadow camera; the weapon and the
  jetpack are clumps of their own, drawn later.
- **Fix (from SilentPatch, MIT, by Silent):** `CShadowCamera::Update` takes the ped and also draws its weapon (where
  `CPed::Render` would draw it, placed on its bone as `RenderWeaponPedsForPC` does, both guns of a pair) and its
  jetpack.
- **Where:** `CShadowCamera::Update`, `CRealTimeShadow::Update`, `src/Game/Renderer/RealTimeShadow.cpp`.
- **PR / issue:** [#5122](https://github.com/Almamu/sa_modern/pull/5122) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The Rhino has no lights

- **Symptom:** the Rhino never showed its headlights, tail lights, coronas or beams.
- **Cause:** `CAutomobile::PreRender` (`DoVehicleLights`) and `CAutomobile::Render` (`DoHeadLightBeam`) leave out
  `MODEL_RHINO`, a III/Vice City leftover, though SA's Rhino model has its light positions.
- **Fix (from SilentPatch, MIT, by Silent; contributed by rx):** the Rhino isn't left out.
- **Where:** `CAutomobile::PreRender`, `CAutomobile::Render`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5124](https://github.com/Almamu/sa_modern/pull/5124) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The credits scale to the resolution

- **Symptom:** at a higher resolution the credits are small and packed together, the roll takes longer, and
  lines appear and vanish 20 pixels inside the screen's edges.
- **Cause:** `CCredits::PrintCreditText` places and sizes the lines in pixels with numbers made for 640 x 448, and
  draws a line only between 20 pixels from the top and 20 above the bottom.
- **Fix (from SilentPatch, MIT, by Silent):** the lines are laid out on the 640 x 448 screen and scaled when printed
  (font scale, position, the shadow's offset), and a line shows from 20 under the bottom edge to 1 from the top.
- **Where:** `CCredits::PrintCreditText`, `CCredits::RenderCredits`, `src/Game/Renderer/credits_overlay.cpp`.
- **PR / issue:** [#5125](https://github.com/Almamu/sa_modern/pull/5125) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The heat haze and the underwater ripple scale to the resolution

- **Symptom:** after a change of resolution in the menu the heat haze keeps the old resolution's size; under water,
  the ripple has more, finer waves the higher the resolution.
- **Cause:** `CSettings__SetCurrentVideoMode` sets the post effects up before the new size is in `RsGlobal`, and
  `CPostEffects::HeatHazeFXInit` does nothing while the haze's type is unchanged; `UnderWaterRipple`'s sine runs over
  the screen's rows in pixels.
- **Fix (from SilentPatch, MIT, by Silent):** the size is set first and the haze's type forgotten, so it's set up again
  for the new size; the ripple's frequency is scaled by 480 over the screen's height.
- **Where:** `CSettings__SetCurrentVideoMode` (`src/Game/win/osw.cpp`, and the Linux port's
  `port/linux/platform/osw_linux.cpp`), `CPostEffects::Render` (`src/Game/Renderer/PostEffects.cpp`).
- **PR / issue:** [#5127](https://github.com/Almamu/sa_modern/pull/5127) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### Dual rear wheels don't show

- **Symptom:** vehicles with dual rear wheels in their handling (the Yosemite, the Tanker and others) showed single
  ones.
- **Cause:** `CVehicleModelInfo::PreprocessHierarchy` sets the extra wheel's matrix to the identity and then moves it,
  but leaves it marked as the identity (`rwMATRIXINTERNALIDENTITY`), so RenderWare skips the move and draws it inside
  the other wheel; trailers also got only their rear wheels doubled.
- **Fix (from SilentPatch, MIT, by Silent):** the mark is cleared after the move (`RwMatrixUpdate`), and a trailer
  with the flag has all its wheels doubled.
- **Where:** `CVehicleModelInfo::PreprocessHierarchy`, `src/Game/ModelInfo/VehicleModelInfo.cpp`.
- **PR / issue:** [#5130](https://github.com/Almamu/sa_modern/pull/5130) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The HUD's sprites and texts scale to the resolution

- **Symptom:** at a higher resolution the lens flares, the heat-seeker's lock-on, the gamepad's aiming triangles and
  the co-op crosshairs are small; the mission title and Mission Passed stay longer on wider screens (4.3 s more at
  1920 wide); a text box's background hugs its text; after a script drew text, the radio station's name could wrap.
- **Cause:** `CCoronas::Render` and `CWeaponEffects::Render` size those sprites in pixels; `CHud`'s big messages
  wait for a cut slide-in to cross the screen in pixels; `CFont::GetTextRect` pads by 4 pixels;
  `CAERadioTrackManager::DisplayRadioStationName` sets no centre size.
- **Fix (from SilentPatch, MIT, by Silent; the text padding contributed there by Wesser):** the sizes and the padding
  are scaled by the HUD's scale (the gamepad's triangles by the height), the slide-in crosses the 640-wide screen,
  and the radio name is centred on the screen's width.
- **Where:** `CCoronas::Render` (`src/Game/Renderer/Coronas.cpp`), `CWeaponEffects::Render`
  (`src/Game/Weapons/WeaponEffects.cpp`), `CHud::DrawMissionTitle`, `CHud::DrawSuccessFailedMessage`
  (`src/Game/FrontEnd/hud.cpp`), `CFont::GetTextRect` (`src/Game/Renderer/font.cpp`),
  `CAERadioTrackManager::DisplayRadioStationName` (`src/Game/Audio/AERadioTrackManager.cpp`).
- **PR / issue:** [#5131](https://github.com/Almamu/sa_modern/pull/5131) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 in the Linux port); not checked in game.
- **Frame-rate related:** no.

### The Quadbike: no wind on CJ's clothes, handlebars turning on their own

- **Symptom:** riding a Quadbike, the wind didn't move CJ's clothes, and at low speed its handlebars turned when CJ's
  hands didn't.
- **Cause:** `CPed::PreRenderAfterTest` flaps the clothes on bikes and open-top cars only, and the Quadbike is
  neither; `CBike::ProcessRiderAnims` eases the steering lean (which turns the Quadbike's handlebars) towards full
  steer while the walk-back, drive-by or standstill animations have blended the steering ones out.
- **Fix (from SilentPatch, MIT, by Silent; contributed by Wesser):** the Quadbike counts for the wind, and the
  steering lean is 0 while those animations are on or under the foot-down speed.
- **Where:** `CPed::PreRenderAfterTest`, `CBike::ProcessRiderAnims`, `src/Game/Peds/Ped.cpp`,
  `src/Game/Vehicles/Bike.cpp`.
- **PR / issue:** [#5132](https://github.com/Almamu/sa_modern/pull/5132) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### The radio change moves CJ's whole body, and plays in the Kart

- **Symptom:** changing the radio station, CJ's whole body snapped to an ordinary car seat's pose in low cars, trucks,
  standing boats and with the pro driving animations, and in the Kart he reached for a radio it doesn't have.
- **Cause:** `CVehicle::ProcessDrivingAnims` blends in `ANIM_STD_CAR_RADIO`, a whole body animation, for every
  vehicle.
- **Fix (from SilentPatch, MIT, by Silent; contributed by Wesser, improved by B1ack_Wh1te):** no radio animation in
  the Kart; elsewhere it moves only the head and the right arm and hand, and on a standing boat it isn't added to the
  standing pose.
- **Where:** `CVehicle::ProcessDrivingAnims`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5134](https://github.com/Almamu/sa_modern/pull/5134) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### A ped jumps at a van's rear doors; CJ sinks into a bike jumped on from the front

- **Symptom:** a ped getting into a van's back moved sideways as the door animation started; CJ getting on a bike from
  the front sank into it.
- **Cause:** `CCarEnterExit::GetPositionToOpenCarDoor` tests the van's animation group against 101, `ANIM_VEH_VAN`'s
  own number, where the handling's group counts from `ANIM_VEH_STD` (the van's is 13), so it kept the seat offset the
  line-up during the animation leaves out; `CTaskUtilityLineUpPedWithCar::GetLocalPositionToOpenCarDoor` adds the
  front animation's height offset where the walk-up position takes it off.
- **Fix (from SilentPatch, MIT, by Silent; contributed by B1ack_Wh1te):** the van test compares `ANIM_VEH_STD` + the
  group with `ANIM_VEH_VAN`, and the front line-up takes the height offset off.
- **Where:** `CCarEnterExit::GetPositionToOpenCarDoor`, `CTaskUtilityLineUpPedWithCar::GetLocalPositionToOpenCarDoor`,
  `src/Game/Task/TaskCarUtils.cpp`.
- **PR / issue:** [#5135](https://github.com/Almamu/sa_modern/pull/5135) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### A car's rear left light ignores its own damage

- **Symptom:** smashing a car's rear left corner leaves its left tail and brake light working; smashing the rear
  right corner puts out both tail lights.
- **Cause:** `CVehicle::DoVehicleLights` tests the right tail light's damage status for the rear left light too.
- **Fix (from SilentPatch, MIT, by Silent):** the rear left light tests `LEFT_TAIL_LIGHT`.
- **Where:** `CVehicle::DoVehicleLights`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5291](https://github.com/Almamu/sa_modern/pull/5291) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and clang 21 for the Linux port); in the headless Linux port with the
  scene hook, a probe smashing one tail light of a lit car at night: PC keeps both lit for the left and puts out both
  for the right, the fix puts out only the smashed side's. The panel-to-light mapping was read in
  `CDamageManager::ApplyDamage`. Not seen on screen.
- **Frame-rate related:** no.

### The moon has no phases

- **Symptom:** the moon is always full, every night of the month.
- **Cause:** `CClouds::Render` draws the moon in three steps: it marks the moon's square in the frame's alpha, takes away the alpha where the Earth's shadow is with a moving mask (particle.txd's `lunar`), and draws the moon only where alpha is left. The mask was blended additively, so it took nothing away.
- **Fix (from SilentPatch, MIT, by Silent; by aap):** the mask replaces the frame's alpha and writes no colour (D3D9's colour write mask), with no alpha test. Needs 32-bit colour. The Linux, macOS and clang-built ports' renderer (RWMBR) gained a colour write mask (`rqColorWriteMask`) for it.
- **Where:** `CClouds::Render`, `src/Game/Renderer/clouds.cpp`; RWMBR's `barstate.cpp` and its GL ES 2, Vulkan and Metal state; `port/linux/stubs/render_null.cpp`.
- **PR / issue:** [#5300](https://github.com/Almamu/sa_modern/pull/5300) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** in the Linux port (Vulkan, lavapipe): a crescent on day 10 and the other phase on day 20, against a full moon without `GTA_FIXES`. The D3D9 exe was built with the fix but not run.
- **Frame-rate related:** no.

### A loaded replay's bikes, helicopters, planes and trains pop in late

- **Symptom:** when a replay is played from the file (or as an instant replay once their models have streamed out), its BMXs, helicopters, planes and trains are missing for the first half-second to two seconds, then pop in. Ambient police helicopters, planes and BMX riders are in most recordings.
- **Cause:** before playback, `CReplay::StreamAllNecessaryCarsAndPeds` loads the models of the car, motorbike and new-ped packets, but not those of the BMX, heli, plane and train packets. Playback skips a vehicle whose model isn't loaded, and only then asks for it.
- **Fix:** the BMX, heli, plane and train packets' models are loaded before playback too.
- **Where:** `CReplay::StreamAllNecessaryCarsAndPeds`, `src/Game/Control/replay.cpp`.
- **PR / issue:** [#5626](https://github.com/Almamu/sa_modern/pull/5626) / [#4427](https://github.com/Almamu/sa_modern/issues/4427).
- **Verified:** in the Linux port (GL, llvmpipe, 30 fps steps), replays were recorded at Grove Street (a BMX, a Maverick and a Dodo) and at Unity Station (a train), then loaded in a new game with those models flushed. Before the fix the vehicles first appeared at playback frames 11-68; after it, at frame 0. A car/ped-only replay requests the same models and plays back the same before and after.

  ![BEFORE / AFTER: Grove Street, playback frames 5-60](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/4427/fixf-grove-before-after.png)
  ![BEFORE / AFTER: Unity Station's train, playback frames 10-60](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/4427/fixf-train-before-after.png)
- **Frame-rate related:** no.

### The world streams in at the frame rate: pop-in at low frame rates

- **Symptom:** flying low or driving fast at 30 fps (PC's frame limit) or lower, buildings, trees and props show up late: about 11 visible entities a frame are drawn with no model and no LOD in a low plane flight at 30 fps, against 1.5 at 144 fps. On-screen models wait 466 ms (median) for their model at 30 fps, against 20 ms at 144.
- **Cause:** `CStreaming::LoadRequestedModels` handled one of its two read channels a frame, in turn: it processed that channel's finished read and asked for the next batch on each idle channel. So a frame took at most one batch (1 to 1.4 models on average), and a finished read waited two frames before it was used. Streaming ran at the frame rate, and at 30 fps it couldn't keep up with the ~50 models a second a low flight needs.
- **Fix:** each frame goes on in passes while a time budget lasts: each pass processes every channel whose read is done (it never waits for the disk) and asks for a batch on each idle channel, and after a pass that did nothing it waits for the read in flight (never past the budget's end: a read from the OS cache or an SSD ends well inside a millisecond, but seldom before the pass that started it is over), then processes it and starts the next. At least one pass is always made. A wait that runs out of budget (a disk slower than the budget) makes the next frames skip waiting for a while (1, 3, 7, 15, up to 31 frames). Big models keep PC's handling (channel 0 only, one at a time, in two stages). The budget is sa.ini's `[Game] StreamingBudgetMs` (no menu row), `3` by default, `0` to `50`; `0` is PC's code as it was.
- **Where:** `CStreaming::LoadRequestedModels`, `src/Game/Renderer/streaming.cpp`; the wait is `CdStreamWait` in `src/Game/IOP/cdstream/eecdstream_osw.cpp` (Windows: the channel's semaphore and a high-resolution timer) and `port/linux/platform/cdstream_linux.cpp` (the reader's condition, timed); the setting in `src/Game/Core/UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5717](https://github.com/Almamu/sa_modern/pull/5717) and [#5718](https://github.com/Almamu/sa_modern/pull/5718) (the wait) / [#5706](https://github.com/Almamu/sa_modern/issues/5706) ([#5705](https://github.com/Almamu/sa_modern/issues/5705)).
- **Verified:** in the x86-64 Linux port on an RX 5700 XT (GL ES and Vulkan, offscreen), with smeas1's scratch streaming trace and repeatable kinematic paths (a plane 35 m up at 70 m/s, a road drive at 40 m/s) at 15, 30, 60 and 144 fps. Plane at 30 fps: on-screen wait 466 → 99 ms (median), 1932 → 333 ms (p90), blank entities 11.3 → 3.2 a frame, 26.7 → 41.2 batches a second. At 15 fps: 1466 → 466 ms, 24.9 → 11.7 blank. Frame times are unchanged (p99 33.4 ms at 30 fps), the loop takes 0.1 ms a frame on average (p99 1.1 ms). `StreamingBudgetMs=0` gave PC's numbers. Save loads and a new game's start take the same time. With the wait (#5718), the on-screen wait is one frame at every rate, median and p90: at 30 fps 99 / 301 → 33 / 34 ms, blank entities 3.2 → 1.5; at 15 fps 466 / 1866 → 66 / 67 ms, 12.0 → 1.6. The loop's p99 is then about 3 ms a frame and frame-time p99 is unchanged. On a simulated 8 ms disk the wait keeps to the budget. Flying higher than 50 m above the ground still shows pop-in: there `CRenderer::ms_bInTheSky` stops the renderer asking for on-screen models (#5704), which this doesn't change.

  ![BEFORE / AFTER: the plane flight at 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5706/5706-strip-plane-30fps.png)
  ![On-screen wait, BEFORE / AFTER](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5706/5706-after-latency.png)
  ![Blank entities over the flight at 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5706/5706-after-blank-ts-30.png)
  ![BEFORE (#5717) / AFTER (the wait): the plane flight at 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5706/5706-wait-strip-plane-30fps.png)
  ![On-screen wait, #5717 / the wait](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5706/5706-wait-latency.png)
- **Frame-rate related:** yes.

### Trees and props stay blank when flying high

- **Symptom:** flying a plane or helicopter more than 50 m above the ground, trees and props ahead stay blank (no model and no LOD) until you descend. In an 80 m flight, about 28 entities a frame are blank, at every frame rate.
- **Cause:** `CRenderer::ConstructRenderList` sets `ms_bInTheSky` when the player is in a vehicle more than 50 m above the ground and 10 m above the buildings, on the main map. While it's set, `CRenderer::ScanSectorList` requests no on-screen model at all. Trees and most props have no LOD, so nothing is drawn in their place.
- **Fix:** the rule stays, but while in the sky the priority sectors still request their on-screen models: those within 100 m, or within 0.36 rad of the camera's heading. PC's occlusion and `m_loadingPriority` logic are kept, and the rest of the wide view still requests nothing, as on PC. sa.ini's `[Game] SkyStreaming` (no menu row) is `1` by default; `0` is PC's rule.
- **Where:** `CRenderer::ScanSectorList`, `src/Game/Core/Renderer.cpp`; the setting in `src/Game/Core/UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5720](https://github.com/Almamu/sa_modern/pull/5720) (draft) / [#5704](https://github.com/Almamu/sa_modern/issues/5704) ([#5705](https://github.com/Almamu/sa_modern/issues/5705)).
- **Verified:**
  - **Setup:** the x86-64 Linux port with #5717 and #5718, on an RX 5700 XT (GL ES and Vulkan, offscreen), using the scratch streaming trace and kinematic paths: an 80 m flight at 120 m/s, and a climb from 20 to 150 m at 70 m/s. Each ran at 30 and 144 fps.
  - **Blank entities a frame:** 27.9 → 2.6 in the high flight and 11.3 → 1.6 in the climb, at both frame rates and on both renderers.
  - **Unchanged:** the request list, the on-screen wait (one frame) and frame-time p50/p99.
  - **The cost under PC's 50 MB budget:** evictions per minute go from 208 to 2792 (high flight) and from 652 to 1929 (climb). With [#5719](https://github.com/Almamu/sa_modern/pull/5719)'s 512 MB budget they stay at PC's numbers.
  - **A distance cap on the priority sectors:** 400 m changed nothing, and 200 m left 3× the blanks, so there's none.

  ![BEFORE / AFTER: high flight, 80 m up, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5704/5704-strip-high-30fps.png)
  ![BEFORE / AFTER: climb from 20 to 150 m, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5704/5704-strip-climb-30fps.png)
  ![Blank entities over the high flight, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5704/5704-blank-high-30fps.png)
- **Frame-rate related:** no.


### Models still in view are let go and read again: a 50 MB streaming memory

- **Symptom:** flying or driving, buildings, trees and props pop in again where you've just been, and coming back over a place you flew over a minute ago, much of it is drawn blank for a moment. At high frame rates, models are let go and read again tens of milliseconds later.
- **Cause:** `CStreaming::Init2` gave streaming 50 MB of IMG data (counted as each file's sectors), after `ReadIniFile`, so stream.ini's `memory` and `vehicles` lines never took effect. It was full about 20 s into a drive or a low flight and stayed full: 1200–3800 models were let go a minute, and at 144 fps 20% of a flight's loads were models let go less than 5 s before. The loaded list kept load order (moved only by a `RequestModel` of a loaded model), so `RemoveLeastUsedModel` let go of models in view. `ms_rwObjectInstances` (1000 on PC, 1250 with SilentPatch's fix) was full in every moving run too, with 1500–6200 forced deletes a run. And `IsTxdUsedByRequestedModels` walked the request list and both channels for every TXD it looked at (and tested the loop's counter instead of the model for a TXD in a channel, #5713).
- **Fix:** sa.ini's `[Game] StreamingMemoryMB` (no menu row), `512` by default, `50` (PC's) to `1024` (`512` on the 32-bit builds). stream.ini's lines count where they ask for more. `ms_rwObjectInstances` has 6000 links (unbounded, at most 3190 were used). The checks of whether a waiting model needs a TXD or an anim file read counts kept as models' statuses change, which also fixes #5713's `i`/`index` bug. A rendered model, its TXD and the TXD's parent move to the front of the loaded list, so the models let go first are the ones rendered longest ago.
- **Where:** `CStreaming::ChooseMemoryBudget`, `CStreamingInfo::SetStatus`, `CStreaming::CountPendingModel`, `IsTxdUsedByRequestedModels`, `AreAnimsUsedByRequestedModels`, `MarkModelUsed` and `RenderEntity` in `src/Game/Renderer/streaming.cpp`; `CStreaming::Init2` (`src/Game/Core/FileLoader_overlay.cpp`); `NUM_RW_OBJECT_INSTANCES` (`src/Game/Renderer/Streaming.h`); the setting in `src/Game/Core/UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5719](https://github.com/Almamu/sa_modern/pull/5719) / [#5708](https://github.com/Almamu/sa_modern/issues/5708) ([#5705](https://github.com/Almamu/sa_modern/issues/5705), [#5713](https://github.com/Almamu/sa_modern/issues/5713)).
- **Verified:** in the x86-64 Linux port on an RX 5700 XT (GL ES and Vulkan, offscreen), with smeas1's scratch streaming trace and repeatable kinematic paths (a plane 35 m and 80 m up at 70 m/s, a road drive at 40 m/s, a 15 km flight over the three cities and back over LS at 100 m/s) at 30 and 144 fps, at 50, 128, 256 and 512 MB. Re-requests within 5 s of a model being let go: 305 → 1.5 a minute (plane, 30 fps), 625 → 1.5–3 (144 fps). Forced deletes: 2087 → 0. Blank entities a frame on the tour's return over LS at 30 fps: 11.45 → 0.88. Frame times unchanged; `RemoveLeastUsedModel` takes 15–35 µs a call. Real memory at the tour's peak: RSS about +150 MB and VRAM +270 MB; the i386 port's address space peaked at 926 MB.

  ![BEFORE / AFTER: back over LS at 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5708/5708-strip-tour-30fps.png)
  ![Blank entities on the tour's return over LS](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5708/5708-tour-return-blank.png)
  ![Streaming memory used on the tour](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5708/5708-tour-mem.png)
- **Frame-rate related:** partly (the thrash grew with the frame rate).

### Models are asked for too late when moving fast, and distant buildings off to the side stay blank

- **Symptom:** flying, rocks, trees and props ahead pop in as you come up to them; driving fast, distant buildings off to the side of the road are missing for several seconds.
- **Cause:** `CRenderer::ScanSectorList` asks for an entity's model only once it's on screen in ScanWorld's 300 m sector triangle and within 50 m of its draw range (`SetupMapEntityVisibility`), whatever the speed. In the sky only the priority sectors ask (#5704), so objects off to the side came in at about 100 m. An entity with a draw range over 300 m isn't scanned until it's within 300 m. And `CRenderer::ScanBigBuildingList` asks for a big building's or LOD's model only in a priority sector (within 283 m or 0.7 rad of the camera's heading), so a LOD-less building 400-900 m off to the side stayed blank until the camera turned to it (up to 8 s in a 60 m/s drive).
- **Fix:** `CRenderer::RequestModelsAhead` also scans ScanWorld's sector triangle moved to where the camera will be in `StreamingLookAheadMs` (2000 by default) at its smoothed speed, and asks for the models within their draw range of that place. `ScanBigBuildingList` asks for every big building and LOD on screen. sa.ini's `[Game] StreamingLookAheadMs` (`0` is PC's) and `StreamingBigBuildingsInView` (`0` is PC's), no menu rows.
- **Where:** `CRenderer::RequestModelsAhead`, `CRenderer::ConstructRenderList` and `CRenderer::ScanBigBuildingList` in `src/Game/Core/Renderer.cpp`; the settings in `src/Game/Core/UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5728](https://github.com/Almamu/sa_modern/pull/5728) (draft) / [#5721](https://github.com/Almamu/sa_modern/issues/5721) ([#5705](https://github.com/Almamu/sa_modern/issues/5705)).
- **Verified:** in the x86-64 Linux port on an RX 5700 XT (GL ES, offscreen), with smeas1's scratch streaming trace and a per-entity pass, on main with #5717-#5720: a low flight (35 m, 70 m/s), a high flight (80 m, 120 m/s), a 20-150 m climb and a 60 m/s drive, at 30 and 144 fps. Blank on-screen entities (inside their draw range, no model and no LOD) a frame: 0.08 → 0.01 (low), 1.00 → 0.06 (high), 0.47 → 0.01 (climb), 1.82 → 0.00 (drive) at 30 fps. Pop-ins blank for 100 ms or more: 1.5-22.6 a minute → 0 (except the high flight's first two seconds). A model is first asked for 100-200 m outside its draw range instead of 50 m. Memory used +6 to +28 MB of the 512 MB budget, evictions and re-loads unchanged, the look-ahead scan 20-36 µs a frame.

  ![BEFORE / AFTER: high flight, 80 m up, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5721/5721-strip-high-30fps.png)
  ![BEFORE / AFTER: climb, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5721/5721-strip-climb-30fps.png)
  ![Blank on-screen entities over each path, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5721/5721-blank-30fps.png)
- **Frame-rate related:** no.

### Things pop in in clear air instead of coming out of the fog; the Draw Distance setting stops at 1.8

- **Symptom:** driving or flying, trees, props, rocks and buildings pop into view well inside the fog, with clear air around them. Raising the Draw Distance (PC's slider stops at 1.8) only moves the point out, and at 1.8 most of it is 200-300 m away, where LA's noon fog (100-800 m) hides little.
- **Cause:** an object is drawn from its own range in the `.ide` × the Draw Distance setting (`CRenderer::ms_lodDistScale`). The fog is linear from CTimeCycle's fog start to the far clip and is only whole at the far clip, so any object whose range is shorter appears in plain view. Beyond that:
  - `ScanWorld`'s near sector scan stops at 300 m, so nothing outside the big-building and LOD lists is drawn past 300 m, whatever the setting;
  - a map IPL (blocks of props, trees and buildings) only loads within 200 m (350 m) of its bounds, so a whole block appeared at once 200-450 m away;
  - procedural plants only exist within the plant manager's 100 m.
- **Fix:**
  - **Draw Distance to 4.0.** The setting goes to 4.0 (sa.ini `DrawDistance`; both menus' sliders keep PC's 16 steps to 1.8, then go on in steps of 0.2). The near scan reaches 300 m × the setting / 1.8, never past the far clip.
  - **DrawDistanceToFog.** sa.ini `[Display] DrawDistanceToFog` (`1` by default, `0` is PC's) draws each map entity out until it's 4 pixels on screen less what the fog takes of it, or to the far clip if nearer. A detailed model taking over from its LOD uses 16 pixels. Past that point it could only appear as a speck in the haze. The fog and the far clip stay PC's.
  - **IPLs load further out.** Map IPLs load as much further out as the scans now reach past 300 m, at most 1200 m.
  - **Plants fade in.** With DrawDistanceToFog, procedural plants fade in over 70-90 m instead of popping.
  - **Larger pools.** The pools those fill are larger than PC's: static matrices 16000 (900, a full list was a crash), PtrNode singles 200000 / doubles 20000, buildings 32000, dummies 16000, RW object links 16000, render lists 8000.
  - **No crash when a pool fills.** An IPL that wouldn't fit is skipped and asked for again instead of crashing, with a rate-limited `streaming: the <pool> pool is full ...` line on stderr and a summary at shutdown.
- **Where:**
  - `CRenderer::SetupDrawDistances`, `GetFogDrawDistance`, `SetupMapEntityVisibility`, `SetupEntityVisibility`, `ScanWorld` and `ShouldModelBeStreamed` in `src/Game/Core/Renderer.cpp`;
  - `CIplStore::SetIplsRequired` and `LoadIpl` in `src/Game/Buildings/IplStore.cpp`;
  - `CMenuManager::CheckSliderMovement` and `LodSliderPosition` in `src/Game/FrontEnd/Frontend.cpp`;
  - the pools in `Pools.h`, `Placeable.cpp` and `Streaming.h`;
  - the settings in `UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5735](https://github.com/Almamu/sa_modern/pull/5735) / [#5729](https://github.com/Almamu/sa_modern/issues/5729) ([#5705](https://github.com/Almamu/sa_modern/issues/5705)).
- **Verified:** the x86-64 Linux port on an RX 5700 XT (GL ES and Vulkan, offscreen), with a scratch per-entity trace, and by the user on Vulkan at 2560x1440. Objects popping in from nothing (at least 8 px through the fog) a minute, PC's 1.8 → 4.0 + DrawDistanceToFog, LA at noon: drive 1729 → 33, low flight 1428 → 51, high flight 1565 → 75; in rain 1469 → 30, fog 421 → 7, SF 642 → 0, countryside 433 → 11. LS → SF → LV flight, Vulkan 2560x1440 uncapped: 310 fps at PC 1.8, 244 at 4.0, 213 at 4.0 + DrawDistanceToFog (over LS 255 / 139 / 119). The cost is draw submission for the extra entities, so 4.0 itself is the main cost.

  ![BEFORE / AFTER: flight 80 m up](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5729/5729-strip-high.png)
  ![BEFORE / AFTER: drive](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5729/5729-strip-drive.png)
  ![A building popping in at 1.8, coming out of the fog with DrawDistanceToFog](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5729/5729-emerge.png)
- **Frame-rate related:** no.

### Vehicle windows disappear at some camera angles

- **Symptom:** car windows and the Hydra's canopy vanish now and then, at some angles only, most often in built-up areas at a Draw Distance above 1.8.
- **Cause:**
  - `CVisibilityPlugins::m_alphaEntityList` holds PC's 200 entries: faded entities, draw-last ones and vehicles. A vehicle that gets no place is drawn in `CRenderer::RenderEverythingBarRoads`' loop at its alpha test reference of 140, not `RenderEntity`'s 100.
  - The windows' alpha is under 140, so they're discarded.
  - PC's list filled now and then. With #5729's larger Draw Distance, several hundred entities fade at once and it fills in most views.
- **Fix:** the list holds as many entries as the render lists can give it, plus PC's 200 for the draw-last ones.
- **Where:** `CVisibilityPlugins::Initialise` in `src/Game/RwStuff/VisibilityPlugins.cpp`.
- **PR / issue:** [#5742](https://github.com/Almamu/sa_modern/pull/5742) / [#5741](https://github.com/Almamu/sa_modern/issues/5741).
- **Verified:** the x86-64 Linux port (Vulkan and GL ES), with the camera orbiting a vehicle in Grove Street at 80 positions. Frames with the list full: 65 of 80 at Draw Distance 4 before, 0 after. Frame rate unchanged.

  ![BEFORE / AFTER: Hydra](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5741/hydra-vulkan.png)
  ![BEFORE / AFTER: Infernus](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5741/infernus-vulkan.png)
- **Frame-rate related:** no.

### Fast flights stutter at each map section's edge (LOADCOL reloads every frame)

- **Symptom:** flying faster than about 119 m/s west or south, the game stalls for 7 to 30 frames in a row each time
  it leaves one of the map's sections (IPLs: buildings, props and trees). On a hard disk each stall is 3 to 38 ms, so
  at 144 fps frames jump from 7 ms to about 40 ms. It shows at PC's IPL range: DrawDistanceToFog 0, Draw Distance 1.8
  or below.
- **Cause:**
  - `CIplStore::LoadIpls` kept only the IPLs around a point 80 time steps of the vehicle's speed ahead.
    `Min(40, v * 80)` caps that at 40 m only going east or north.
  - Once that point leaves an IPL while the player is still 190 m inside it, `LoadIpls` drops the IPL, and
    `EnsureIplsAreInMemory` loads it again at once, synchronously, with the LOADCOL message. That repeats every frame
    until the player is out.
- **Fix:** the IPLs at the player's own position are kept as well as those ahead. sa.ini's
  `[Game] StreamingKeepCurrentIpls`: `1` (default), `0` is PC's.
- **Where:** `CIplStore::LoadIpls` in `src/Game/Buildings/IplStore.cpp`; the setting in `UserSettings.cpp` and
  `docs/settings.md`.
- **PR / issue:** [#5753](https://github.com/Almamu/sa_modern/pull/5753) / [#5710](https://github.com/Almamu/sa_modern/issues/5710) ([#5705](https://github.com/Almamu/sa_modern/issues/5705)).
- **Verified:** the x86-64 Linux port (Vulkan offscreen, RX 5700 XT) with a scratch streaming trace, a Hydra at 140 m/s
  on three routes at 15, 30 and 144 fps, from the page cache and a simulated hard disk:
  - before, 44 to 500 synchronous loads a flight, 0.3 to 2.4 s in all; after, none;
  - setting `0` gives PC's loop back;
  - blank entities a frame are unchanged, and the default-settings runs (cars, a boat, the train line, flights at
    70 to 140 m/s) have no loads before or after.

  ![BEFORE / AFTER: frame times at 144 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5710/5710-frametime-144.png)
  ![BEFORE / AFTER: the same stretch, 30 loads in a row gone](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5710/5710-strip-144.png)
  ![Synchronous loads per run, BEFORE / AFTER](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5710/5710-matrix.png)
- **Frame-rate related:** the loop repeats once a frame, so more often at higher frame rates.


### The world pops in more on a hard disk: the disk waits idle between frames

- **Symptom:** with the game on a hard disk (or another slow drive), buildings, trees and props are drawn blank for
  longer than from an SSD: in a measured low flight about 4 entities a frame are blank, 21 in a high flight, and a model
  on screen waits up to about 3 s (p90) to load. From an SSD or the OS's cache, almost none.
- **Cause:**
  - the streaming starts its reads only inside each frame's streaming budget, at most two at a time, so between frames
    the disk sits idle while the list of requested files stays long (the reader was busy only 10–14 % of the time on a
    hard-disk model);
  - PC read nothing before it was asked for.
- **Fix:** the Linux and macOS ports hint the next requested files on the disk to the OS as each batch starts
  (`posix_fadvise(WILLNEED)`, macOS' `F_RDADVISE`), so the disk reads them while it would otherwise wait. The reads
  themselves are PC's. sa.ini's `[Game] StreamingPrefetch`: `8` (default) files ahead, `0` to `64`; `0` is PC's. The
  Windows exes ignore it.
- **Where:** `CStreaming::HintNextFilesOnCd` in `src/Game/Renderer/streaming.cpp`; `CdStreamPrefetch` and its thread in
  `port/linux/platform/cdstream_linux.cpp`; the setting in `UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5762](https://github.com/Almamu/sa_modern/pull/5762) / [#5705](https://github.com/Almamu/sa_modern/issues/5705) (row 9).
- **Verified:** the x86-64 Linux port (Vulkan offscreen, RX 5700 XT) with a scratch streaming trace, the low flight,
  high flight and drive at 30 and 144 fps, on a hard-disk model (a FUSE file system: seeks up to 12.5 ms, 120 MB/s), a
  cold NVMe and the page cache:
  - hard disk, blank entities a frame 3.8 → 1.5 (low flight), 4.8 → 1.7 (drive), 21.3 → 6.2 (high flight); on-screen
    wait p90 2.7–3.1 s → 1.2–1.8 s;
  - cold NVMe 0.6–1.4 → 0.03–0.55; the page cache unchanged;
  - frame times, start-up and LoadScene unchanged; 8 is the knee of a sweep from 0 to 64. mmap of the images and a
    read-ahead buffer pool were measured too and dropped (#5705).

  ![Blank on-screen entities a frame: every variant measured](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5705/5705-io-blank.png)
  ![StreamingPrefetch sweep](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5705/5705-prefetch-sweep.png)
  ![BEFORE / AFTER: hard-disk model, high flight, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5705/5705-prefetch-high-hdd.png)
- **Frame-rate related:** yes, partly: at lower frame rates the disk waits longer between batches.

---

### See-through edges hide what's behind them (a blue outline round a cactus, a car gone behind bushes)
- **Symptom:**
  - in interiors, the soft edges of see-through textures (plants, grilles) show a light blue outline, the screen's
    clear colour, and hide what's behind them: the cactus in OG Loc's studio in Cut Throat Business's last cutscene;
  - outdoors, bushes and trees hide what's behind their leaves' gaps and soft edges: Denise's car behind the bushes
    of Grove Street, and light-blue streaks of sky inside palm trees where fronds hide each other.
  - PC's own exe shows all of these.
- **Cause:**
  - textures with alpha are drawn blending as they go and writing their depth. A partly transparent texel (the soft
    edge of a DXT1 mask, DXT3's and DXT5's own alpha, a mip level's averaged alpha in a bush's gaps) blends with
    whatever the frame has so far, and its depth then hides what's drawn behind it later;
  - a model that isn't "draw last" (the .ide's flags 4 and 8) is drawn in `CRenderer::RenderEverythingBarRoads`'
    loop, before what's behind it. On the main map its alpha test reference is 140; in an interior it's the 2-D
    default's 2, so every soft edge shows (the cactus is `StudioHall_Furn`'s `cactusL`, DXT3, flags 0);
  - draw-last models go in a list sorted by their centres. Grove Street's plants are one model, `hubst3_alpha`, 70 by
    90 m, centred 55 m from Denise's house, so it's drawn before her nearer car, and its leaves (alpha over the list's
    reference of 100) cover where the car goes;
  - within one model the leaf cards are drawn in the mesh's order, so a front card's soft edge hides the cards behind.
- **Fix:** an entity with a translucent material is drawn in two parts:
  - its opaque texels (alpha 255) where PC drew it;
  - the rest after the sorted list (vehicles and draw-last models included), from the farthest to the nearest,
    blending over what's really behind them. With multisampling on Vulkan, OpenGL and Metal this is one draw with
    alpha to coverage, which is right in any order. On Direct3D 9, or without multisampling, it's two blended draws:
    the half-opaque-and-more texels with their depth, then the fainter ones without, both with a strictly-less depth
    test so no texel is blended twice;
  - every texel PC drew is drawn once, in PC's colour;
  - interiors: every such entity. Main map: those within 40 m of the camera. Fading models, and the whole frame while
    a mirror or reflective floor is in view (its reflection is drawn first and shows through the floor), are drawn as
    PC drew them;
  - sa.ini's `[Display] FixAlphaEdges`: `1` (default), `0` is PC's.
- **Where:** `CRenderer::RenderOpaqueTexelsFirst` and `RenderAlphaEdges` in `src/Game/Core/Renderer.cpp`, called
  from its loop and from `CVisibilityPlugins::RenderEntity`; alpha to coverage is the render queue's
  `rqAlphaToCoverage` (RWMBR's Vulkan, GL ES and Metal backends), reached through `render_null.cpp`'s
  `RwD3D9SetRenderState`; the setting in `UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5756](https://github.com/Almamu/sa_modern/pull/5756) / [#5749](https://github.com/Almamu/sa_modern/issues/5749).
- **Later ([#5952](https://github.com/Almamu/sa_modern/pull/5952)):** a near draw-last entity's translucent texels (the polytunnels) were left for the next
  frame's second pass, drawn a frame late with the fog on, through pointers kept over a frame. The draw-last list now
  draws its own straight after.
- **Verified:** fixed headless scenes on the x86-64 Linux port (Vulkan and GL ES, MSAA 4x and none) and PC's D3D9
  driver (the cl 13 non-matching exe with the same change, under wine): the studio's cactus, Denise's house, Grove
  Street's palms and agaves, CJ's house's mirror floor (unchanged). Setting `0` is the build before, pixel for pixel.
  Cost: 1 to 4 entities drawn twice in interiors, 5 to 17 in the street scenes; the frame rate within run-to-run noise
  (Grove Street, Idlewood, SF; RX 5700 XT). With alpha to coverage the edges step in the samples' coverage (4 levels at
  4x) instead of an 8-bit blend: at 1:1 they look like PC's, a little crisper.

  ![BEFORE / AFTER: the studio's cactus, Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-cactus-vulkan.png)
  ![BEFORE / AFTER: PC's D3D9 driver under wine](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-cactus-d3d9.png)
  ![BEFORE / AFTER: Denise's car behind the bushes, Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-denise-vulkan.png)
  ![BEFORE / AFTER: GL ES](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-denise-gles.png)
  ![BEFORE / AFTER: D3D9 under wine](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-denise-d3d9.png)
  ![BEFORE / AFTER / PC: a palm's fronds](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-palm-edges.png)
  ![BEFORE / AFTER / PC: an agave's edges](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-agave-edges.png)
  ![BEFORE / AFTER: CJ's house's mirror floor, unchanged](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5749/5749-cjhouse-mirror.png)
- **Frame-rate related:** no.

### A traffic light's or street lamp's pool of light on the ground is cut along straight edges
- **Symptom:** at night, the coloured pool a traffic light (or a street lamp) casts on the road and pavement sometimes
  covers only some of the ground's triangles: it stops along straight edges, or only one triangle of it is lit, and
  stays like that for as long as the light is in view. Seen in Doherty, SF, by the fire station
  ([#5764](https://github.com/Almamu/sa_modern/issues/5764)); not a renderer matter (Vulkan and GL ES alike), it's
  PC's own code.
- **Cause:** these pools are static shadows (`CShadows::StoreStaticShadow`): their polygons are cut from the ground's
  collision triangles once, into a pool of 360 `CPolyBunch`es shared by all of them, and kept while the light is
  stored every frame under the same ID (the entity's address). If the pool runs out part way, the shadow is kept with
  the polygons it got and, found again by its ID each frame, is never made again (one with no polygon at all is made
  again the next frame). The pool runs short when many are made at once (four poles with a lamp each use about 300
  bunches, and cars' headlight pools share them), or when a light's entity swaps between dummy and object (80 m
  from the player) while its shadow is in view: the new ID's shadow is made while the old one still holds its
  bunches until `UpdateStaticShadows` frees them later in the frame.
- **Fix:**
  - the pool holds 2048 bunches (PC 360) and 96 static shadows (PC 48). A night drive at DrawDistance 4 with
    DrawDistanceToFog needed up to 463 bunches (Doherty's crossings) and 17 shadows; SF downtown 330, LS downtown 176,
    the LV Strip 122. Memory: 213 KB on x86, 229 KB on x64 (PC 37 KB);
  - a static shadow whose polygons still run out part way is given back whole and made again the next frame, as PC
    does for one that got none, so a pool of light is never left cut;
  - a shadow left out for want of bunches or a slot is logged on stderr (the first 8, then a count every 5 s).
- **Where:** `CShadows::StoreStaticShadow`, `GeneratePolysForStaticShadow` and `CastShadowEntityXY` in
  `src/Game/Renderer/Shadows.cpp`.
- **PR / issue:** [#5768](https://github.com/Almamu/sa_modern/pull/5768) / [#5764](https://github.com/Almamu/sa_modern/issues/5764).
- **Verified:** on PC's code: PC's D3D9 exe built from the matching source (these functions are compiled from
  `src/` there, the 1.0 exe's bytes) with a log, under wine: a green pool got 27 of 43 polygons and stayed cut for
  72 frames, and with no swap a lamp's pool got 3 polygons and kept them for 8 s. On the x86-64 Linux port, Vulkan
  and GL ES, with the same log: before, short builds of 1 to 28 of 41 polygons stayed; after, each was made again a
  frame later with all 41.

  ![PC D3D9 (matching code): whole, cut, made again](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5764/pc-d3d9-cut.jpg)
  ![BEFORE / AFTER: the Doherty traffic light's pool, Vulkan and GL ES, with PC's D3D9](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5764/before-after.jpg)
  ![BEFORE / AFTER: the whole frame, Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5764/full-before-after.jpg)
  ![BEFORE / AFTER: PC's 360 bunches against 2048 above Doherty's crossings](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5764/pool-size-before-after.jpg)
- **Frame-rate related:** no.

### A lamp's pool of light shows through the ground onto a road below it (the Queens tunnel)
- **Symptom:** at night, in San Fierro's Queens tunnel (the road under the park, climbing to King's), pale patches
  with sharp straight edges lie on the road and pavement with no lamp in sight
  ([#5788](https://github.com/Almamu/sa_modern/issues/5788)). They are the pools of light from the park's lamps
  16 m above, coming through the ground. PC's D3D9 code shows them too.
- **Cause:** a light's pool on the ground (a 2dfx lamp's or a traffic light's: a static shadow of `SHAD_TYPE_ADDITIVE`)
  is cut from every collision triangle in its 16 m square between the light's height and 15 m below it
  (`CShadows::CastShadowEntityXY`). Nothing tests whether the light can see the triangle, so the pool lands on any
  surface in that range, including one under a roof or under the ground of a level above.
- **Fix:** when a light pool is made, each of its polygons is tested with a line of sight from the polygon to the
  light (buildings only, see-through surfaces ignored). The polygon is dropped when the line hits something more than
  2 m above it that is also more than 1 m from the light (a hit that close is the light's own fitting). Lower
  obstacles such as a kerb or a table don't count, so pools on open ground and indoors are drawn as before. Dark
  shadows and per-frame shadows are unchanged.
- **Where:** `src/Game/Renderer/Shadows.cpp`, `RemoveLightPoolPolysOutOfSight`, called from `StoreStaticShadow`.
- **PR / issue:** [#5800](https://github.com/Almamu/sa_modern/pull/5800) / [#5788](https://github.com/Almamu/sa_modern/issues/5788).
- **Verified:** on the x86-64 Linux port (Vulkan) with a log of the static shadows' polygons. Before, the two park
  lamps' pools reached z 18.4 and 14.3 (the tunnel's road). After, they reach only z 27.6 and 22.6 (the park). At
  the King's crossing (ten pools) and in CJ's house, every pool has the same polygons before and after. PC's code
  (the non-matching exe, D3D9, under wine) shows the same patch. Builds: Linux x86-64, macOS arm64.
- **Not this:** the big pale V and the darker band across the open trench's road, and the bands on its wall, are
  the park objects' stencil shadows through the ground. They're fixed separately in the next entry (#5804). This
  entry first called them the road model's own colours, which was wrong: the stencil shadows weren't switched off
  in that test.

  ![BEFORE / AFTER / difference: the tunnel's road](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/queens-tunnel-before-after.jpg)
  ![PC's D3D9 under wine: the same patch](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/pc-wine-queens-tunnel.jpg)
  ![BEFORE / AFTER: the King's crossing, unchanged](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/kings-crossing-before-after.jpg)

  Video (BEFORE on top, AFTER below): [queens-tunnel-before-after.mp4](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/queens-tunnel-before-after.mp4)
- **Frame-rate related:** no.

### Things pop in at the fog's edge when moving fast

- **Symptom:** with DrawDistanceToFog (#5729), trees, props and buildings start to draw hidden in the fog, but when
  flying or driving fast they still pop in at its edge as faint specks or silhouettes. Street lamps and traffic lights
  pop in at about 100 m. (That last part was wrong, see below.)
- **Cause:**
  - A map entity fades in by distance only, over PC's fixed 20 m (`LOD_FADE_LENGTH`) before the range it's drawn to.
    At 80 m/s that's a quarter of a second, and far out a 20 m band is nothing.
  - The pixel threshold #5729 drew from (4 px through the fog) left distant things as distinct silhouettes.
- **Fix:** three sa.ini `[Display]` settings, on by default:
  - `FogFadeInMs` (500): a map entity fades in over half a second of the game clock the first time it's drawn after
    it was out of its range or its model wasn't loaded, and so does a genuinely new object or building (an IPL
    loading late, what a script makes). It goes through PC's model-alpha fade path.
    - **#5794:** an object made from a map dummy (traffic lights, street lamps, bins, benches) as the player comes
      within reach, and the dummy made back from it, take the other's fade-in state (`CRenderer::TakeEntityFadeIn`,
      from `CPopulation::ConvertToRealObject` and `ConvertToDummyObject`). The dummy pool has fade-in state too.
      In #5784 the new object faded in from nothing while the dummy drawn there went away, so traffic lights vanished,
      then faded back in (the user's report). The pop probe had counted those swaps as "lamps popping in at 100 m":
      it follows each entity, so a swap looked like an appearance.
    - What was in range already doesn't fade in: a camera turn, something revealed from behind a building, or a cut
      (a camera jump of more than 25 m, also for a second after it).
    - A detailed model fading in keeps its LOD drawn, opaque, behind it.
  - `FogFadePercent` (10): with DrawDistanceToFog, the distance fade covers 10% of the draw range instead of 20 m, and
    still ends where the entity stops being drawn.
  - `FogDrawPixels` (3): with DrawDistanceToFog, things start to draw at 3 px through the fog instead of 4, deeper in
    it.
- **Where:** `CRenderer::GetFogDrawDistance`, `GetMapEntityFadeLength`, `UpdateEntityFadeIn`, `MarkEntityOutOfRange`,
  `IsMapEntityOpaque`, `SetupMapEntityVisibility`, `SetupBigBuildingVisibility` and `ProcessLodRenderLists` in
  `src/Game/Core/Renderer.cpp`; `CVisibilityPlugins::CalculateFadingAtomicAlpha` in
  `src/Game/RwStuff/VisibilityPlugins.cpp`; the settings in `UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5784](https://github.com/Almamu/sa_modern/pull/5784) / [#5782](https://github.com/Almamu/sa_modern/issues/5782); the swap fix [#5795](https://github.com/Almamu/sa_modern/pull/5795) / [#5794](https://github.com/Almamu/sa_modern/issues/5794).
- **Verified:** the x86-64 Linux port on an RX 5700 XT, Vulkan and GL ES, 2560x1440, MSAA 4x + FXAA, Draw Distance 4,
  headless.
  - **Frame time**, LS flight, 4 min, uncapped: main 98.7 fps (Vulkan, mean of 3 runs) against 98.4 fps with the
    defaults. GL ES: 116.1 against 103.5, with GL ES's runs noisier. 2 px would cost about 7 fps more on Vulkan;
    drawing everything to the far clip, about 23.
  - **Pops** (a scratch probe: things first drawn at more than 8 px away from the screen's edges, 2 min at 80 m/s):
    flight 622 → 356, drive 641 → 432. What's left is things revealed from behind buildings and camera turns.

  Videos: [fast flight, noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5782/fly-noon.mp4) · [fast flight, dusk](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5782/fly-dusk.mp4) · [fast drive, noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5782/drive-noon.mp4) · [fast drive, dusk](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5782/drive-dusk.mp4)

  ![BEFORE / AFTER: trees at the fog's edge, 2x crop](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5782/fog-edge-closeup.png)
  - **#5794's swaps**, on an LS drive at 20 m/s for 45 s: #5784 had 150 dummy → object swaps in view, each drawn the
    very next frame at alpha 0. The fix has the same 150, each the next frame and whole. No swap leaves a frame with
    neither entity drawn, and `FogFadeInMs=1` gives the same.

  #5794 (BEFORE is #5784, on top): [junctions with traffic lights, empty streets](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5794/swap-junction.mp4) · [the fog's edge still fades](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5794/swap-fogedge.mp4)

  ![BEFORE / AFTER: traffic lights at a junction](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5794/swap-strip.png)
- **Frame-rate related:** yes. The fade-in is timed on the game clock, so it takes the same time at any frame rate.

### Distant buildings are cut off with a straight edge at the far clip

- **Symptom:** from the Doherty garage, downtown SF's towers at the far clip are sliced: a tower becomes a thin
  sliver, and blocks lose their far halves. The sky shows through a straight-edged gap that moves as the camera turns.
  It's most visible at night and dusk, when the fog's colour stands out against the sky.
- **Cause:** the scene's camera stops at the time cycle's far clip, and the linear fog ends at the same far plane
  (RenderWare's D3D9 driver takes the fog's end from the camera's far plane), so the fog is whole there. Big buildings
  and LODs are drawn while their centre is within the far clip plus their radius, so their far part is clipped. PC
  has it too; #5729's DrawDistanceToFog brings more things out to the far clip.
- **Fix:** sa.ini `[Display] DrawBeyondFarClip` (`1` by default, `0` is PC's).
  - While the scene is drawn, the camera reaches 10 m past the farthest map entity drawn (not counting what's under
    the water), at most 700 m past the far clip. The projection is rebuilt for it, so the whole scene has one far
    plane.
  - The fog stays whole at PC's far clip: every renderer's linear fog takes its end from `_rwFogEndOverride`. What
    crossed the far clip is drawn whole, in the fog's colour.
  - Nothing more is drawn, and the effects and the 2D keep PC's far plane and fog.
  - Only what rises above the camera's eye level takes the far plane past the far clip ([#5815](https://github.com/Almamu/sa_modern/pull/5815) / [#5814](https://github.com/Almamu/sa_modern/issues/5814)).
    The gap is in something seen against the sky. From a San Francisco roof at 235 m at dawn, the far clip was 768 m,
    but PC's height LOD scale draws big LODs out to 1300 m, and PC's far plane hid them. Drawn whole, the far shore's
    LOD tiles and the seabed showed as flat, fog-coloured blocks with the map's straight edges, over the water and the
    pink horizon. Seen from above, the far clip now cuts the ground in one line, as on PC.
  - Two things drawn without the scene's fog ended at the far clip in a straight line (#5814): the water's dawn mist
    (`CWaterLevel::RenderWaterFog`), now faded by the scene's fog at each 64 m cell corner, and the low clouds
    (`CClouds::Render`, 40-100 m up), which from above them lay below the horizon and showed only past the far clip.
    They now fade out as the camera rises above them. The sun's reflection on the water (`CCoronas::RenderSunReflection`,
    1.5 km of light added with the fog off) now goes into the fog at each vertex's depth too. Past the far clip, from up
    high, there's only the fog's colour.
- **Where:** `BeginFarClipBeyondFog` and `EndFarClipBeyondFog` in `src/Game/Core/Main.cpp`; `CRenderer::NoteFarthestDrawn`
  in `src/Game/Core/Renderer.cpp`; `CWaterLevel::RenderWaterFog`, `CClouds::Render` and `CCoronas::RenderSunReflection` (#5814); `rwD3D9RenderStateFogType` in `src/RenderWare/driver/d3d9/d3d9rendst.c`; RWMBR's
  `barstate.cpp`.
- **PR / issue:** [#5796](https://github.com/Almamu/sa_modern/pull/5796) / [#5781](https://github.com/Almamu/sa_modern/issues/5781); the blocks from high up, [#5815](https://github.com/Almamu/sa_modern/pull/5815) / [#5814](https://github.com/Almamu/sa_modern/issues/5814).
- **Verified:** the x86-64 Linux port, Vulkan and GL ES, 2560x1440, headless.
  - In every hour, weather, Draw Distance and DrawDistanceToFog tried, the fog's start and end the driver sets are the
    time cycle's fog start and far clip, as PC's timecyc.dat gives them.
  - With #5780's night-window fix merged, the night windows are unchanged.
  - Frame time on the LS flight (Vulkan, 2560x1440, uncapped): 226.8 fps with DrawBeyondFarClip off and 222.4 on; GL ES 235.5 and 232.5 (the means of 2 runs each, within the runs' noise).

  ![BEFORE / AFTER: Doherty garage, night](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5781/doherty-night.png)
  ![BEFORE / AFTER: Doherty garage, dusk](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5781/doherty-dusk.png)

  Videos: [night](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5781/fc-night.mp4) · [dusk](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5781/fc-dusk.mp4) · [noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5781/fc-noon.mp4)

  The blocks from high up (#5814), from the user's roof at 06:33:

  ![BEFORE / AFTER: SF roof at dawn](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5814/roof-dawn.jpg)
  ![BEFORE / AFTER: SF roof at dawn, zoomed](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5814/roof-dawn-zoom.jpg)
  ![BEFORE / AFTER: SF roof at night, weather blend](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5814/night-blend.jpg)
  ![BEFORE / AFTER: the sun's reflection](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5814/sun-reflection.jpg)

  Video: [the camera climbing to the roof](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5814/climb.mp4)
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)

---

[← Back to Fixes](Fixes)

### Street lights and traffic lights pop in close by at night

- **Symptom:** at Draw Distance 4.0 (#5729), street lamps' and traffic lights' coronas come on only a short way ahead
  of the camera, along streets drawn far further out (#5777).
- **Cause:**
  - The corona pool (`MAX_NUM_CORONAS`, PC's 64) was full the whole time at night. Buildings have night lights of
    their own with an 800-900 m far clip, and each takes a slot as soon as its building is drawn. At 4.0 far more
    buildings are drawn: on an SF downtown night drive all 64 slots were taken for 3 minutes, and 4,600-5,000
    registrations a second found none. A lamp near the camera lit only when a far light let its slot go. PC had it
    too, much less often: about 180 a second at 1.8.
  - The lights' own ranges never took the Draw Distance setting (PC's too): street lamps' coronas 100 m, traffic
    lights' 50 m, their pools of light on the ground 40 m. PC's vehicle lights and the traffic lights' lit lenses
    already scaled with it.
- **Fix:**
  - 512 coronas (most seen at once: 227 SF downtown, 234 the LV Strip) and 64 point lights (most seen: 26).
  - Above PC's 1.8 the map's lights' ranges scale with the setting over 1.8, 2.22 at 4.0: the 2d effect lights'
    coronas and pools of light, the traffic lights' pools and walk signs, the sun glare, the corona reflections and
    the point lights' reach. At 1.8 and below they're PC's.
  - The traffic lights' coronas reach as far as the street lamps': lamppost2's far light, the light drawn most at
    night (a quarter of all on LS and SF drives), 300 m times that scale (667 m at 4.0, where PC's 50 m scaled gave
    111), ramping up from PC's 50 m between Draw Distance 1.8 and 2.7. Their lit lenses already reached 240 m. The
    lit lenses' and walk signs' pools go from 32 to 128.
  - A corona drawn past PC's range dims with the time cycle's fog.
  - Traffic lights go further still (the user: "they could draw a bit further", and the red glow on the road showed
    only under the near lights): their coronas reach the time cycle's far clip where that's beyond the street lamps'
    667 m, up to 1000 m at 4.0, fading into the fog. A traffic light past its pole's draw range shows its lights alone
    (corona, lens and pool) instead of going out with the pole. Its pool of light on the road reaches 0.8 of the
    corona's range (PC's 40 of 50 m) instead of 89 m, dimmed by the fog, as the static shadows are drawn without it.
- **Where:** `CRenderer::GetLightRangeScale`, `GetFogVisibility` and `AddLightOnlyEntity` in `src/Game/Core/Renderer.cpp`;
  `CTrafficLights::GetCoronaRange` in `src/Game/Control/trafficlights.cpp`;
  `CEntity::ProcessLightsForEntity`, `CCoronas::Render`, `RenderReflections` and `MAX_NUM_CORONAS` in
  `src/Game/Renderer/Coronas.cpp`/`.h`; `CTrafficLights::DisplayActualLight` in `src/Game/Control/trafficlights.cpp`;
  `CPointLights::AddLight` and `NUM_POINTLIGHTS` in `src/Game/Renderer/PointLights.cpp`/`pointlights.h`.
- **PR / issue:** [#5799](https://github.com/Almamu/sa_modern/pull/5799) / [#5777](https://github.com/Almamu/sa_modern/issues/5777).
- **Verified:** the x86-64 Linux port on an RX 5700 XT, 2560x1440, MSAA 4x + FXAA, Draw Distance 4, DrawDistanceToFog
  on, headless. SF downtown night drive, 3 minutes uncapped: Vulkan main 238 and 258 fps against 254 and 253 with the
  fix (within the noise); GLES2 298 against 289.

  Video (BEFORE is main, on top): [SF night drive](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-sf-night-drive.mp4)

  On the same drive the farthest traffic-light corona drawn was 100 m (p90) to 108 m (p99) before the traffic lights took the
  street lamps' range, and 211 m (p90) to 220 m with the first change (222 m); the range is 667 m now. Video: [traffic lights, 111 m on top against 222 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic-drive.mp4)

  ![BEFORE / AFTER: traffic lights at 111 m against 222 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic-range.png)

  Traffic lights out to the far clip and their pools (BEFORE is 667 m with 89 m pools, on top), an LS night drive at
  23:00 with an 800 m far clip: the farthest traffic corona went from 615 m (p90) to 696 m, the farthest pool of light
  from 82 m to 499 m. Video: [16 s of the drive](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic-far-drive.mp4)

  ![BEFORE / AFTER: traffic lights and their pools down an LS street](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic-far.jpg)
  ![BEFORE / AFTER: traffic lights and their pools, a second view](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic-far-2.jpg)

  ![BEFORE / AFTER: street lamps down an SF avenue](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-lamps.png)
  ![BEFORE / AFTER: traffic lights ahead](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/lights-traffic.png)
- **Frame-rate related:** no.

### Shadows of things in a park fall through the ground onto the road of the tunnel under it
- **Symptom:** in San Fierro's Queens tunnel, under the park, and in the trench beyond it, dark bands lie on the left
  wall, thin lines run across the road, and a big pale V shows at the tunnel's start, all with nothing above them
  ([#5788](https://github.com/Almamu/sa_modern/issues/5788)). They come and go as the camera moves, and are there by
  day and by night. They show with VisualFXQuality medium or better, which turns on PC's stencil shadows.
- **Cause:** a building's or object's stencil shadow volume is its shadow mesh pushed 60 times the light vector away
  from it (the light vector is (2 × the shadow's front, -1.5)), so the volume is about 150 m long and reaches 90 m
  down. A stencil shadow darkens everything inside its volume, and nothing between is tested. The fences, telegraph
  pole, lamp post and oaks of the park (z 34-38) therefore shade the tunnel's walls and road 16 m below them.
- **Fix:** each point of a building's volume is pushed only until it is 2 m below the object's floor, never further
  than PC pushed it. The floor is the lowest point of its shadow mesh, or the ground under the mesh's middle if
  that is lower, so wires and signs still shade the street under them. A shadow on the ground the object stands over
  is drawn as before. A shadow running down a slope more than 2 m below the object is cut there, and a rooftop
  object's shadow stays on its roof. Vehicles' volumes are unchanged.
- **Where:** `src/Game/Renderer/StencilShadows.cpp`, `ExtrudeBuildingShadowPoint` and the building volume builder.
- **PR / issue:** [#5804](https://github.com/Almamu/sa_modern/pull/5804) / [#5788](https://github.com/Almamu/sa_modern/issues/5788).
- **Verified:**
  - on the x86-64 Linux port (Vulkan) with the user's settings, at 00:00, 19:00 and 12:00: with the fix, the tunnel
    looks the same as with the stencil shadows switched off, and the King's crossing at noon is unchanged;
  - PC's code (the non-matching exe, D3D9, under wine) shows the same shadows;
  - the same happens at DrawDistance 1.8 with DrawDistanceToFog 0;
  - builds: Linux x86-64, macOS arm64.

  ![BEFORE / AFTER: the 10 s frame of #5800's video](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/tunnel-10s-before-after.jpg)
  ![BEFORE / AFTER: the tunnel's start](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/tunnel-start-before-after.jpg)
  ![BEFORE / AFTER: 12:00](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/tunnel-10s-noon-before-after.jpg)
  ![PC's D3D9 under wine](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/pc-wine-10s.jpg)
  ![BEFORE / AFTER: King's crossing, unchanged](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/kings-noon-before-after.jpg)

  Video (BEFORE on top, AFTER below): [queens-tunnel-stencil-before-after.mp4](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/queens-tunnel-stencil-before-after.mp4)
- **Follow-up:** [#5805](https://github.com/Almamu/sa_modern/pull/5805).
  - **Closed volumes, a bug of PC's own.** PC took the far cap from the shadow mesh's triangles facing the light,
    with sides only along the outline of the others. A mesh that isn't closed (trees, lamp posts, fences) left the far
    cap's open edges without sides. The stencil count then leaked onto whatever lay near the volume's end: hard-edged
    dark patches (one on the tunnel's parapet at night), and pale cut-outs where two shadows meet (#5804's pale V). The
    far cap is now the near cap's own triangles pushed away, which closes every volume. (A closed volume for every
    triangle was tried too; it cost a third of the frame rate.)
  - **Each point ends just past the first surface along its own line, and never short of #5804's floor.** A second
    line measures where the line leaves what it hit, and the point ends halfway there (1.5 m at most), so it can't
    reach through a thin parapet, roof or slab. Overhead cables keep their shadows on the street: their meshes have
    points only at the poles, so the floor carries their volume to the ground under the whole span. At most 128 lines
    are cast a frame, cached per object.
  - **Not stencil shadows:** the patches next to CJ in the user's night views are his own real-time shadow from the
    street lamps (PC's look).

  ![BEFORE / AFTER #5805: the tunnel's parapet at 01:48](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/closed-spot2-parapet-before-after.jpg)
  ![BEFORE / AFTER #5805: stencil on minus off, x12](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/closed-spot2-stencil-difference.jpg)
  ![BEFORE / AFTER #5805: Grove Street's cables at noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/cables-grove-noon-before-after.jpg)
  ![BEFORE / AFTER #5805: the tunnel](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/rays-tunnel-before-after.jpg)
  ![BEFORE / AFTER #5805: King's crossing](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5788/rays-kings-before-after.jpg)
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)

### Street lamps can't be seen from the air at night

- **Symptom:** flying a plane over a city at night at Draw Distance 4, the street lamps' lights below are gone unless
  the plane is close to the ground, while the traffic lights still show (#5832).
- **Cause:** #5777 gave the traffic lights' coronas 667-1000 m at Draw Distance 4 and their pools of light 0.8 of
  that. A street lamp kept its own ranges:
  - its corona: its far clip times the Draw Distance scale, 222 m for most lamps (a 100 m far clip). A corona is full
    only out to half its range along the camera's depth, so from 150-300 m up the lamps below were dim or gone;
  - its pool of light on the ground: 40 m times the scale, 89 m.
- **Fix:** above PC's Draw Distance 1.8, a light with a shadow size (the street lamps and floodlights) gets:
  - a corona that reaches at least as far as a traffic light's;
  - a pool that reaches as far as a traffic light's pool, dimmed by the fog.
  - Room for them: 1024 coronas (512), 512 static shadows (96) and 16,384 shadow polygon bunches (2,048). The most
    seen at once were 593, 292 and 5,743. At 1.8 and below it's PC's.
- **Where:** `CEntity::ProcessLightsForEntity` and `MAX_NUM_CORONAS` in `src/Game/Renderer/Coronas.cpp`/`.h`;
  `MAX_STATIC_SHADOWS` and `MAX_POLYBUNCHES` in `src/Game/Renderer/Shadows.h`.
- **PR / issue:** [#5845](https://github.com/Almamu/sa_modern/pull/5845) / [#5832](https://github.com/Almamu/sa_modern/issues/5832).
- **Verified:** how it was checked:
  - Setup: the x86-64 Linux port on an RX 5700 XT, 2560x1440, Vulkan, Draw Distance 4, DrawDistanceToFog on,
    headless. Night views from 150-300 m over LS, SF and LV, with the player held in the sky as a plane's pilot.
  - Frame time: flights at 40 m/s showed no measurable cost over LS and SF. Over the LV Strip, the densest view, it
    was about +1 ms, 0.4-0.6 ms of it CPU (registering and drawing the extra lights).

  Video (BEFORE on top): [LV Strip flight at 220 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5832/lamps-air-lv-flight.mp4)

  ![BEFORE / AFTER: LV Strip from 200 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5832/lamps-air-lvs.jpg)
  ![BEFORE / AFTER: LS from 300 m, 1:1 crop](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5832/lamps-air-ls3-crop.jpg)
  ![BEFORE / AFTER: LS downtown from 180 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5832/lamps-air-lsd.jpg)

---

[← Back to Fixes](Fixes)

### The grass ends close by at a high Draw Distance

- **Symptom:** at Draw Distance 4.0 (#5729), the grass ends 60-80 m from the camera, leaving bare ground beyond it
  on hills drawn far further out, so it looks like it pops in close by (#5777's follow-up, Ocean Flats).
- **Cause:** PC's plant manager made the grass only on ground within `PLANTMGR_LOCTRI_RANGE` (100 m), and drew it to
  `GRASS_FAR_ALPHA_DIST` (60 m), fading out over 20 m past that, whatever the Draw Distance.
- **Fix:**
  - Above PC's 1.8, those three ranges scale with the setting over 1.8, 2.2 at 4.0. The grass now fades out between
    133 and 178 m, and is made out to 222 m. At 1.8 and below they're PC's.
  - Past PC's 60 m a triangle's plants thin out as the square of the distance, since each plant is one draw.
  - The procedural objects (bushes, rocks) stay PC's: made within 100 m only.
  - The grass triangles' pool goes from 256 to 1024.
  - sa.ini `[Display] GrassDistance` is on by default; `0` keeps PC's ranges.
- **Where:** `CPlantMgr::GetRangeScale`, `_ProcessEntryCollisionDataSections_AddLocTris` and `_RemoveLocTris` in
  `src/Game/Pipes/PC_PlantsMgr.cpp`; `CGrassRenderer::DrawTriPlants` in `src/Game/Pipes/PC_GrassRenderer.cpp`; the
  setting in `UserSettings.cpp` and `docs/settings.md`.
- **PR / issue:** [#5801](https://github.com/Almamu/sa_modern/pull/5801) / [#5777](https://github.com/Almamu/sa_modern/issues/5777).
- **Verified:** the x86-64 Linux port on an RX 5700 XT, 2560x1440, MSAA 4x + FXAA, Draw Distance 4, DrawDistanceToFog
  on, headless. Countryside drive, 3 minutes uncapped: Vulkan 158.4 → 153.5 fps, GLES2 210.8 → 193.6 (means of two
  runs). Without the thinning it cost about a quarter of the frame rate.

  Video (BEFORE is main, on top): [a drive along Ocean Flats' grass](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/grass-oceanflats-drive.mp4)

  ![BEFORE / AFTER: Ocean Flats' grass strip](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5777/grass-oceanflats.png)
- **Frame-rate related:** no.

### Cars and people end 160 m and 50 m away whatever the Draw Distance (two settings)

- **Symptom:** at a high Draw Distance (4.0 since #5729) the city is drawn a kilometre out, but the traffic ends
  160-212 m away and the people on the pavements about 50-100 m away: the far streets are empty. (#5824, the user's
  request: "car spawn distance" and "npc spawn distance".)
- **Cause:** PC makes its random cars 160 m away on screen (38 m off screen), removes them past 170 m (45 m off screen)
  and draws them to 212 m; it makes peds 42.5-50.5 m away on screen and removes them past 54.5-65 m. None of these
  follow the Draw Distance setting (only the zoom's `GenerationDistMultiplier` and, for peds, the player's car's
  speed), and the counts (12 cars, 25 peds, the zone's popcycle counts) are for that ring.
- **Fix (two settings, PC's by default):** Display > Graphics' first row now opens a **Draw Distance** page (both menu
  styles) with PC's Draw Distance slider and two new rows, **Car Spawn Distance** and **Pedestrian Spawn Distance**,
  100% to 300% (sa.ini `[Display] CarSpawnDistance`, `PedSpawnDistance`, 1.00 to 3.00):
  - every creation and removal distance of the kind moves out together (cars: also the road walk that finds the places,
    the parked cars' range, the paths loaded round the player; both: the distance they're drawn to), so they still fade
    in and out at the edge instead of popping;
  - the counts go up with the scale squared, so the streets are as busy per area as on PC, to 70 cars and 110 peds
    (from about 190% the outer ring is sparser: the vehicle and ped pools stay PC's, as the saves hold their handles;
    the task and event pools, not saved, are 1500 and 600);
    the cars' drivers and passengers, which PC counts as peds, are kept apart so more cars don't empty the pavements;
  - only as far as what's drawn (the far clip; in fog it stays PC's), within PC's pool sizes; a far car with no map
    collision under it keeps PC's removal range.
- **Where:** `CCarCtrl::GetCarSpawnDistScale` and `ScaleCarCount` (`GenerateCarCreationCoors2`, `GenerateOneRandomCar`,
  `PossiblyRemoveVehicle`) in `src/Game/Control/carctrl.cpp`; `CPopulation::PedCreationDistMultiplier`,
  `GetPedSpawnDistScale` and `ScalePedCount` in `src/Game/Peds/Population.cpp`, `CPopCycle::UpdatePercentages`;
  `CVisibilityPlugins::SetRenderWareCamera`; `CCarGenerator::CheckIfWithinRangeOfAnyPlayers`;
  `CPathFind::UpdateStreaming`; the page in `Menus.cpp`, `Frontend.cpp`, `Frontend_PC.cpp`, `Frontend_PS2.cpp`; the
  texts in sa_data_files#22.
- **PR / issue:** [#5828](https://github.com/Almamu/sa_modern/pull/5828) / [#5824](https://github.com/Almamu/sa_modern/issues/5824).
- **Verified:** the x86-64 Linux port on an RX 5700 XT, Vulkan, 1280x720, Draw Distance 4, a scene hook with a fixed
  camera. Downtown Los Santos, 100% → 150% → 200%: 241 → 202 → 177 fps, 10 → 19 → 28 cars on the roads, 32 → 44 →
  61 peds, the farthest car drawn 133 → 251 → 294 m; a car drawn past PC's 212 m in 0 of 20 seconds at 100%, 20 of 20
  at 200%; at 300% cars drawn past 340 m too (454 m downtown); no car started or stopped being drawn opaque in view.
  Grove Street at 300%: 135 → 108 fps, 33 cars, 69 peds, 460 tasks (PC's pool held 500).

  Videos (BEFORE, 100%, on top): [downtown Los Santos](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-DTH.mp4),
  [the LS freeway from above](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-HWYH.mp4) (200%);
  300%: [downtown](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-DTH-300.mp4), [the freeway](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-HWYH-300.mp4)

  ![BEFORE / AFTER: downtown](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-downtown.png)
  ![BEFORE / AFTER: the menu](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-menu.png)
  ![BEFORE / AFTER: Grass Distance 100%, 200%, 300%](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5824/5824-grass.png)
- **Also on the page (2026-12-24):** Draw Into Fog (moved from Graphics) and **Grass Distance**: sa.ini's `GrassDistance`
  is a multiplier on #5777's ranges, `0` PC's (Off), `1.00` #5777's, to `3.00`; the ground triangles go to 500 m at most
  and never past the far clip (the collision cache follows them; 120 cached entities, 4096 triangles). At Draw Distance
  1.2 on Blueberry Acres' farmland, 1920x1080: 100% 319 fps, 200% 245, 300% 216. The vehicle and ped pools stay PC's
  (the user's choice): saves store pool handles and scripts adopt ambient cars and peds.
- **Frame-rate related:** no.

### The water turns almost white from above at dawn in San Fierro

- **Symptom:** climbing over San Fierro's bay at dawn (the user, on the jet pack over the Doherty safehouse), the
  water below turns almost white. It happens "sometimes": only from about 05:00 to 07:00, in SUNNY_SF, CLOUDY_SF,
  RAINY_SF and FOGGY_SF.
- **Cause:** PC's dawn mist on the water, `CWaterLevel::RenderWaterFog`. The time cycle's water-fog column scales up
  to 26 white sheets of alpha 5, stacked over 12 m above the water and drawn unfogged. Each is flat, so from above
  every line of sight down to the water crosses all of them, as many as at the horizon. That's about 40% white
  before the colour filter, which pushes it close to full white.
- **Fix:** above the fog's top, each water area's layers thin out with height, down to none 100 m higher
  (`WATER_FOG_THIN_HEIGHT`). The last layer drawn takes the fraction left in its alpha, so it fades smoothly while
  climbing. With the camera in the fog or below its top, PC's layers are drawn unchanged.
- **Where:** `CWaterLevel::RenderWaterFog` in `src/Game/Vehicles/WaterLevel.cpp`.
- **PR / issue:** [#5813](https://github.com/Almamu/sa_modern/pull/5813) (draft) / [#5811](https://github.com/Almamu/sa_modern/issues/5811).
- **Verified:** the x86-64 Linux port, Vulkan on an RX 5700 XT, headless, with the user's settings (MSAA 4x, FXAA,
  Draw Distance 4, DrawDistanceToFog on) at 1280x720. Tested at 06:00 SUNNY_SF over the Doherty safehouse, at 40,
  80, 150 and 300 m and climbing from 30 to 280 m. Skipping `RenderWaterFog` in the same frame gave the bay back its
  normal colour. Not run on PC itself; it's PC's code, unchanged until this fix.

  Video (BEFORE is main, on top): [climbing over the bay at dawn](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5811/climb-bay.mp4)

  ![BEFORE / AFTER: the bay from 150 m at dawn](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5811/bay-150m.jpg)
- **Frame-rate related:** no.

### The frame rate drops heavily flying into the white clouds high up

- **Symptom:** flying above 220 m, where PC's volumetric clouds (the white, puffy ones) appear, the frame rate drops
  heavily on getting close to them or flying through them. At 2560x1440 with 4x antialiasing and Smooth Gradients
  on Vulkan, an RX 5700 XT went from about 400 fps to about 25-30.
- **Cause:** `CClouds::VolumetricCloudsRender`. `VolumetricClouds_Create` fills all 180 slots at once, in a box
  some 400 m across about 800 m ahead, and a slot frees only once its cloud is 600 m behind, so the clouds come in
  banks. Each is three crossed quads up to 500 m across, blended into every pixel they cover. Inside a bank they
  covered the screen 80-115 times over, for a screen they'd already made white.
- **Fix:** each quad's share of the screen is measured first. While the sum is over 16 screens
  (`VOLUMETRIC_CLOUD_MOST_SCREENS`), the quads largest on screen fade out down to it. A fixed share of the faded
  ones, picked by rank, is drawn stronger to make up for the rest, at most 8 screens more
  (`VOLUMETRIC_CLOUD_THIN_SCREENS`), so the bank stays white and textured. Quads with no alpha left aren't drawn.
  Below 16 screens nothing changes.
- **Where:** `CClouds::VolumetricCloudsRender`, `VolumetricCloudQuadScreenShare` and `VolumetricCloudsShareLimit` in
  `src/Game/Renderer/clouds.cpp`; the numbers in `clouds.h`.
- **PR / issue:** [#5825](https://github.com/Almamu/sa_modern/pull/5825) (draft) / [#5821](https://github.com/Almamu/sa_modern/issues/5821).
- **Verified:** the x86-64 Linux port on an RX 5700 XT, headless, with the user's settings (2560x1440, MSAA 4x, FXAA,
  Smooth Gradients, Draw Distance 4), flying at 40 m/s. Worst one-second median frame time, main → fix: Vulkan
  40.5 → 11.5 ms (300 m, CLOUDY_LA), 33.9 → 11.4 ms (400 m, CLOUDY_SF, midnight), 29.7 → 16.8 ms (250 m, a weather
  blend); GLES2 10.5 → 4.4 ms. Clear of the clouds, nothing changes (2.3-3.4 ms). Not run on PC itself; it's PC's
  code, unchanged until this fix.

  Video (BEFORE is main, on top): [flying into a bank at 300 m](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5821/fly-bank.mp4)

  ![BEFORE / AFTER: inside a cloud bank](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5821/inside-bank.jpg)

  ![frame time over the flight, Vulkan](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5821/frametime-vulkan.png)
- **Frame-rate related:** no (the cost depends on the resolution, antialiasing and target format, not the frame rate).

### The grass comes in over the first frames after a teleport, a load or an entry/exit

- **Symptom:** right after the game moves the player somewhere new (a teleport, loading a save, going through an
  entry/exit), the grass appears over the next frames, not at once.
- **Cause:** PC's `CStreaming::LoadScene` doesn't update the plants for the new place. The PS2's (PAL v1.03) ends with
  `CPlantMgr::PreUpdateOnceForNewCameraPos`; PC calls it only from the cutscenes. So PC waited for its own updates: the
  collision cache does a full update every 32 frames, and each frame looks at an eighth of the plant triangles.
- **Change:** LoadScene ends with that call, as the PS2's, for everyone (not under PS2 Visuals).
- **Where:** `CStreaming::LoadScene` (`src/Game/Renderer/streaming.cpp`).
- **PR / issue:** [#5950](https://github.com/Almamu/sa_modern/pull/5950) (draft) /
  [#5791](https://github.com/Almamu/sa_modern/issues/5791) ("LoadScene plant update").
- **Verified:** built and run on Linux x86-64 (Vulkan, GL ES 2). No picture: it only shows in the first frames after
  the move.


### PS2 assets: the map, models and textures of the player's own PS2 disc (an option, off by default)

- **Symptom:** PC's models aren't the PS2's. Some objects differ (Grove Street's big tree, the decals, many props), and
  the PS2 draws some objects through its building pipeline (waterfalls, casino signs, tiki torches), where PC's files use
  generic effects ([#5949](https://github.com/Almamu/sa_modern/issues/5949)).
- **Cause:** the two versions ship different map files and images.
- **Change:** no setting. When the player has copied their own PS2 disc's files (PAL SLES-52541 v1.03) into the game's
  folders, the game tells them by their contents and reads them natively, decided at start-up
  ([docs/ps2-files.md](https://github.com/Almamu/sa_modern/blob/main/docs/ps2-files.md) says what to copy):
  - the images: gta3.img, gta_int.img, cutscene.img and player.img;
  - every IDE and IPL of `DATA\MAPS`, with the PS2's `cull.ipl`;
  - `plants.dat`.

  The map is all or nothing; a half-copied map stops the game with a message naming the files.
  The textures and models are decoded as they're read ([#5958](https://github.com/Almamu/sa_modern/pull/5958),
  [#5961](https://github.com/Almamu/sa_modern/pull/5961)). These stay PC's:
  - the occlusion, the tunnels, the audio zones and `seabed.ipl` (without the PS2's draw-distance boxes);
  - object.dat and popcycle;
  - the car recordings, the script, the fonts and the texts.

  PC's draw distances (from the shipped `data/pc-map.txt`: names, ids, positions and distances only) apply where the PS2's are shorter. Two of the disc's files ship fixed in `ps2/` (see
  [Data](Fixes-Data)). Nothing of the disc is shipped.
- **Where:** `src/Game/Core/PS2Assets.cpp`; LoadLevel, InitImageList, the clothes' player.img, plants.dat.
- **PR / issue:** [#5949](https://github.com/Almamu/sa_modern/issues/5949), draft PR (the asset set switch) and
  [sa_data_files#30](https://github.com/Almamu/sa_data_files/pull/30).
- **Verified:** headless Vulkan at 1440×1080 against PCSX2 from the same camera, PS2 Visuals on.
  - Grove Street by day and by night, the Stretch and CJ (player.img's skinned model and clothes).
  - The yellow beam of the earlier mixed test build is gone.
  - Grove Street's dirt decals (inside hubst4alpha, alpha up to 40%) were dropped by PC's alpha-test reference of 100 for draw-last entities; the PS2's RenderEntity sets none, so with the PS2 asset set the reference stays the one in use (the user's choice: only with the PS2's files).

  ![Grove Street's decals by day](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-decals-day.png)
  ![Grove Street's decals by night](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-decals-night.png)

  ![Grove Street by day](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-grove-day.png)
  ![Grove Street by night](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-grove-night.png)
  ![The Stretch by day](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-car-day.png)
  ![CJ by day](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5949/5949-ps2img2-cj-day.png)
- **Frame-rate related:** no.

---

### PS2 Visuals: the PlayStation 2's post effects and time cycle colours (an option, off by default)

- **Symptom:** PC doesn't look like the PS2 version. The PS2's picture has warmer days, its own night and rain
  colours, a softer glow on bright areas, and its own night vision, infrared, grain and speed blur. Most of that comes
  from the post effects and the time cycle's colours ([#5791](https://github.com/Almamu/sa_modern/issues/5791)).
- **Cause:** the two versions differ.
  - The PS2 (PAL v1.03) reads `timecycp.dat` and keeps its alphas, which its GS takes as fractions of 128.
  - The PS2 runs the colour filter on every frame. It multiplies the frame by colour 1, then adds the frame, offset
    by half a pixel, times colour 2. PC adds two tinted copies.
  - Each PS2 effect reads the frame as the ones before it left it. PC's all read one copy made at the start.
  - The PS2 has radiosity on (its stream.ini): a real bright pass, added back as a glow.
  - The PS2 has its own night vision and infrared tints and passes, its own grain (64x64, it only brightens), its own
    speed blur (in strips), its own underwater ripple and CCTV lines.
- **Change:** Display > Graphics' PS2 Visuals row (sa.ini `[Display] PS2Visuals`; Off, PC's, is the default; a change
  applies at once). On, the game:
  - reads `timecycp.dat`, which PC 1.0 ships too and which is the PS2's file byte for byte;
  - draws each effect above the PS2's way, with RenderWare's blend states on every renderer (D3D9, Vulkan, GL ES 2,
    Metal);
  - uses the PS2's stream.ini `pe_` values.
  
  Off, it's PC's, unchanged. Later groups of #5791 (vehicles, buildings, grass textures, particles) will go under the
  same row.

  **Second group** ([#5943](https://github.com/Almamu/sa_modern/pull/5943), draft): on, the game also draws
  - the coronas the PS2's way: no depth test for one that checks its line of sight, turning by 20 / z, the white core
    of a 2dfx light, the fog growing the width too, the flares drawn whatever stands in front, the headlight spectrum
    flares 4 times larger, and round (the PS2 sizes its sprites in pixels of its 640 x 448 screen, as high as wide;
    PC's are 4:3 ovals);
  - a round light's fog sprites linear in their strength (plus 16 for always foggy lights) and at the PS2's shape;
  - the grass faded per plant from 5 m to 78 m by the squared distance;
  - the detailed waves shrinking from the camera out, gone at 48 m;
  - the main map with no alpha test ref of 140;
  - peds and vehicles lit by the ambient after the brightness setting.

  Not changed: the low clouds' roll (the PS2's sprite program turns the other way round, so it's the same look), the
  world filter (a one-pixel fringe on the sky in PCSX2), and the cutscene shadows' parameters (the PS2 never turns its
  cutscene shadows on), and the bright lights' fixed 60 m range: where the PS2 only looks lower in quality (its
  hardware), PS2 Visuals keeps PC's (the user, 2026-12-25).
- **Where:** `CPostEffects::PS2*` and the hand-overs in `src/Game/Renderer/PostEffects.cpp`;
  `CTimeCycle::LoadColourTables` (`src/Game/Core/Init_overlay.cpp`); `GetPS2Visuals` / `SetPS2Visuals`
  (`src/Game/FrontEnd/Frontend_PC.cpp`); the row in `src/Game/FrontEnd/Menus.cpp` (label FED_PSV,
  sa_data_files#26). The time cycle file's provenance is in sa_data_files#27. Second group: `CCoronas::Render`,
  `CPointLights::RenderFogEffect`, `CGrassRenderer::DrawTriPlants` and `SetupRanges` (`PC_PlantsMgr.cpp`),
  `FindWaveMultiplierFromDistToCam` (`WaterLevel.cpp`),
  `CRenderer::RenderEverythingBarRoads`, `CPhysical::GetLightingFromCol`.
- **PR / issue:** [#5855](https://github.com/Almamu/sa_modern/pull/5855),
  [#5943](https://github.com/Almamu/sa_modern/pull/5943) (draft) /
  [#5791](https://github.com/Almamu/sa_modern/issues/5791).
- **Verified:**
  - Against the real PS2: PCSX2 (Software renderer, the PAL ISO) captured Grove Street at noon, 19:30, midnight, in
    rain, with night vision and with infrared. The port's frames were taken from the same camera.
    - Day, dusk and night are within about 10%; rain matches.
    - The night vision and infrared grounds differ through the world's lighting, which is the building lighting group,
      still to come.
  - The same frames on Vulkan, GL ES 2, D3D9 (Windows x64) and Metal (macOS).
  - Second group: a foggy street lamp at midnight against PCSX2 from the same camera (the glow on the house and the
    corona's white core come close to the PS2's), the sun at 18:00 and behind a bus at 17:00, waves in rain, grass on a hillside; Vulkan, GL ES 2 and Metal give the same frame; Windows x64 and x86
    built.
- **Frame-rate related:** the grain's noise, the speed blur's shake and the rain grain's ramp change at the PS2's 25
  a second.
- **Follow-up fix** ([#5947](https://github.com/Almamu/sa_modern/pull/5947)): the radiosity glow left a pale square up
  and right of a bright lamp. The halvings started the PS2's 2-pixel correction in, which its GS needs for halving in
  place; from a copy it moved the glow off the lamp. They start at the pixel centres now, and the glow sits round the
  lamp as in PCSX2.

  ![BEFORE / AFTER / PS2: the radiosity square](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-radiosity-night.png)
- **Follow-up fix** ([#5957](https://github.com/Almamu/sa_modern/pull/5957)): at high resolutions the radiosity glow
  doubled the picture (up to 20 px off at 2560x1440). Each halving was a PS2 pixel more than half, stretching the glow
  from the top left corner. Halvings are exactly half now.

  ![BEFORE / AFTER: the doubled glow at 2560x1440](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-radiosity-double-2560-zoom.png)

  ![BEFORE / AFTER / PS2: noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-day.png)
  ![BEFORE / AFTER / PS2: 19:30](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-dusk.png)
  ![BEFORE / AFTER / PS2: midnight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-night.png)
  ![BEFORE / AFTER / PS2: rain](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-rain.png)
  ![BEFORE / AFTER / PS2: night vision](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-nightvision.png)
  ![BEFORE / AFTER / PS2: infrared](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-infrared.png)
  ![the row in both menu styles](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx1-menu.png)
- **Vehicle shine** ([#5944](https://github.com/Almamu/sa_modern/pull/5944), draft): with the row on, a car mesh is
  drawn without PC's env map stage and D3D9 specular light, then gets the PS2's effect passes (its VU1 program's maths),
  each added to the frame at full strength over paint and glass: the environment map fixed to the world (the first kind
  through the PS2's turned frame; the "x" kind from the normal plus the second texture coordinates, moving for every
  vehicle), and the specular map at the sun's reflection. PC's x1.85 multiplier isn't used. The PS2's shorter shine
  and detail distances were hardware cuts and stay PC's. Where: `src/Game/Pipes/VehicleShinePS2.cpp`, both car
  pipelines (`src/Game/Pipes/MBR/CustomCarEnvMapPipeline.cpp`, `port/linux/renderer/pipes/`), the ports' shader
  (`SHADERFLAG_PS2SHINE`). Checked against PCSX2 at 1440x1080 from the same camera, noon and midnight, on Vulkan,
  GL ES 2, Metal; D3D9 built. [#5964](https://github.com/Almamu/sa_modern/pull/5964): eight models whose PC files lost the
  env map pipeline's data (Sadler, Sandking, Super GT, Uranus, Artict1, Cargobob, Tugstair, Utiltr1) took shininess
  1.0 and glared orange; they get the PS2's 0.08.

  ![Sadler: PC / before / after / PS2](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2veh2-sadler-day-0.png)

  ![BEFORE / AFTER / PS2: car, noon](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2veh1-day-0.png)
  ![BEFORE / AFTER / PS2: car, midnight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2veh1-night-1.png)
  ![turning](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2veh1-turn-day-car.gif)
- **Building lighting** ([#5953](https://github.com/Almamu/sa_modern/pull/5953), draft): with the row on, a building's colour is the PS2's (its VU1
  program's): the prelit colour kept under 230/255, times the material's colour, plus the time cycle's ambient times
  ka (with no `CCoronas::LightsMult`, whatever the geometry's light flag). With a texture the GS counts the ambient twice
  and lets the sum reach 2x the texel, where PC's D3D9 lighting added the ambient once and stopped at 1. At night the
  dark ground and walls lift to the PS2's grey-green; at dusk and dawn they take its orange. The day and night colours
  are mixed again whenever the balance moves a byte step, and their alpha follows the roads' dryness. A mesh blends only
  for a material alpha under 255 or a texture with alpha. The PS2's env map pass (from the camera-space normal, 1.5x
  shininess, added) and UV animation are drawn for any building-pipeline material that has them. PC's own files have
  none: its ~20 env/UV objects are generic MatFX's, so these apply with the player's PS2 models. Where:
  `src/Game/Pipes/BuildingLightingPS2.cpp`, both building pipelines (`src/Game/Pipes/MBR/`, `port/linux/renderer/pipes/`),
  `nvc`, the ports' `SHADERFLAG_PS2BUILDING`. Checked against PCSX2 at 1440x1080 from the same camera at 00:00, 06:30,
  12:00 and 20:30, on Vulkan and GL ES 2; D3D9 built. With PCSX2's colour filter off, the PS2's ambient term was
  measured by holding its building ambient at 0, 22 and 64: it adds what this adds.

  ![BEFORE (PS2 Visuals, main) / AFTER / PS2: midnight](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2bld1-cj-night-group.png)
  ![BEFORE (PS2 Visuals, main) / AFTER / PS2: 20:30](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2bld1-cj-dusk-group.png)
  ![BEFORE (PS2 Visuals, main) / AFTER / PS2: 06:30](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2bld1-cj-dawn-group.png)

  Second group (BEFORE left, AFTER right, PS2 where there is one; the PS2 columns are PCSX2's Vulkan renderer at 3x,
  brought to the port's 1440x1080, from the same camera):

  ![BEFORE / AFTER / PS2: the light fog round a street lamp](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-lampfog.png)
  ![BEFORE / AFTER: a street lamp's corona](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-lampnight.png)
  ![BEFORE / AFTER: the sun behind a bus](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-sunbus.png)
  ![BEFORE / AFTER: the sun](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-sun.png)
  ![BEFORE / AFTER: grass](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-grass.png)
  ![BEFORE / AFTER: waves](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-waterlow.png)
  ![BEFORE / AFTER: palm leaves and the alpha test](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-alpharef.png)
  ![the world filter on and off in PCSX2](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2fx2-worldfilter.png)
- **Polytunnels, particle fog** (ps2mfx1, [#5951](https://github.com/Almamu/sa_modern/pull/5951), draft, with [#5952](https://github.com/Almamu/sa_modern/pull/5952)): with the row on,
  - the draw-last list (the polytunnels, `MI_GRASSHOUSE`) is drawn unfogged, as the PS2's
    `RenderReallyDrawLastObjects`;
  - a particle that isn't additive or flat is fogged while the time cycle's fog start is negative (fog, cloud and
    sandstorm weathers), the PS2's sprite buffer rule;

  Not ported, as hardware limitations: per-vertex fog, the GS's mipmap choice, its dithering and colour depth, and
  the player clothes' skinned car pipe. The vehicle dirt stays PC's: the PS2's code brightens its dirt palettes, but
  the running game (PCSX2) shows as much dirt as PC at every level. Nothing the PS2 shows uses RenderWare's generic MatFX (its non-building atomics
  get the default pipeline), and its alpha test (GEQUAL 0x40, translucent texels drawn without depth) is what the
  alpha-edges pass already does. Where: `CVisibilityPlugins::RenderReallyDrawLastObjects`, `FxEmitterBP_c::Render`,
  the dirt picture is the check that PC's dirt is the PS2's.

  ![BEFORE / AFTER / PS2: the polytunnels in fog](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2mfx1-greenhouses.png)
  ![BEFORE / AFTER / PS2: a Stretch at dirt 15, the same amount](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2mfx1-dirt.png)
  ![BEFORE / AFTER: smoke in fog](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2mfx1-smoke.png)
- **Grass** ([#5950](https://github.com/Almamu/sa_modern/pull/5950), draft): with the row on, the grass is drawn the PS2's
  way:
  - up to the camera (PC skips the plants within 1 m);
  - with the time cycle's ambient added to its colour;
  - each plant at its own random share of the intensity variation;
  - with its alpha doubled (the GS takes 0x80 as 1.0), and the PS2's alpha test: texels at 0x3F or more write their
    depth, the rest only blend (two draws, with the depth test strictly less);
  - both sides of each blade;
  - the PS2's wind sway;
  - the PS2's models, grass2_ and grass3_ (PC's DFFs are the PS2's) as its 8 separate quads, not PC's 15-blade
    grass0_ strip.

  Not changed: the textures (the PS2's particle.txd atlas holds PC's plant1.txd pictures, apart from DXT3's noise) and
  the placements (the same uniform scatter, with another random generator). PCSX2 2.8.2 draws no PS2 grass at all, so
  there's no PS2 column. Where: `CGrassRenderer::DrawTriPlants`, `CPlantMgr::Render`, `UpdateAmbientColor`,
  `CalculateWindBending` and `Initialise` (`src/Game/Pipes/PC_GrassRenderer.cpp`, `PC_PlantsMgr.cpp`,
  `PC_PlantsMgr_overlay.cpp`). Checked on Vulkan and GL ES 2; D3D9 built.

  ![PC / PS2 Visuals / PCSX2: grass on a hillside](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2grass1-hillside.png)
  ![PC / PS2 Visuals: close up](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2grass1-blades.png)
  ![the models from above](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2grass1-models.png)
- **Sun size** ([#5962](https://github.com/Almamu/sa_modern/pull/5962), draft): with the row on, the sun stays at the far
  clip, but its core and halo are scaled up to the PS2's size on screen. The PS2's `LEVELDES/SEABED.IPL` has eight
  time cycle boxes that PC's lacks (450 m over Los Santos), and the sun sits at the far clip, so the PS2's was 1.78 times
  bigger at 18:00 in Grove Street. The draw distance stays PC's, and none of the Draw Distance settings changes the sun.
  The darker car bodies at night aren't ported: the base lighting is the same, and the PS2 loses the dim night shine
  to its GS's integer maths and 16-bit display (hardware limitation, the user, 2026-12-26).
  ![PC / PS2 Visuals before / after / PS2: the sun at 18:00](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5791/5791-ps2lit1-sun.png)

### A day and night building's environment map follows its vertex colour, not its shininess

- **Symptom:** on a building with day and night colours, an environment-mapped material's reflection is as strong as
  the vertex colour at that point, whatever the material's shininess. The plain building pipeline and the PS2 scale it
  by the shininess ([#5791](https://github.com/Almamu/sa_modern/issues/5791)).
- **Cause:** `CCustomBuildingDNPipeline::CustomPipeRenderCB` sets the shininess as D3D9's texture factor, then reads
  `D3DTA_DIFFUSE` for the map's multiplier instead of `D3DTA_TFACTOR`.
- **Change:** it reads the texture factor, as the plain pipeline does, in both styles (D3D9 and the ports' copy).
- **Where:** `src/Game/Pipes/MBR/CustomBuildingDNPipeline.cpp`, `port/linux/renderer/pipes/CustomBuildingDNPipeline.cpp`.
- **PR / issue:** [#5953](https://github.com/Almamu/sa_modern/pull/5953) (draft) / [#5791](https://github.com/Almamu/sa_modern/issues/5791).
- **Verified:** no visible change on PC's own files: none of their building-pipeline materials has an environment map
  (0 of 9,945 met). It applies to modded or PS2 models.
