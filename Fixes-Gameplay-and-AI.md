[← Back to Fixes](Fixes)

## Gameplay and AI

**Contents (47 entries)**

- [A ped's arm IK goes NaN, and so do its shots](#a-peds-arm-ik-goes-nan-and-so-do-its-shots)
- [Armed peds run to a garbage cover point](#armed-peds-run-to-a-garbage-cover-point)
- [CJ catches fire anywhere when a BMX is near a fire](#cj-catches-fire-anywhere-when-a-bmx-is-near-a-fire)
- [Punching and then tipping a stripper freezes CJ](#punching-and-then-tipping-a-stripper-freezes-cj)
- [Planes spawn inside buildings and crash at once](#planes-spawn-inside-buildings-and-crash-at-once)
- [A car blows up twice when its driver gets out](#a-car-blows-up-twice-when-its-driver-gets-out)
- [A random car is impounded in place of the player's](#a-random-car-is-impounded-in-place-of-the-players)
- [Stealing a car from the passenger side kills the driver](#stealing-a-car-from-the-passenger-side-kills-the-driver)
- [Biker cops keep shooting after the wanted level is gone](#biker-cops-keep-shooting-after-the-wanted-level-is-gone)
- [Cheat-spawned melee weapons are swapped for any melee pickup](#cheat-spawned-melee-weapons-are-swapped-for-any-melee-pickup)
- [Nitrous recharges twice as fast in reverse](#nitrous-recharges-twice-as-fast-in-reverse)
- [A gang war's end removes the player's gang's blips](#a-gang-wars-end-removes-the-players-gangs-blips)
- [Car generators with a fixed count never run out; interior ones make invisible cars](#car-generators-with-a-fixed-count-never-run-out-interior-ones-make-invisible-cars)
- [Only one or two of the bike school's three prize bikes appear](#only-one-or-two-of-the-bike-schools-three-prize-bikes-appear)
- [A police heli shot down flies away on fire when the wanted level is cleared](#a-police-heli-shot-down-flies-away-on-fire-when-the-wanted-level-is-cleared)
- [Traffic Variety: fewer clones on the streets (an option, off by default)](#traffic-variety-fewer-clones-on-the-streets-an-option-off-by-default)
- [Pay 'n Spray cleans the car before the doors close; stored cars lose paint jobs](#pay-n-spray-cleans-the-car-before-the-doors-close-stored-cars-lose-paint-jobs)
- [The second player's radar arrow is drawn at the first player's position](#the-second-players-radar-arrow-is-drawn-at-the-first-players-position)
- [The mouse rotates airborne cars without Steer with Mouse; no jetpack hover on the keyboard](#the-mouse-rotates-airborne-cars-without-steer-with-mouse-no-jetpack-hover-on-the-keyboard)
- [Tests written for the PS2's rand() range: missing peds, quiet prostitutes, headlights, script randomness](#tests-written-for-the-ps2s-rand-range-missing-peds-quiet-prostitutes-headlights-script-randomness)
- [The keyboard: keys a frame late, Num5 not bindable, Alt+F4 ignored](#the-keyboard-keys-a-frame-late-num5-not-bindable-altf4-ignored)
- [CJ climbs on top of a low fence instead of vaulting it at an angle (behaviour change by request)](#cj-climbs-on-top-of-a-low-fence-instead-of-vaulting-it-at-an-angle-behaviour-change-by-request)
- [A script's bike cop is an ordinary foot cop](#a-scripts-bike-cop-is-an-ordinary-foot-cop)
- [Enemies are too accurate after the player was in a car](#enemies-are-too-accurate-after-the-player-was-in-a-car)
- [A help box is hidden while a Mission Passed text shows](#a-help-box-is-hidden-while-a-mission-passed-text-shows)
- [A ped near a Pay 'n' Spray can't die](#a-ped-near-a-pay-n-spray-cant-die)
- [An exploded car always loses its front left wheel](#an-exploded-car-always-loses-its-front-left-wheel)
- [CREATE_BIRDS makes no birds ("Ice Cold Killa")](#create_birds-makes-no-birds-ice-cold-killa)
- [Colliding cars are both damaged the same way](#colliding-cars-are-both-damaged-the-same-way)
- [Homies leave the player's group during riot-time missions](#homies-leave-the-players-group-during-riot-time-missions)
- [A fixed vehicle's parts don't go back as they were](#a-fixed-vehicles-parts-dont-go-back-as-they-were)
- [CJ clones at gang roadblocks](#cj-clones-at-gang-roadblocks)
- [Cops hold one-handed guns like gangsters](#cops-hold-one-handed-guns-like-gangsters)
- [Securicars are very fragile against the player](#securicars-are-very-fragile-against-the-player)
- [A New Game keeps what the last game left behind](#a-new-game-keeps-what-the-last-game-left-behind)
- [A New Game has no fire extinguishers, IPL car generators or stunt jumps](#a-new-game-has-no-fire-extinguishers-ipl-car-generators-or-stunt-jumps)
- [The impound garages don't work](#the-impound-garages-dont-work)
- [The Tug's tow bar doesn't work and artict3 trailers don't chain](#the-tugs-tow-bar-doesnt-work-and-artict3-trailers-dont-chain)
- [The firela's ladder can't be raised](#the-firelas-ladder-cant-be-raised)
- [The lowrider minigames' car can be driven away after a pause](#the-lowrider-minigames-car-can-be-driven-away-after-a-pause)
- [Recruited homies get into a car locked to CJ (the Life's a Beach van exploit)](#recruited-homies-get-into-a-car-locked-to-cj-the-lifes-a-beach-van-exploit)
- [Passengers told to get out of a car all leave at once](#passengers-told-to-get-out-of-a-car-all-leave-at-once)
- [A crash doesn't end a wheelie or stoppie with one wheel line down](#a-crash-doesnt-end-a-wheelie-or-stoppie-with-one-wheel-line-down)
- [Running and long-reach melee attacks never get their extra reach](#running-and-long-reach-melee-attacks-never-get-their-extra-reach)
- [Aircraft canopies' swing code has no Y axis](#aircraft-canopies-swing-code-has-no-y-axis)
- [Gang leaders standing away from the ped paths never wander off](#gang-leaders-standing-away-from-the-ped-paths-never-wander-off)
- [A link-to-pair entry exit can link to a disabled pair](#a-link-to-pair-entry-exit-can-link-to-a-disabled-pair)

---

### A ped's arm IK goes NaN, and so do its shots

- **Symptom:** an armed ped (or the player) aiming with the arm IK can get a "not a number" arm: its bone matrices are
  NaN and every shot from that hand fires along a NaN line (which, before the line-of-sight fix above, could hang the
  game).
- **Cause:** RenderWare's `RwV3dNormalize` uses a square-root table that leaves vectors up to 1.2e-4 off unit length.
  In `IKChain_c::MoveBonesToTarget`, a target within about a degree of straight behind a bone gives a dot product below
  -1, and `acos` returns NaN. In `BoneNode_c::QuatToEuler`, a quaternion slightly longer than 1 near 90 degrees of y
  puts the sine past 1 and its square root at NaN. The bone's quaternion then stays NaN while the IK chain lives.
- **Fix:** the dot product is held at -1 (as `CPedIK::ExtractYawAndPitchWorld` already does) and the sine to [-1, 1].
- **Where:** `IKChain_c::MoveBonesToTarget` (`src/Game/Ragdoll/IKChain.cpp`), `BoneNode_c::QuatToEuler`
  (`src/Game/Ragdoll/BoneNode.cpp`).
- **PR / issue:** [#4855](https://github.com/Almamu/sa_modern/pull/4855) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** a test hook sweeping the player's pointed arm round a target while firing: without the fixes, all 4
  runs went NaN within 17000 frames; with them, 18500 frames with no NaN.
- **Frame-rate related:** no.

### Armed peds run to a garbage cover point

- **Symptom:** an armed ped looking for cover can run off to a point far outside the world, its position and bones
  ending at infinity or NaN.
- **Cause:** `CTaskComplexKillPedOnFootArmed` ignores the result of `CCover::FindCoordinatesCoverPoint`. When no cover
  coordinates are found (a vehicle without two points behind it, or a cover entity that's gone), the coordinates are
  uninitialised stack memory, and the ped may run there.
- **Fix:** the result is tested, as the Android version of the game does.
- **Where:** `CTaskComplexKillPedOnFootArmed::CreateFirstSubTask` and `CreateNextSubTask`,
  `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#4862](https://github.com/Almamu/sa_modern/pull/4862) /
  [#4843](https://github.com/Almamu/sa_modern/issues/4843).
- **Verified:** caught live in a debugger (a line of sight from `CreateFirstSubTask` to coordinates around 7e13). The
  failed-cover case didn't come up again in the test scenes, so the fix rests on that capture.
- **Frame-rate related:** no.

### CJ catches fire anywhere when a BMX is near a fire

- **Symptom:** CJ suddenly goes up in flames, even when he isn't on a bike and is far from it, when a bike near a
  fire burns (a burning car or bike, a molotov). He catches fire again each time the flames go out, until he dies.
- **Cause:** `CFire::ProcessFire` checks, 1 frame in 32, for vehicles within 2 m of each fire that aren't burning. A
  motorbike or car gets a fire of its own. A BMX doesn't: PC sets the *player* on fire instead (`FindPlayerPed()`)
  and bursts a tyre, with no test that he rides that BMX or is anywhere near it. The BMX never gets a fire of its
  own, so it happens again and again. Any BMX, parked or an NPC's, within 2 m of any fire sets CJ alight anywhere
  on the map. Android's code is the same.
- **Fix:** the BMX sets the player on fire only when he is its rider. The tyre still bursts. A CJ riding a BMX into a
  fire still burns, and a CJ standing in a fire catches it from the fire itself (PC's own 1.1 m test). Bike
  explosions are unchanged: a CJ riding a bike that explodes is killed outright, and one near the wreck can still
  catch fire from the explosion or from the fires around it.
- **Where:** `CFire::ProcessFire`, `src/Game/Core/Fire.cpp`.
- **PR / issue:** [#4951](https://github.com/Almamu/sa_modern/pull/4951) /
  [#4949](https://github.com/Almamu/sa_modern/issues/4949).
- **Verified:** with the scene hook in Grove Street, a fire started 1.5 m from a BMX while CJ stood 32 m away. Without
  the fix, CJ was set on fire 19-32 frames later by the BMX branch, both in the Linux port and in the PC exe under
  wine. In the PC run he caught fire three times and died. With the fix he wasn't set on fire in 540 frames (port)
  or 1120 frames (PC exe with `--fixes`). Riding the BMX into the fire still set him on fire in both builds.
- **Frame-rate related:** no.

### Punching and then tipping a stripper freezes CJ

- **Symptom:** in a strip club, punch (even at nothing) and then tip a stripper: CJ stands frozen in the fight stance
  for a few seconds before he turns and throws the money, with no control the whole time. This only happens with the
  frame limiter off.
- **Cause:** the punch leaves the player's fight task (`CTaskSimpleFight`) idling in the stance, which ends only when
  the player moves or attacks, or after 2 s of idle (`PLAYER_FIGHT_IDLE_PERIOD`). The tip's script takes the controls
  away and gives CJ a task to turn to the stripper. `CTaskSimplePlayerOnFoot::MakeAbortable` refuses a script
  command's event while an attack task runs, so the turn waits for the stance, which the player can no longer end. The
  idle counter adds whole milliseconds a frame: at 600 fps the stance lasts about 3 s, and above 1000 fps it never
  ends (the countdown fix, [#4950](https://github.com/Almamu/sa_modern/pull/4950), makes it 2 s). At PC's
  25/30 fps cap the tip isn't taken in the stance (`IS_CHAR_STOPPED` is false there), so capped play waits instead.
- **Fix:** the player's fight stance also ends at once while the player's controls are disabled, as the idle timeout
  ends it.
- **Where:** `CTaskSimpleFight::ProcessPed`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#4954](https://github.com/Almamu/sa_modern/pull/4954) /
  [#4953](https://github.com/Almamu/sa_modern/issues/4953).
- **Verified:** headless in the Pig Pen with the user's save, a punch and then the tip. The controls were off for
  3.75 s with the PC exe under wine at 146 fps, and 3.79-3.85 s in the port at 140-256 fps without the fix (1.6-1.7 s
  for a tip without the punch). With the fix: 2.19 s, the stance ending 0.5 s after the tip. At 25-30 fps no build took
  the tip during the stance.
- **Frame-rate related:** yes. It only shows with the limiter off, and it lasts longer the higher the frame rate.

### Planes spawn inside buildings and crash at once

- **Symptom:** ambient planes appear and crash straight away into buildings.
- **Cause:** `CPlane::FindPlaneCreationCoors` raises the spawn point until a 15 m sphere misses the buildings, but passes
  `CCollision::CheckCameraCollisionBuildings` the position where it takes a sector's numbers; `CWorld::GetSector` clamps
  those to the map's corner sectors, so the test never found a building.
- **Fix (from SilentPatch, MIT, by Silent):** the position's sector is passed.
- **Where:** `CPlane::FindPlaneCreationCoors`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5019](https://github.com/Almamu/sa_modern/pull/5019) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build at Grove Street: PC's call found no building at any of five points; the fixed call
  found the houses at the four at street level and nothing at 120 m. A plane spawn wasn't watched.
- **Frame-rate related:** no.

### A car blows up twice when its driver gets out

- **Symptom:** a car whose driver leaves (or is dragged out) as it explodes explodes a second time.
- **Cause:** `CVehicle::RemoveDriver` sets the vehicle abandoned whatever its status, and two callers and the dragged-out
  task set it again, so a wreck (`STATUS_WRECKED`, no health) stops being one and can blow up again.
- **Fix (from SilentPatch, MIT, by Silent):** a wreck keeps its status in all four places.
- **Where:** `CVehicle::RemoveDriver` (`Vehicle.cpp`), `CTheScripts::RemoveThisPed` (`script5.cpp`),
  `CTaskSimpleCarSetPedOut::ProcessPed` and `CTaskComplexCarSlowBeDraggedOut::CreateFirstSubTask`
  (`TaskCarAccessories.cpp`).
- **PR / issue:** [#5025](https://github.com/Almamu/sa_modern/pull/5025) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build: an Infernus blown up, then `RemoveDriver`: PC set it abandoned, fixed kept it
  wrecked. The second explosion wasn't reproduced; the task and script parts are only read.
- **Frame-rate related:** no.

### A random car is impounded in place of the player's

- **Symptom:** a random car turns up in the police impound garage, taking the place of the player's own vehicle.
- **Cause:** the player's last vehicles stay a while in `CCarCtrl`'s list of vehicles of interest, which a mission's
  start (`CWorld::ClearExcitingStuffFromArea`) sends to the nearest impound garage. `~CVehicle` doesn't take a vehicle
  off that list, so once one is deleted some other way its pointer stays, and the next vehicle made in its pool slot
  counts as the player's.
- **Fix (from SilentPatch, MIT, by Silent):** `~CVehicle` takes the vehicle off the list.
- **Where:** `CVehicle::~CVehicle`, `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5027](https://github.com/Almamu/sa_modern/pull/5027) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless Linux build: an Infernus registered, deleted, and Infernuses made until one took its pool slot.
  PC: that new car was "of interest"; fixed: it wasn't. The impound garage itself wasn't driven to.
- **Frame-rate related:** no.

### Stealing a car from the passenger side kills the driver

- **Symptom:** getting into a car with a driver through the front passenger door while holding the throttle or brake
  kills the driver as he's pushed out, or brings a dead one back to walk away.
- **Cause:** with the pedal held, `CTaskComplexEnterCar::CreateNextSubTask` leaves the door swinging, and the driver
  gets `CTaskComplexLeaveCarAndDie` when he's alive and `CTaskComplexLeaveCar` when he's dead: the wrong way round (the
  door-closed case next to it tests for a dead driver).
- **Fix (from SilentPatch, MIT, by Silent):** the test is inverted: the leave-and-die task is for a dead driver.
- **Where:** `CTaskComplexEnterCar::CreateNextSubTask`, `src/Game/Task/TaskCar.cpp`.
- **PR / issue:** [#5050](https://github.com/Almamu/sa_modern/pull/5050) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading the two branches and the original's bytes only; not played.
- **Frame-rate related:** no.

### Biker cops keep shooting after the wanted level is gone

- **Symptom:** police bikers go on firing at the player after the wanted level has cleared.
- **Cause:** in a chase `CCarAI::UpdateCarAI` gives a police bike's driver a sequence ending in a gang drive-by at the
  player; `CCarAI::BackToCruisingIfNoWantedLevel` sets the bike cruising again but leaves that sequence running.
- **Fix (from SilentPatch, MIT, by Silent):** when the bike goes back to cruising, a driver's sequence with a drive-by
  in it is made abortable.
- **Where:** `CCarAI::BackToCruisingIfNoWantedLevel`, `src/Game/Control/carai.cpp`.
- **PR / issue:** [#5057](https://github.com/Almamu/sa_modern/pull/5057) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Cheat-spawned melee weapons are swapped for any melee pickup

- **Symptom:** after a weapon cheat, walking into a melee weapon pickup replaces the cheat's knife, chainsaw or katana
  (or the parachute) without asking.
- **Cause:** the weapon cheats give those weapons 0 rounds (the knuckles and the bat get 1), and `CPickup::Update`
  takes a slot whose weapon has no ammo as empty, so the pickup's weapon goes straight in.
- **Fix (from SilentPatch, MIT, by Silent):** the cheats give them 1 round.
- **Where:** `CCheat::WeaponCheat2`, `WeaponCheat3`, the katana and parachute cheats, `src/Game/Control/cheat.cpp`.
- **PR / issue:** [#5058](https://github.com/Almamu/sa_modern/pull/5058) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, the non-matching exe running `WeaponCheat2`: PC's knife had 0 rounds, fixed 1; the pickup
  itself wasn't walked into.
- **Frame-rate related:** no.

### Nitrous recharges twice as fast in reverse

- **Symptom:** reversing refills the nitrous faster than standing still.
- **Cause:** `CAutomobile::NitrousControl` refills by `Max(0.25, 1 - m_fGasPedal)` a time step, and the gas pedal is
  negative in reverse, so full reverse made it 2.
- **Fix (from SilentPatch, MIT, by Silent; by Wesser):** reverse counts as no throttle: `1 - Max(0, m_fGasPedal)`.
- **Where:** `CAutomobile::NitrousControl`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5062](https://github.com/Almamu/sa_modern/pull/5062) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** under wine, `NitrousControl` called on a half-charged Infernus at gas 1, 0 and -1: PC refilled twice
  as much at -1 as at 0; fixed, the same.
- **Frame-rate related:** no (already per time step).

### A gang war's end removes the player's gang's blips

- **Symptom:** after a gang war, the player's recruited gang members lose their radar blips.
- **Cause:** `CGangWars::ReleasePedsInAttackWave` clears the blip of every ped flagged to lose it on death, and
  recruits carry that flag too.
- **Fix (from SilentPatch, MIT, by Silent):** peds in the player's group are skipped.
- **Where:** `CGangWars::ReleasePedsInAttackWave`, `src/Game/Control/gangwars.cpp`.
- **PR / issue:** [#5067](https://github.com/Almamu/sa_modern/pull/5067) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Car generators with a fixed count never run out; interior ones make invisible cars

- **Symptom:** a car generator a mission tells to make a few cars makes them forever; the quad and kart in Madd Dogg's
  mansion are never seen.
- **Cause:** `CCarGenerator::DoInternalProcessing` counts down with `GenerateCount < -1` on an unsigned count, which
  never holds; and a generator's vehicle keeps area 0 (the outside world) even in an interior, which is drawn only in
  its own area.
- **Fix (from SilentPatch, MIT, by Silent; the count fix contributed to it by spaceeinstein):** every count but the
  endless one (0xffff) goes down; a vehicle made at the interiors' height (950 and up) goes in every area (13).
- **Where:** `CCarGenerator::DoInternalProcessing`, `src/Game/Vehicles/cargen.cpp`.
- **PR / issue:** [#5090](https://github.com/Almamu/sa_modern/pull/5090) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): a count of 2 stays 2 after a car without the fix, goes to
  1 with it; the mansion generator's car is in area 0 without, 13 with.
- **Frame-rate related:** no.

### Pay 'n Spray cleans the car before the doors close; stored cars lose paint jobs

- **Symptom:** at a Pay 'n Spray the car turns clean in front of the player as the doors start to close; a car with a
  paint job put in a garage without being looked at comes out without it.
- **Cause:** `CGarage::Update` cleans the car when the doors start closing as well as in the respray behind them; and
  `CVehicle::GetRemapIndex` only knows a paint job once the car has been drawn with it (`SetRemap` only requests it), so
  `CStoredCar::StoreCar` saved none.
- **Fix (from SilentPatch, MIT, by Silent):** the early clean is dropped; `GetRemapIndex` falls back to the requested
  paint job.
- **Where:** `CGarage::Update`, `src/Game/Control/garages.cpp`; `CVehicle::GetRemapIndex`,
  `src/Game/Vehicles/Vehicle.cpp`.
- **PR / issue:** [#5091](https://github.com/Almamu/sa_modern/pull/5091) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** paint jobs by a headless probe (Linux port, fixes on and off: `GetRemapIndex` -1 without, 0 with, before
  the car is drawn); the early clean by reading only.
- **Frame-rate related:** no.

### The second player's radar arrow is drawn at the first player's position

- **Symptom:** in two player mode both players' arrows sit on the first player.
- **Cause:** `CRadar::DrawBlips` takes both arrows' positions from player 0, and `FindPlayerCentreOfWorld(Player)`
  asks for the player in focus's car instead of `Player`'s.
- **Fix (from SilentPatch, MIT, by Silent):** each arrow uses its own player, and `FindPlayerCentreOfWorld` that
  player's car.
- **Where:** `CRadar::DrawBlips`, `src/Game/FrontEnd/Radar.cpp`; `FindPlayerCentreOfWorld`, `src/Game/Core/player.cpp`.
- **PR / issue:** [#5093](https://github.com/Almamu/sa_modern/pull/5093) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): with player 0 in a car, `FindPlayerCentreOfWorld(1)` is
  player 0's car without the fix, player 1's position with it; the arrows weren't drawn.
- **Frame-rate related:** no.

### The mouse rotates airborne cars without Steer with Mouse; no jetpack hover on the keyboard

- **Symptom:** with Steer with Mouse off, moving the mouse during a jump rotates the car (or quad); keyboard and mouse
  players can't hover with the jetpack.
- **Cause:** `CAutomobile::ProcessAI` and `CQuadBike::ProcessAI` test the mouse camera setting, not Steer with Mouse;
  `CTaskSimpleJetPack::ProcessControlInput`'s hover (look behind held) is only in the branch the mouse camera skips.
- **Fix (from SilentPatch, MIT, by Silent):** the in-air mouse needs Steer with Mouse; holding look behind (next and
  previous weapon, Q and E by default) hovers with the mouse camera too.
- **Where:** `CAutomobile::ProcessAI` (`Automobile.cpp`), `CQuadBike::ProcessAI` (`QuadBike.cpp`),
  `CTaskSimpleJetPack::ProcessControlInput` (`TaskJumpFall.cpp`).
- **PR / issue:** [#5095](https://github.com/Almamu/sa_modern/pull/5095) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### Tests written for the PS2's rand() range: missing peds, quiet prostitutes, headlights, script randomness

- **Symptom:** no peds made in parts of some areas; prostitutes silent during solicitation; in fog or rain every car
  has its lights on; the script's random floats only from 0 to 0.5 and random integers 15-bit.
- **Cause:** the code expects the PS2's `rand()` (to 0x7fffffff); PC's stops at 0x7fff. `(rand() >> 6) % nodes` never
  reaches a region's ped nodes past 511; `iRand > 0x7fffffff / 8` never holds; `RandomSeed / 50000` stays under 0.66;
  `GENERATE_RANDOM_FLOAT` divides by 65536.
- **Fix (from SilentPatch, MIT, by Silent):** `CGeneral::GetRandomNumber31()` (three `rand()` draws, 0 to 0x7fffffff)
  for the ped nodes and the prostitute; 16 bits of it for the two script commands; the headlights scaled against 25000.
- **Where:** `CPathFind::GeneratePedCreationCoors` and `_Interior` (`pathfind.cpp`),
  `CTaskComplexProstituteSolicit::ControlSubTask` (`TaskGangs.cpp`), `CVehicle::GetVehicleLightsStatus`
  (`Vehicle.cpp`), `CRunningScript::ProcessCommands100To199` (`script.cpp`), `CGeneral` (`General.h`).
- **PR / issue:** [#5096](https://github.com/Almamu/sa_modern/pull/5096) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** a headless probe found four path regions with more than 512 ped nodes (up to 1783) around Grove Street;
  the rest by reading only.
- **Frame-rate related:** no.

### The keyboard: keys a frame late, Num5 not bindable, Alt+F4 ignored

- **Symptom:** key presses reach the game a frame late; Num5 can't be bound in the controls menu; Alt+F4 doesn't close
  the game (Windows builds).
- **Cause:** `CPad::UpdatePads` copies the new key state after the pads have read it; `CMenuManager::CheckCodesForControls`
  lists Num5 with the keys that can't be bound; `MainWndProc` keeps the system key messages from `DefWindowProcA`.
- **Fix (from SilentPatch, MIT, by Silent):** the key state is copied first; Num5 is allowed (as in 1.01); the system
  key messages go on to `DefWindowProcA`.
- **Where:** `CPad::UpdatePads` (`Pad.cpp`), `CMenuManager::CheckCodesForControls` (`Frontend_PC.cpp`), `MainWndProc`
  (`src/Game/win/osw.cpp`).
- **PR / issue:** [#5098](https://github.com/Almamu/sa_modern/pull/5098) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading only; not played.
- **Frame-rate related:** no.

### CJ climbs on top of a low fence instead of vaulting it at an angle (behaviour change by request)

- **Symptom:** CJ runs into a waist-high fence at an angle (45-60 degrees), jumps, and ends up standing on top of it
  instead of vaulting over. The user saw it at high frame rates. PC does it at 25 fps too, on some fences and angles.
- **Cause:** `CTaskSimpleClimb::TestForVault` places the ped at the edge along the hold heading. `ScanToGrab` turns the
  vault col model by the ped's matrix, though, and `ProcessPed` turns the matrix to the hold heading only at the end of
  the climb's first frame. When CJ is already near the hold position on that first frame, the test looks along his run
  heading. At 45-60 degrees the col model's front sphere then lands in the fence itself, so the test finds no room on the
  far side. Whether the first frame is near enough depends on the jump launch's three frames of latency (320 ms at
  25 fps, 202 uncapped), so the outcome changes with the frame rate, in both directions.
- **Fix:** the vault scan always looks along the hold heading: the ped is turned to it for the scan and put back after.
  **This is a deliberate change to PC's behaviour, made at the user's request (2026-12-07). It also changes 25 fps,
  where PC itself stands on top**, so it isn't a "same as 25 fps" frame-rate fix.
- **Where:** `CTaskSimpleClimb::TestForVault`, `src/Game/Task/TaskJumpFall.cpp`.
- **PR / issue:** [#5445](https://github.com/Almamu/sa_modern/pull/5445) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956) (row 47).
- **Verified:** headless, a scripted run-and-jump at 0/30/45/60 degrees at 25, 60, 140, 300 fps and uncapped, 12 tries
  each:
  - Grove's 1.05 m mesh fence at 45 degrees: PC stood on top 4/4 at every rate; with the fix it vaults 4-5 of 4-5.
  - The same fence at 60 degrees: PC vaulted 5/5 at 25 fps and stood on top 4/4 from 140 fps; with the fix it vaults
    at every rate.
  - A waist-high wooden fence (1410, 1.1 m) at 45 degrees: PC stood on top 9/9 at every rate. At 60 degrees PC stood on
    top 9/9 at 25 fps and 6/9 from 60 fps. With the fix it vaults 9/9 at every rate.
  - Head-on and at 30 degrees nothing changes, nor on the 1.5 m fences.
- **Frame-rate related:** partly. PC's outcome depends on the frame rate; with the fix it doesn't.

### A script's bike cop is an ordinary foot cop

- **Symptom:** a script creating a ped of type `PEDTYPE_COP` with the bike cop model lapdm1 got a normal foot cop of
  the area.
- **Cause:** `CRunningScript::GetCorrectPedModelIndexForEmergencyServiceType` maps lapdm1 to `COPTYPE_NORMAL` with the
  city cops.
- **Fix (from SilentPatch, MIT, by Silent; contributed there by Wesser):** lapdm1 maps to `COPTYPE_MOTORCYCLE`. The
  stock main.scm doesn't ask for it (its lapdm1 peds are mission peds), so it shows with other scripts.
- **Where:** `CRunningScript::GetCorrectPedModelIndexForEmergencyServiceType`, `src/Game/Control/script.cpp`.
- **PR / issue:** [#5039](https://github.com/Almamu/sa_modern/pull/5039) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading.
- **Frame-rate related:** no.

### Enemies are too accurate after the player was in a car

- **Symptom:** after CJ has driven a car, enemies hit him on foot from much farther away than before.
- **Cause:** `CWeapon::TargetWeaponRangeMultiplier` triples a shooter's weapon range against a ped in a car (not on a
  bike), and takes "in a car" from the ped's `m_pMyVehicle`. That pointer stays set to the last car after the ped gets
  out (`CTaskSimpleCarSetPedOut` clears only `bInVehicle`), so CJ on foot kept the in-car multiplier.
- **Fix (from SilentPatch, MIT, by Silent):** the ped counts as in a car only while `bInVehicle` is set.
- **Where:** `CWeapon::TargetWeaponRangeMultiplier`, `src/Game/Weapons/Weapon.cpp`.
- **PR / issue:** [#5041](https://github.com/Almamu/sa_modern/pull/5041) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A help box is hidden while a Mission Passed text shows

- **Symptom:** a help box printed at a mission's end, together with "Mission Passed", never shows: it times out unseen
  behind the big text.
- **Cause:** `CHud::DrawHelpText` draws a help box only while big message row `BIG_MESSAGE_COMPLETE` (Mission
  Passed/Failed) is empty, though the two don't overlap (the help box sits top left), and the box's display time runs
  on meanwhile.
- **Fix (from SilentPatch, MIT, by Silent):** that row no longer hides the help box; row `BIG_MESSAGE_5` and a garage
  message still do.
- **Where:** `CHud::DrawHelpText`, `src/Game/FrontEnd/hud.cpp`.
- **PR / issue:** [#5043](https://github.com/Almamu/sa_modern/pull/5043) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### An exploded car always loses its front left wheel

- **Symptom:** a blown-up car always threw its front left wheel, and the rear right wheel never came off; the car
  still sank on the side of a different, randomly picked wheel two times in three.
- **Cause:** `CDamageManager::FuckCarCompletely` marks a wheel missing with `GetRandomNumberInRange(0, 3)`, which is 0
  to 2 (never `REAR_RIGHT_WHEEL`), and the suspension drops that one, while `CAutomobile::BlowUpCar`,
  `BlowUpCarCutSceneNoExtras`, `CHeli::BlowUpCar` and `CPlane::BlowUpCar` spawn and hide `CAR_WHEEL_LF` whatever was
  picked.
- **Fix (from SilentPatch, MIT, by Silent):** the pick covers all four wheels, and the wheels marked missing (a rear
  one with its middle wheel) are the ones thrown off and hidden.
- **Where:** `CDamageManager::FuckCarCompletely`; `CAutomobile::BlowUpCar`, `BlowUpCarCutSceneNoExtras`,
  `CHeli::BlowUpCar`, `CPlane::BlowUpCar`, `src/Game/Vehicles/Automobile.cpp`, `src/Game/Vehicles/DamageMgr.cpp`,
  `src/Game/Vehicles/Heli.cpp`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5044](https://github.com/Almamu/sa_modern/pull/5044) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### CREATE_BIRDS makes no birds ("Ice Cold Killa")

- **Symptom:** no birds from the `CREATE_BIRDS` script command, as in "Ice Cold Killa".
- **Cause:** `CREATE_BIRDS`' handler converts its six float coordinates' bits as integers, so the birds are made
  millions of units away and removed.
- **Fix (from SilentPatch, MIT, by Silent):** the handler reads floats. (One of SYND4's two calls also has a wrong X
  in main.scm itself: a script fix, [sa_scm_sources#1](https://github.com/Almamu/sa_scm_sources/pull/1), under Script fixes.)
- **Where:** `CREATE_BIRDS`' handler, `src/Game/Control/script11.cpp`.
- **PR / issue:** [#5048](https://github.com/Almamu/sa_modern/pull/5048) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading and against the 1.0 main.scm's calls; not tried in game.
- **Frame-rate related:** no.

### Colliding cars are both damaged the same way

- **Symptom:** in a crash between two cars, the car that was hit is damaged on the same part as the car that hit it
  (ram a car's door with your bumper and its bumper is damaged, not its door).
- **Cause:** a collision point has a piece type for each of the two entities. `CPhysical::SetDamagedPieceRecord`, which
  records the piece `CAutomobile::VehicleDamage` then damages, took the first entity's piece for both of them.
- **Fix (from SilentPatch, MIT, by Silent):** the second entity's record (the one with the reversed normal) takes its
  own piece.
- **Where:** `CPhysical::SetDamagedPieceRecord`, `src/Game/Core/Physical.cpp`.
- **PR / issue:** [#5051](https://github.com/Almamu/sa_modern/pull/5051) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### Homies leave the player's group during riot-time missions

- **Symptom:** in "Los Desperados" and the other missions set during the riots, recruited gang members suddenly run off
  and leave CJ's group.
- **Cause:** during the riots `CPlane::DoPlaneGenerationAndRemoval` makes a police Maverick that may follow a ped near
  the player with its searchlight, and tells that ped to flee. A ped of a random group is told through its group; any
  other ped (not the player, a mission character or a cop) on its own. The player's group counts as a mission group, so
  a recruited homie got the second one, fled the helicopter and left the group.
- **Fix (from SilentPatch, MIT, by Silent):** while the player is on a mission, a mission group's ped isn't told to flee.
- **Where:** `CPlane::DoPlaneGenerationAndRemoval`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5059](https://github.com/Almamu/sa_modern/pull/5059) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A fixed vehicle's parts don't go back as they were

- **Symptom:** after a Pay 'n' Spray or a repair, parts the model has turned (Rumpo's front bumper, Bandito's moving
  part) were bent, the tow truck's and the tractor's hitch stopped swinging, the Rhino showed two extra wheels, a
  fixed plane's rudder, elevators and ailerons kept flapping; and a blown-up car's bumpers never swung loose.
- **Cause:** `CAutomobile::Fix` sets each node's rotation to none, resets bouncing panel 0 (the hitch) and 4 panels of
  the 3 there are (the fourth write lands in `ChassisDoor`), and shows every undamaged atomic, the Rhino's hidden
  middle wheels too; `CPlane::Fix` doesn't reset its bouncing panels; `CDamageManager::FuckCarCompletely` sets every
  panel intact right after damaging the bumpers.
- **Fix (from SilentPatch, MIT, by Silent):** the nodes take the model's own frames, the hitch (and the Vortex's panel
  0) is kept, the 3 panels are reset on cars and planes, the Rhino's middle wheels are hidden again, and the
  explosion's panel damage is kept.
- **Where:** `CAutomobile::Fix`, `CPlane::Fix`, `CDamageManager::FuckCarCompletely`,
  `src/Game/Vehicles/Automobile.cpp`, `src/Game/Vehicles/DamageMgr.cpp`, `src/Game/Vehicles/Planes.cpp`.
- **PR / issue:** [#5064](https://github.com/Almamu/sa_modern/pull/5064) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### CJ clones at gang roadblocks

- **Symptom:** some gang roadblocks in "End of the Line" are manned by copies of CJ.
- **Cause:** `CRoadBlocks::GenerateRoadBlockPedsForCar` picks a gang roadblock's ped model from the gangs with a
  strength in the current zone, starting from model 0, and gives up only when the pick fails (-1). In a zone with no
  gang the model stays 0, CJ's, so the peds are made as CJ.
- **Fix (from SilentPatch, MIT, by Silent):** with no gang model picked (0 or -1), no roadblock peds are made.
- **Where:** `CRoadBlocks::GenerateRoadBlockPedsForCar`, `src/Game/Control/roadblocks.cpp`.
- **PR / issue:** [#5066](https://github.com/Almamu/sa_modern/pull/5066) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### Cops hold one-handed guns like gangsters

- **Symptom:** a cop aiming a pistol holds it tilted, gangster style; dealers and criminals don't.
- **Cause:** `CTaskSimpleUseGun::SetMoveAnim` and `CTaskSimpleGunControl::ProcessPed` give the gang weapon stance
  (`ANIM_STD_GANG_WEAPON_IDLE`) to ped types `PEDTYPE_GANG1` to `PEDTYPE_GANG9` and `PEDTYPE_COP`.
- **Fix (from SilentPatch, MIT, by Silent; contributed there by iFarbod):** the stance goes to `PEDTYPE_GANG1` to
  `PEDTYPE_DEALER` (the ten gangs and the dealers) and `PEDTYPE_CRIMINAL`.
- **Where:** `CTaskSimpleUseGun::SetMoveAnim`, `CTaskSimpleGunControl::ProcessPed`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5071](https://github.com/Almamu/sa_modern/pull/5071) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### Securicars are very fragile against the player

- **Symptom:** a Securicar the player rams is wrecked far sooner than any other car.
- **Cause:** code left from GTA III in `CAutomobile::VehicleDamage` multiplies the health a Securicar loses in a
  collision by 7 when the other entity is the player's car (`STATUS_PLAYER`).
- **Fix (from SilentPatch, MIT, by Silent):** the multiplier is left out, so a Securicar takes the same damage as any
  other car.
- **Where:** `CAutomobile::VehicleDamage`, `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5072](https://github.com/Almamu/sa_modern/pull/5072) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** read in the source and compiled (cl 13 `--fixes` build); not watched in game.
- **Frame-rate related:** no.

### A New Game keeps what the last game left behind

- **Symptom:** starting a New Game (or loading) from a game in progress kept the girlfriends' "keep weapons after
  wasted/busted", free resprays and bombs, the ambulance and fire truck timers (so none came for as long as the old
  game had run), the mad driver timer, the "To stop Carl..." help already shown, and the stats' running counters
  (skills rose sooner).
- **Cause:** `CGame::ReInitGameObjectVariables` never set them again; the timers were in the old game's clock.
- **Fix (from SilentPatch, MIT, by Silent):** it sets them to their starting values first; a load then reads the saved
  ones back.
- **Where:** `CGame::ReInitGameObjectVariables`, `src/Game/Core/Game.cpp`.
- **PR / issue:** [#5073](https://github.com/Almamu/sa_modern/pull/5073) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### A New Game has no fire extinguishers, IPL car generators or stunt jumps

- **Symptom:** a New Game started from a game in progress had no fire extinguishers and other text-IPL pickups, no IPL
  car generators and no stunt jumps.
- **Cause:** they're read from the text IPL files once, at the first start, and a New Game clears them
  (`CPickups::ReInit`, `CStuntJumpManager::ShutdownForRestart`, `CTheCarGenerators::Init`) without reading them again.
- **Fix (from SilentPatch, MIT, by Silent):** `CFileLoader::LoadScene` keeps those lines and
  `CGame::ReInitGameObjectVariables` reads them again on a New Game; a load gets them from the save, as before.
- **Where:** `CFileLoader::LoadScene`, `CGame::ReInitGameObjectVariables`, `src/Game/Core/FileLoader_overlay.cpp`,
  `src/Game/Core/Game.cpp`.
- **PR / issue:** [#5080](https://github.com/Almamu/sa_modern/pull/5080) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The impound garages don't work

- **Symptom:** the player's last vehicle, vanished when a mission started, was never in the impound garage; aircraft
  and boats were impounded, pushing out the player's cars; being busted lost the car.
- **Cause:** clearing an area (missions, cutscenes, restarts) stored any vehicle the player had used in the nearest
  impound, helicopters, planes, trailers and boats included; a car the impound brought back while the player wasn't
  looking at the garage was removed at once by the traffic code (only hideouts were spared); and when busted the list
  of the player's vehicles was emptied just before the area clear that impounds them.
- **Fix (from SilentPatch, MIT, by Silent):** only cars and bikes are impounded, no car inside any garage is removed,
  and the busted restart keeps the list for the area clear.
- **Where:** `CWorld::ClearExcitingStuffFromArea`, `CWorld::ClearCarsFromArea`, `CCarCtrl::PossiblyRemoveVehicle`,
  `CGameLogic::Update`, `src/Game/Control/carctrl.cpp`, `src/Game/Control/gamelogic.cpp`, `src/Game/Core/World.cpp`.
- **PR / issue:** [#5086](https://github.com/Almamu/sa_modern/pull/5086) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); not checked in game.
- **Frame-rate related:** no.

### The Tug's tow bar doesn't work and artict3 trailers don't chain

- **Symptom:** the Tug didn't hook the baggage boxes or the stairs by its tow bar, and an artict3 trailer never took
  another trailer.
- **Cause:** `CAutomobile::GetTowBarPos` takes the Tug's tow bar from `misc_a`, which its model doesn't have (its hook
  is `misc_b`); `CTrailer::GetTowBarPos` gives no tow bar when a trailer looks for a tractor, though the artict3's
  model has a hook (`misc_b`) at its back.
- **Fix (from SilentPatch, MIT, by Silent):** a vehicle with no `misc_a` tows from its `misc_b`, and an artict3 gives
  its `misc_b` as its tow bar.
- **Where:** `CAutomobile::GetTowBarPos`, `CTrailer::GetTowBarPos`, `src/Game/Vehicles/Automobile.cpp`,
  `src/Game/Vehicles/Trailer.cpp`.
- **PR / issue:** [#5126](https://github.com/Almamu/sa_modern/pull/5126) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; frame names read from the install's `gta3.img`;
  not tried in game.
- **Frame-rate related:** no.

### The firela's ladder can't be raised

- **Symptom:** the firela (the fire truck with a ladder) never moved its ladder.
- **Cause:** `CAutomobile::UpdateMovingCollision` and `PreRender` handle the firela's ladder, but
  `CAutomobile::ProcessControl` never calls `UpdateMovingCollision` for it, and the follow camera takes the stick's up
  and down for itself.
- **Fix (from SilentPatch, MIT, by Silent):** `ProcessControl` calls it for the firela (the right stick down, or Num2,
  raises the ladder), and the camera leaves the stick's up and down to the ladder, as for the other vehicles with
  moving parts.
- **Where:** `CAutomobile::ProcessControl`, the follow camera, `src/Game/Core/Camera.cpp`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5128](https://github.com/Almamu/sa_modern/pull/5128) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13) and the Linux port; not tried in game.
- **Frame-rate related:** no.

### Only one or two of the bike school's three prize bikes appear

- **Symptom:** with gold in all six Las Venturas bike school tests, three bikes (Freeway, FCR-900, NRG-500) should stand
  outside the school. Only one did; after leaving and coming back, or a restart, one or two, never all three.
- **Cause:** the three car generators (`initial.sc`) stand side by side, 1.6 and 1.9 units apart.
  `CCarGenerator::CheckForBlockage` takes a vehicle as in the way when the two bounding spheres meet, seen from above,
  and a bike's sphere reaches 1.0-1.4 units out, so the first bike made blocks its neighbour. A blocked generator then
  waits until the player has left its range; back in range the first generator to run makes its bike and blocks the
  next again. The test also ran before the model was asked for, and with no model loaded there is no collision box:
  anything within 2 units blocked it.
- **Fix:** a vehicle the spheres find blocks only when its collision box, seen from above, overlaps the new vehicle's
  (with a quarter unit of room around each); peds keep the sphere test. The model is asked for first, and the test is
  made once it has loaded.
- **Where:** `CCarGenerator::CheckForBlockage`, `CCarGenerator::DoInternalProcessing`, `src/Game/Vehicles/cargen.cpp`.
- **PR / issue:** [#5760](https://github.com/Almamu/sa_modern/pull/5760) /
  [#5743](https://github.com/Almamu/sa_modern/issues/5743).
- **Verified:** the x86-64 Linux port, a new game with the three generators switched on as the school's script does,
  the player sent away and back twice: before 1, 1 and 2 bikes, after 3, 3 and 3, at 30 and 144 fps.
- **Frame-rate related:** no.

![bike school prizes, before / after, 30 fps](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5743/bike-school-prizes-30fps.png)

### A police heli shot down flies away on fire when the wanted level is cleared

- **Symptom:** shoot down a police helicopter and enter AEZAKMI (or lose the wanted level) before it hits the ground:
  it stops falling, climbs and flies off still burning, and never crashes or explodes. A heli shot down while it's
  already leaving does the same.
- **Cause:** a heli that's been shot down isn't wrecked yet. `CHeli::BlowUpCar` gives it `MISSION_HELI_CRASH_AND_BURN`
  and health 0, and it blows up when it lands (`CAutomobile::ProcessControl`). `CHeli::UpdateHelis` sends away every
  random heli over the number the wanted level asks for, and it skipped only the helis already flying away. So the falling heli got
  `MISSION_HELI_FLY_AWAY_FROM_PLAYER` and a 100 m fly-away height.
- **Fix:** a heli on `MISSION_HELI_CRASH_AND_BURN` keeps its mission and isn't counted against the helis wanted. A live
  heli leaves as before. News helis get the same fix.
- **Where:** `CHeli::UpdateHelis`, `src/Game/Vehicles/Heli.cpp`.
- **PR / issue:** [#5836](https://github.com/Almamu/sa_modern/pull/5836) /
  [#5831](https://github.com/Almamu/sa_modern/issues/5831).
- **Verified:** the x86-64 Linux port, headless at Los Santos airport, 30 fps, with wanted level 3. Shot down then
  AEZAKMI during the fall: before, it climbed from 22 m to 94 m on fire; after, it crashed and blew up on the runway.
  AEZAKMI then shot down while leaving: before, it climbed to 89 m; after, it crashed and blew up.
- **Frame-rate related:** no.

![police heli shot down, AEZAKMI during the fall, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5831/heli-fall-aezakmi-frames.jpg)

Videos (BEFORE on top): [shot down, then AEZAKMI during the fall](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5831/heli-fall-aezakmi.mp4) ·
[AEZAKMI, then shot down while leaving](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5831/heli-leave-aezakmi.mp4)

### Traffic Variety: fewer clones on the streets (an option, off by default)

- **Symptom:** the random traffic is made of a handful of models, the same car three times in a row; worst on
  arriving somewhere, and with the player's own model when it belongs to the zone ([#5807](https://github.com/Almamu/sa_modern/issues/5807)).
  Not memory: since #5705, #5708 and #5779 the budget holds every vehicle model.
- **Cause:** how PC chooses. `CStreaming::StreamVehiclesAndPeds` streams in one new model of the zone's every 350
  frames (14 s), plus one every 64 frames only while fewer than 3 are loaded, so the first minute in a zone has 6 to 9
  of its models. `CLoadedCarGroup::PickRandomCar` then picks by `vehicles.ide`'s frequency alone, whatever is on the
  road, up to 3 references a model, which counts only cars with a model instance: at long spawn distances up to 11
  cars of one model were within 120 m. The player's model isn't favoured by the code, but it stays loaded while he
  drives it.
- **Change:** Display > Other's Traffic Variety row (sa.ini `[Game] TrafficVariety`; Off, PC's, by default; it applies at once). A new model of the zone's every
  second while fewer than 16 are loaded, then every 5 s with the zone's most used model that has no car in the world let
  go; each random civilian car's model is picked by its frequency divided by the square of one more than its copies in
  the world, the player's vehicle counting as 4. Models still come only from the zone's car groups (`cargrp.dat`, by
  `popcycle.dat`'s percentages); gangs', dealers', cops' and parked cars are PC's.
- **Where:** `CStreaming::StreamVarietyCar`, `SetTrafficVariety` and `StreamVehiclesAndPeds` (`src/Game/Renderer/streaming.cpp`), the row in `src/Game/FrontEnd/Menus.cpp` (label FED_TRV, sa_data_files#24),
  `CLoadedCarGroup::PickVariedCar` (`src/Game/Peds/Population.cpp`), `CCarCtrl::ChooseModel`
  (`src/Game/Control/carctrl.cpp`).
- **PR / issue:** [#5833](https://github.com/Almamu/sa_modern/pull/5833) /
  [#5807](https://github.com/Almamu/sa_modern/issues/5807).
- **Verified:** the x86-64 Linux port, a test hook driving the player's car on the AI's autopilot for 3 minutes at
  noon in LS, SF and LV, off and on, counting the random cars within 120 m each second. Models seen: 17/18/19 off,
  29/30/38 on; the first minute's most common model 31%/28%/27% off, 13%/16%/10% on. At Car Spawn Distance 200%: up
  to 11 of one model off, at most 3 of one civilian model on. No frame over 50 ms either way; the 16 models are about
  4 MB.
- **Frame-rate related:** no (streaming's frame counts are #5709's 40 ms steps).

![BEFORE / AFTER: the menu row, both styles](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5807/5807-menu-row.jpg)
![BEFORE / AFTER: LS drive frames](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5807/5807-ls-drive-frames.jpg)
![BEFORE / AFTER chart, spawn distance 100%](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5807/5807-chart-100.png)
![BEFORE / AFTER chart, spawn distance 200%](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5807/5807-chart-200.png)

Video (BEFORE on top): [a minute of driving in Los Santos](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5807/5807-ls-drive.mp4)

### Keep Traffic When Turning: the street behind the camera stays (an option, off by default)

- **Symptom:** turn the camera away with the mouse or the pad for more than 3 or 4 seconds, then turn back, and the
  street is different: the car you were following is gone and the people have changed ([#5851](https://github.com/Almamu/sa_modern/issues/5851)).
  The look-behind button never did it.
- **Cause:** how PC removes traffic:
  - `CCarCtrl::PossiblyRemoveVehicle` gives a random car the full removal range, 170 m, only while it's on screen or was
    drawn in the last 3 s (each vehicle's `Render` sets `now + 3000`). Otherwise the range is 45 m.
  - `CPopulation::ManagePed` removes a random ped past 25 m once it's off screen and hasn't been seen for 4 s (a cop:
    10 s).
  - New ones are then made out of view: cars at 38 m, peds at 15-25 m.
- **Change:** a Display > Other row, Keep Traffic When Turning (sa.ini `[Game] KeepTrafficWhenTurning`; Off, PC's, by
  default; it applies at once). With it on:
  - a car or ped seen on screen keeps the full range for 20 s;
  - a later keep time (a set piece's, a roadblock's, a criminal's) is never shortened;
  - once the player moves away from something (faster than 5 m/s, and it's behind his direction of travel), only PC's
    keep counts, so the traffic he drives past doesn't hold the count behind him.
  The counts stay capped as on PC.
- **Where:** `CCarCtrl::KeepSeenEntity`, `IsKeepLeftBehind`, `PossiblyRemoveVehicle` (`src/Game/Control/carctrl.cpp`),
  the vehicles' `Render`, `CPopulation::ManagePed` (`src/Game/Peds/Population.cpp`), and the row in
  `src/Game/FrontEnd/Menus.cpp` (label FED_KTR, sa_data_files#25).
- **PR / issue:** [#5853](https://github.com/Almamu/sa_modern/pull/5853) /
  [#5851](https://github.com/Almamu/sa_modern/issues/5851).
- **Verified:** the x86-64 Linux port, headless, with the player on foot under a fixed camera turned 180° and back, in SF
  and LV, 3 runs each. At 1x spawn distance, the cars seen past 45 m that were still there after a 3 / 6 / 12 s
  look-away:
  - PC: 31% / 15% / 3% of the cars, 89% / 12% / 4% of the peds;
  - on: 99% / 93% / 87% of the cars, 89% / 80% / 81% of the peds.

  At 3x spawn distance PC already kept 61-89% of the cars; with it on, 100%. Driving on the autopilot, the on-screen
  cars and the spawn rates stay PC's within the runs' spread, and the pools' peaks stay well under their limits.
- **Frame-rate related:** no (the keep times are milliseconds of game time).

![BEFORE / AFTER: an LV look-away, frames](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5851/5851-look-away-frames.jpg)
![the menu row, both styles](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5851/5851-menu-row.jpg)

Video (BEFORE left): [a 6 s look-away in Las Venturas](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5851/5851-look-away.mp4)

### A ped near a Pay 'n' Spray can't die

- **Symptom:** punch a ped so it fights CJ, then drive into a Pay 'n' Spray while it's near the door and get resprayed.
  Hit it afterwards: its health goes to 0, but it doesn't die. It keeps walking and fighting, and nothing hurts it any
  more. The original PC 1.0 exe does it too.
- **Cause:** PC queued a new script command every frame for such a ped, from two places:
  - `CWorld::CallOffChaseForAreaSectorListPeds` queues a stand-still for peds after CJ near the garage, each frame the
    garage closes, stays shut, or waits with CJ's car by its door.
  - `CPlayerPed::KeepAreaAroundPlayerClear` queues a flee each frame CJ's controls are off. It checked only the first
    queued script command for one.

  A script command stays queued for as long as the ped lives, and it isn't taken while the fight's damage event outranks
  it. So 16 frames filled the ped's 16-slot event group for good. Every later event was dropped, the damage that should
  have killed it among them.
- **Fix:** both queue their command only when one with the same task isn't already queued. The one that is queued is
  still taken once the fight is over.
- **Where:** `CWorld::CallOffChaseForAreaSectorListPeds` (`src/Game/Core/World.cpp`),
  `CPlayerPed::KeepAreaAroundPlayerClear` (`src/Game/Peds/PlayerPed.cpp`),
  `CPedIntelligence::HasScriptCommandOfTaskType` (`src/Game/Peds/PedIntelligence.h`).
- **PR / issue:** [#5843](https://github.com/Almamu/sa_modern/pull/5843) /
  [#5840](https://github.com/Almamu/sa_modern/issues/5840).
- **Verified:** first a live dump of the event group in the user's own game, then the x86-64 Linux port headless at the
  Idlewood Pay 'n' Spray (punch, a fight with CJ, the respray, four punches). Before, 16 queued script commands, all
  four damage events dropped, and the ped alive at 0 health. After, at most 3 queued events, and the fourth punch kills
  it.
- **Frame-rate related:** no (the queue fills in 16 frames at any frame rate).

![undying ped near a Pay 'n' Spray, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5840/undying-ped-pns-frames.jpg)

Video (BEFORE on top): [undying-ped-pns.mp4](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5840/undying-ped-pns.mp4)

---

### The lowrider minigames' car can be driven away after a pause

- **Symptom:** in the lowrider bounce minigames (the lowrider meet's challenge, LOWGAME, and the contest in "Cesar
  Vialpando", SWEET6) the car should stay put while you bounce it to the beat. After a trip to the pause menu, the
  accelerate key or button drives it out of the dance. The same goes for the other missions that hold the player's car
  this way (the driving school, desert2, desert5, doc2, smoke1, syn4, the bike and boat schools). Android does it too.
- **Cause:** the scripts hold the car with `APPLY_BRAKES_TO_PLAYERS_CAR player1 ON`, set once, which sets
  `CPad::bApplyBrakes` (`CAutomobile::ProcessControlInputs`: full brake, handbrake, no gas). `CPad::Clear` cleared it
  on every call, even with `bOkToClearTheDisableFlag` false, the call that keeps the script's control flags. The pause
  menu makes that call when it opens and when it closes, and so do the window's focus change and a cutscene's end. The
  script never sets it again.
- **Fix:** `bApplyBrakes` is cleared only with the script's other control flags (`Clear(true, ...)`: a new game, a
  load), and by a mission's end (`CMissionCleanup::Process`, as before). No script change.
- **Where:** `CPad::Clear` (`src/Game/Core/Pad.cpp`).
- **PR / issue:** [#5848](https://github.com/Almamu/sa_modern/pull/5848) /
  [#5846](https://github.com/Almamu/sa_modern/issues/5846).
- **Verified:** the x86-64 Linux port, headless, in LOWGAME's dance at the lowrider meet: pause, W held in the menu,
  unpause, W pressed again. Before, `bApplyBrakes` was 0 after the pause and the car slid about 4 m with its wheels
  spinning. After, it stays 1 and the car doesn't move (0.00 m).
- **Frame-rate related:** no.

![lowrider minigame after a pause, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5846/lowrider-pause-frames.jpg)

Video (BEFORE on top): [lowrider-pause-before-after.mp4](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5846/lowrider-pause-before-after.mp4)

---

### Recruited homies get into a car locked to CJ (the Life's a Beach van exploit)

- **Symptom:** CJ's recruited gang members get into a car that is locked to the player. In Life's a Beach the sound
  van is `CARLOCK_LOCKOUT_PLAYER_ONLY` until the DJ gets in, but if CJ tries its door with homies in tow, they open the
  van's doors and climb in. It's a known exploit.
- **Cause:** `CTaskComplexEnterCar::CreateFirstSubTask` sends the group `EVENT_LEADER_ENTERED_CAR_AS_DRIVER` as soon
  as CJ starts to enter, before any lock is tested. The followers (`CTaskComplexEnterCarAsPassengerWait`) wait only
  until he stops walking to the door, then go in as passengers. When the lock turns CJ away
  (`TASK_SIMPLE_CAR_OPEN_LOCKED_DOOR_FROM_OUTSIDE`), nothing tells the group. `CVehicle::CanPedOpenLocks` lets any
  non-player through `LOCKOUT_PLAYER_ONLY`, which is how the mission's DJ gets in, so the homies do too.
- **Fix:** when the lock refuses a driver who leads a group, the group gets `EVENT_LEADER_QUIT_ENTERING_CAR_AS_DRIVER`.
  This is the event PC already sends when the player walks away mid-entry, so the followers stand down and any already
  inside get out. `CanPedOpenLocks` is unchanged: mission peds and scripted entries still get into player-locked cars,
  and unlocked cars behave as before.
- **Where:** `CTaskComplexEnterCar::CreateNextSubTask_AfterSimpleCarAlign` (`src/Game/Task/TaskCar.cpp`).
- **PR / issue:** [#5850](https://github.com/Almamu/sa_modern/pull/5850) /
  [#5849](https://github.com/Almamu/sa_modern/issues/5849).
- **Verified:** the x86-64 Linux port, headless. In Life's a Beach (CJ by the sound van with a recruited homie) and on
  Grove Street (a Pony locked to the player, one or two homies), before the fix a homie opened a door and sat in the
  van in every run. After it, they stay out. Unlocked cars (CJ and the homie get in) and fully locked cars (nobody
  gets in) behave the same before and after.
- **Frame-rate related:** no.

![homies and the locked sound van, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5849/before-after.png)

---

### Passengers told to get out of a car all leave at once

- **Symptom:** when the car AI tells a car's occupants to get out (police cars blocking or ramming CJ, police
  abandoning their cars, parked or parking cars), every passenger starts climbing out on the same frame.
- **Cause:** `CCarAI::TellOccupantsToLeaveCar` adds up a delay for each passenger (100 ms, then a random 200-400 ms
  more each) but gives every `CTaskComplexLeaveCar` a delay of 0.
- **Fix:** each passenger's task gets its delay, so they get out one after another. The driver still leaves at once,
  and occupants with `CTaskComplexCopInCar` are unchanged.
- **Where:** `CCarAI::TellOccupantsToLeaveCar` (`src/Game/Control/carai.cpp`).
- **PR / issue:** [#5936](https://github.com/Almamu/sa_modern/pull/5936) /
  [#5890](https://github.com/Almamu/sa_modern/issues/5890).
- **Verified:** x86-64 Linux port, headless: a Greenwood with a driver and three passengers told to leave. Before, they
  got out at +1545, +1545, +1878 and +1878 ms (in pairs). After, at +1644, +1876, +2205 and +2322 ms.
- **Frame-rate related:** no (the delay is in milliseconds of game time).

![leaving the car, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5890/5890-leave-car-before-after.jpg)

---

### A crash doesn't end a wheelie or stoppie with one wheel line down

- **Symptom:** during a bike's wheelie or stoppie, a crash doesn't stop the counter while the first suspension line of
  the wheel on the ground is down, so the longest wheelie/stoppie stats and main.scm's wheelie bonus carry on through
  a collision.
- **Cause:** `CPlayerInfo::Process` tests `[2] down || [3] down && no damage impulse`, so with C++'s precedence the
  damage test applies to the second line only (the stoppie's has the same form with lines 0 and 1).
- **Fix:** `([2] down || [3] down) && no damage impulse`, as Android has: a crash ends the wheelie or stoppie, after the
  code's 0.5 s grace time, whichever line is down.
- **Where:** `CPlayerInfo::Process` (`src/Game/Core/player.cpp`).
- **PR / issue:** [#5937](https://github.com/Almamu/sa_modern/pull/5937) /
  [#5898](https://github.com/Almamu/sa_modern/issues/5898).
- **Verified:** x86-64 Linux port, headless: a PCJ-600 held in a wheelie with a crash from +7.0 to +8.5 s. Before, one
  wheelie of 13.0 s through the crash. After, it ends at 6.0 s and a new one of 5.5 s follows.
- **Frame-rate related:** no.

![wheelie through a crash, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5898/5898-wheelie-crash-before-after.png)

---

### Running and long-reach melee attacks never get their extra reach

- **Symptom:** the running punch, kick and weapon swings (and a few standing attacks: kickboxing's and KICK_STD's
  second, the chainsaw's, the bat's ground attack) reach no further than the standing ones, though melee.dat gives
  them long hit levels.
- **Cause:** `CTaskSimpleFight::GetHitLevel` tests the first character for H, L and G, then compares it with the
  multi-character constants `'HL'`, `'LL'` and `'GL'`, which a char never equals. Every long level was read as its
  short one, so `FightStrike`'s long-level code never ran.
- **Fix:** "HL", "LL" and "GL" are compared as whole strings first. The 17 attacks get half their radius more in the
  test against peds and a second sweep 1.5 radii further on. Their strike points are the same, because melee.dat's
  long offsets equal the short ones.
- **Where:** `CTaskSimpleFight::GetHitLevel` (`src/Game/Core/Init_overlay.cpp`).
- **PR / issue:** [#5938](https://github.com/Almamu/sa_modern/pull/5938) /
  [#5901](https://github.com/Almamu/sa_modern/issues/5901).
- **Verified:** x86-64 Linux port, headless: the fist's running attack struck at a ped 1.0-2.4 m ahead hit up to 1.2 m
  before and up to 1.8 m after.
- **Frame-rate related:** no.

![running punch at 1.4, 1.6 and 1.8 m, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5901/5901-running-punch-reach-before-after.jpg)

---

### Aircraft canopies' swing code has no Y axis

- **Symptom:** none in play. `CDoor::Process` and `ProcessImpact` work out a door's push from the vehicle's motion
  only for doors on the X and Z axes. The canopies of the Hunter, Hydra, Rustler, Cropduster, Stuntplane and Shamal
  are on Y, so for them the push was read from an uninitialised variable. `CPlane` and `CHeli` skip
  `CAutomobile::PreRender`, the only caller, so the code never runs for them.
- **Fix:** a `DOOR_AXIS_Y` case like the other two (the direction turned about Y, the cross product's `.y`).
- **Where:** `CDoor::Process` and `CDoor::ProcessImpact` (`src/Game/Vehicles/door.cpp`).
- **PR / issue:** [#5939](https://github.com/Almamu/sa_modern/pull/5939) /
  [#5917](https://github.com/Almamu/sa_modern/issues/5917).
- **Verified:** a unit-level check in a headless run: `Process` called on a Hydra's canopy pushed sideways gave no
  angular velocity before and 0.0014-0.0045 a frame after.
- **Frame-rate related:** no.

![CDoor::Process on a Y-axis door, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5917/5917-canopy-before-after.png)

---

### Gang leaders standing away from the ped paths never wander off

- **Symptom:** a gang group whose leader stands still away from the ped paths (on open ground, in a yard) stays where
  it is, apart from the leader's occasional 5% "wander anyway" roll.
- **Cause:** `CTaskComplexGangLeader::ControlSubTask` tests `CTimer::m_FrameCounter & 0xf == 0`, which C++ reads as
  `m_FrameCounter & (0xf == 0)`: always false. So the "no ped node within 2 m: go for a wander" block never runs.
- **Fix:** the test is made once every 640 ms of game time (16 frames at PC's 25 fps, `CTimer::IsNewStep`). Such a
  leader starts a gang wander for 20-60 s, then stops again once at a node.
- **Where:** `CTaskComplexGangLeader::ControlSubTask` (`src/Game/Task/TaskGangs.cpp`).
- **PR / issue:** [#5940](https://github.com/Almamu/sa_modern/pull/5940) /
  [#5891](https://github.com/Almamu/sa_modern/issues/5891).
- **Verified:** x86-64 Linux port, headless: a Grove gang of four placed on Grove Street's open ground, no ped node
  within 2 m. Before, the leader was 0.2 m from his start after 30 s. After, he was 30.9 m away with the gang following.
- **Frame-rate related:** no (the test steps on the game clock).

![gang leader away from the paths, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5891/5891-gang-leader-wander-before-after.jpg)

---

### A link-to-pair entry exit can link to a disabled pair

- **Symptom:** none with the stock files once the data and script halves are in. In the code, a link-to-pair entry exit
  (a burglary house's door, streamed in as a 2dfx) links to the first entry exit of its name, enabled or not. PC then
  works around that by switching the new door off when its pair is off.
- **Cause:** `CEntryExitManager::GetEntryExitIndex` takes its flag masks as bytes, so `LinkEntryExit`'s
  `EEFLAG_ENABLED` (0x4000) is cut to 0.
- **Fix:**
  - The masks are 16 bits (Android's), so a door links only to an enabled pair. `CEntity::CreateEffects`' workaround,
    which can no longer fire, is gone.
  - `CEntryExitManager::Load` takes the burglary-house bit from the data, not from the save. A save stores every
    entry exit's flags word, so an old save would bring back VGHSM2's 4096.
  - The data half: VGHSM2's inside loses its stray 4096 ([sa_data_files#28](https://github.com/Almamu/sa_data_files/pull/28),
    [Data fixes](Fixes-Data)).
  - The script half: OG Loc no longer switches LAHS1A off and on
    ([sa_scm_sources#32](https://github.com/Almamu/sa_scm_sources/pull/32), [Script fixes](Fixes-Script)).
  - Without the data half, VGHSM2's doors would find their inside off by day; without the script half, LAHS1A's doors
    streamed in during OG Loc would find it off. Either way those doors would lead nowhere.
- **Where:** `GetEntryExitIndex`, `LinkEntryExit` (`src/Game/Control/entryexits.cpp`), `CEntity::CreateEffects`
  (`src/Game/Core/Entity.cpp`), `CEntryExitManager::Load` (`src/Game/SaveLoad/savegame_overlay.cpp`).
- **PR / issue:** [#5942](https://github.com/Almamu/sa_modern/pull/5942) /
  [#5900](https://github.com/Almamu/sa_modern/issues/5900).
- **Verified:** headless x86-64 port, a new-game save made on main. With this fix, VGHSM2's inside loads on, all 8
  VGHSM2 and 11 LAHS1A doors near the test houses link by day and in a burglary, and CJ walks into both houses, as
  on main. The controls (the code alone with stock data, or with OG Loc's old switch) leave those doors unlinked.
  `save-roundtrip.py` codec and full pass; `tests/saves/full.txt`'s ENTRYEXIT changes by VGHSM2's one flag byte.
- **Frame-rate related:** no.

![burglary doors, before / after](https://raw.githubusercontent.com/wiki/Almamu/sa_modern/images/5900/5900-burglary-doors-before-after.jpg)

---

[← Back to Fixes](Fixes)
