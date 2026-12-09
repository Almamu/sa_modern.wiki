[← Back to Fixes](Fixes)

## Audio

**Contents (15 entries)**

- [A user track at another sample rate stays silent](#a-user-track-at-another-sample-rate-stays-silent)
- [The MP3 player goes silent after a play mode change](#the-mp3-player-goes-silent-after-a-play-mode-change)
- [WAV user tracks swap channels or stop early](#wav-user-tracks-swap-channels-or-stop-early)
- [MP3 user tracks don't play without QuickTime](#mp3-user-tracks-dont-play-without-quicktime)
- [Missing voices and misfiled speech lines](#missing-voices-and-misfiled-speech-lines)
- [Peds never talk about the weather; CJ can't answer; gangsters don't reply to "where you from"](#peds-never-talk-about-the-weather-cj-cant-answer-gangsters-dont-reply-to-where-you-from)
- [Speech said by the wrong ped, at the wrong time or not at all: fleeing criminals, after sex, crashes, drugged homies](#speech-said-by-the-wrong-ped-at-the-wrong-time-or-not-at-all-fleeing-criminals-after-sex-crashes-drugged-homies)
- [The lowrider and dance minigames' first arrows run early, are judged missed and come back](#the-lowrider-and-dance-minigames-first-arrows-run-early-are-judged-missed-and-come-back)
- [The beat minigames judge a press on the beat as on it, with slightly wider windows (behaviour change by request)](#the-beat-minigames-judge-a-press-on-the-beat-as-on-it-with-slightly-wider-windows-behaviour-change-by-request)
- [The police scanner names Temple and Queens wrong](#the-police-scanner-names-temple-and-queens-wrong)
- [CJ's chase quotes at 1 star; cops' surrender and cover lines](#cjs-chase-quotes-at-1-star-cops-surrender-and-cover-lines)
- [Sprayed and gassed peds' pain line](#sprayed-and-gassed-peds-pain-line)
- [CJ's shooting lines on mouse and keyboard](#cjs-shooting-lines-on-mouse-and-keyboard)
- [Passengers comment on running peds over, not on pushing them](#passengers-comment-on-running-peds-over-not-on-pushing-them)
- [Good Citizen Bonus](#good-citizen-bonus)

---

### A user track at another sample rate stays silent

- **Symptom:** in the MP3 player (user tracks), a track at a different sample rate from the one before never plays:
  the player stays silent on it.
- **Cause:** `CAEStreamingChannel::Service` stops the buffer with a 35 ms smooth fade before switching, and the fade
  ends after the next track's `Play`, so it stops the new track.
- **Fix:** the fade is cancelled and the buffer (which only holds silence then) is stopped at once.
- **Where:** `CAEStreamingChannel::Service`, `src/Game/Audio/AEStreamingChannel.cpp`.
- **PR / issue:** [#4704](https://github.com/Almamu/sa_modern/pull/4704) /
  [#4696](https://github.com/Almamu/sa_modern/issues/4696).
- **Verified:** headless Linux build recording the audio output, with test tones at 44100, 22050 and 48000 Hz: before,
  22050 to 48000 went silent for good; after, 48 of 48 rate changes played the next track in full.
- **Frame-rate related:** no.

### The MP3 player goes silent after a play mode change

- **Symptom:** after changing the user track play mode (to or from sequential), the MP3 player can restart the track
  or go silent.
- **Cause:** when the play mode change and a track concatenation are handled in the same frame,
  `CAERadioTrackManager::CheckForTrackConcatenation` queues from the third track ID, leaving no next track. The stream
  thread prepares the playing track again, and the radio never plays it.
- **Fix:** the concatenation queues from the next track again.
- **Where:** `CAERadioTrackManager::CheckForTrackConcatenation`, `src/Game/Audio/AERadioTrackManager.cpp`.
- **PR / issue:** [#4705](https://github.com/Almamu/sa_modern/pull/4705) /
  [#4697](https://github.com/Almamu/sa_modern/issues/4697).
- **Verified:** headless Linux build: from Audio Setup, 13 of 24 runs went wrong without the fix and 0 of 54 with it;
  from a car's radio, both runs that hit the case stalled without the fix and none of 4 with it.
- **Frame-rate related:** no.

### WAV user tracks swap channels or stop early

- **Symptom:** a WAV user track can play with its left and right channels swapped, and the track after it can stop
  after about 4.5 seconds.
- **Cause:** `CAEWaveDecoder::SetCursor` rounds a seek to a whole 16-bit sample instead of a whole stereo frame, so
  half the start offsets land in the middle of a frame. A track concatenated after it in the same read comes up 2 bytes
  short, which is taken for the stream's end.
- **Fix:** the position moves back to the start of its stereo frame.
- **Where:** `CAEWaveDecoder::SetCursor`, `src/Game/Audio/AEWaveDecoder.cpp`.
- **PR / issue:** [#4706](https://github.com/Almamu/sa_modern/pull/4706) /
  [#4702](https://github.com/Almamu/sa_modern/issues/4702).
- **Verified:** headless Linux build with an Ogg and a WAV track: before, 2 of 16 runs came up short and starved;
  after, 0 of 24.
- **Frame-rate related:** no.

### MP3 user tracks don't play without QuickTime

- **Symptom:** with QuickTime not installed and the automatic media scan on, `.mp3` user tracks are skipped. A scan
  started from the menu makes them play.
- **Cause:** without QuickTime, `InitializeUtrax` moves `.mp3` to Windows Media. But the automatic scan at start-up
  runs before `InitializeUtrax`, so it records each `.mp3` as a QuickTime file, and `CreateDecoder` refuses it.
- **Fix:** when QuickTime isn't there, `CreateDecoder` takes a QuickTime-typed track's type again from its extension:
  `.mp3` goes to Windows Media; `.aac`, `.m4a` and `.mov` are still refused.
- **Where:** `CUserTracksStuff::CreateDecoder`, `src/Game/Audio/AEUserRadioTrackManager.cpp`.
- **PR / issue:** [#4859](https://github.com/Almamu/sa_modern/pull/4859) /
  [#4857](https://github.com/Almamu/sa_modern/issues/4857).
- **Verified:** on Windows 11 with the VS2025 Normal Win32 exe: before, silence with the automatic scan; after, the
  `.mp3` plays (and alternates with a `.wma`).
- **Frame-rate related:** no.

### Missing voices and misfiled speech lines

- **Symptom:** BMYPIMP, WMYSGRD and Maccer never speak; SBFYSTR and SWFYSTR speak with other models' voices; VBFYST2
  lacks most of her lines; VWMOTR1 doesn't react to being mugged; barbers, tattooists and AmmuNation don't react when
  spooked; girlfriends and shopkeepers never use their conversation lines; gangs never taunt the Vagos, Triads, Rifa or
  Da Nang Boys, nor CJ when attacking him; CJ's lines for jacking a woman's car, FAM3's reaction to being attacked and
  LAPDM1's arrest lines are never heard; CJ never cheers after taking a district in a gang war.
- **Cause:** peds.ide and the game's voice table spell two voices differently (`VOICE_GEN_BMYPI`/`BYMPI`,
  `WMYSGRAD`/`WMYSGRD`); peds.ide gives SBFYSTR and SWFYSTR the SBFYST and SWFYST voices; the special-ped voice table
  names Maccer "macca" (the model is maccer); the ped types' speech tables file lines under misspelt or wrong contexts
  (`CONTEXT_GEN_CHA`, `MUGGING`, `CONTEXT_GFD_SHOOT_GENERIC`, `CONTEXT_PLY_JACKING_CAR_FEMALE`,
  `CONTEXT_GNG_ATTACK_PLAYER_LIKE`, `CONTEXT_EMG_ARREST_CRIMINAL`, ...); the global-to-specific context table leaves
  eighteen girlfriend/shopkeeper contexts and three gang taunts unmapped; `DoGangAbuseSpeech` has no Vagos case and
  `DoGangAttackSpeech` no line for the player; `CGangWars::CheerVictory` gives CJ's turf cheers to a gang member, tests
  the zones' info labels instead of their text labels, and the cheers are mapped for no ped type.
- **Fix (from SilentPatch, MIT, by Silent):** peds.ide's voice names (BMYPIMP, WMYSGRD, SBFYSTR, SWFYSTR) are now a
  [data fix](Fixes-Data#pedside-gives-four-models-wrong-or-no-voices-data-fix) in the shipped file (until
  [#5545](https://github.com/Almamu/sa_modern/pull/5545), `GetVoice` took both spellings and the S*FYSTR line was
  corrected as it was loaded); the special entry is "maccer"; at start-up the misfiled lines move to the right contexts and the missing
  mappings are added (only where empty); the Vagos taunt and the attack taunt at CJ are added; CJ says the turf
  cheer, chosen by the text label.
- **Where:** `CAEPedSpeechAudioEntity::GetVoice`, `FixSpeechLookups` (`AEPedSpeechAudioEntity.cpp`),
  `AEPedSpeechAudioEntityData.inl`, `CFileLoader::LoadPedObject` (`FileLoader_overlay.cpp`),
  `CTaskComplexGangLeader::DoGangAbuseSpeech` and `DoGangAttackSpeech` (`TaskGangs.cpp`), `CGangWars::CheerVictory`
  (`gangwars.cpp`).
- **PR / issue:** [#5102](https://github.com/Almamu/sa_modern/pull/5102) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** headless probe (Linux port, fixes on and off): the models' voice ids, the moved table entries, the new
  mappings and Maccer's entry change as described; the taunts and turf cheers by reading; nothing heard (no audio output).
- **Frame-rate related:** no.

### Peds never talk about the weather; CJ can't answer; gangsters don't reply to "where you from"

- **Symptom:** pedestrians never open a conversation about the weather; agreeing with a complaint about it gets a
  dismissal line; CJ's weather replies are silent in most moods; a gangster asking "where you from" never answers
  CJ's yes.
- **Cause:** `CPedToPlayerConversations::Update` picks the topic with an exclusive top that leaves the weather out; the
  yes to a negative opening uses the dismissal contexts; CJ's weather replies exist only in his CD and CF moods, which
  no mood falls back to; a yes to "where you from" ends the conversation before the gang's recorded reply.
- **Fix (from SilentPatch, MIT, by Silent):** the weather is in the range; agreeing says the weather reply; CJ's two
  weather replies fall back to the CD mood; the "where you from" yes waits for the gangster's final word, his reply.
- **Where:** `CPedToPlayerConversations::Update` (`conversations.cpp`), `CAEPedSpeechAudioEntity::AddSayEvent` and
  `GetSoundAndBankIDs` (`AEPedSpeechAudioEntity.cpp`).
- **PR / issue:** [#5105](https://github.com/Almamu/sa_modern/pull/5105) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading (the reply tables read with a script); not played or heard.
- **Frame-rate related:** no.

### Speech said by the wrong ped, at the wrong time or not at all: fleeing criminals, after sex, crashes, drugged homies

- **Symptom:** criminals fleeing from cops scream instead of pleading; CJ's comment after sex always comes from his
  wisecracking lines; CJ never comments on crashing a motorbike into a car; a drugged-up gang member refuses to join
  in silence.
- **Cause:** `CEventHandler::ComputePedToFleeResponse` makes the flee task scream over the plea;
  `CTaskComplexProstituteSolicit::ControlSubTask` sets the wisecracking mood before the line; the crash comments use
  `CRASH_CAR`/`CRASH_BIKE`, which not every voice has (CJ has no `CRASH_BIKE`); `CPlayerPed::MakeThisPedJoinOurGroup`
  has CJ say the gang member's `DRUGGED_IGNORE` line.
- **Fix (from SilentPatch, MIT, by Silent; the fleeing fix contributed to it by iFarbod):** the flee doesn't scream;
  the line comes before the mood; a failed crash comment falls back to `CRASH_GENERIC`; the candidate says the refusal.
- **Where:** `ComputePedToFleeResponse` (`EventHandler.cpp`), `CTaskComplexProstituteSolicit::ControlSubTask`
  (`TaskGangs.cpp`), `CAutomobile::VehicleDamage` (`Automobile.cpp`), `CBike::VehicleDamage` (`Bike.cpp`),
  `CPlayerPed::MakeThisPedJoinOurGroup` (`PlayerPed.cpp`).
- **PR / issue:** [#5109](https://github.com/Almamu/sa_modern/pull/5109) /
  [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** by reading (the context mappings read with a script); not played or heard.
- **Frame-rate related:** no.

### The lowrider and dance minigames' first arrows run early, are judged missed and come back

- **Symptom:** at the start of a beat minigame (the lowrider meet in "Cesar Vialpando", the lowrider challenges, the
  club dances), the first arrows don't match the music: they cross the ring seconds early with nothing playing, count
  as "Too late!", and a few seconds in they jump back and come round again, when pressing on them counts for nothing.
- **Cause:** `CAEStreamingChannel::UpdatePlayTime` reckons the music's play time from the slot the play cursor was in
  at the last refill (`m_lastWrittenSlot`), but `PrepareStream` keeps the previous track's. When that was 1 (the radio
  or cutscene track before, about half the time) the new track's play time is a whole slot ahead: 3,072 ms for the
  32 kHz beat tracks, until the cursor has reached slot 1 and the next once-a-second read corrects it (4.0 s into
  the lowrider track). The minigames' beats (`GET_BEAT_PROXIMITY`) are read from that play time.
- **Fix:** `PrepareStream`, which fills the whole buffer with the cursor at the start of slot 0, sets
  `m_lastWrittenSlot` to 0.
- **Where:** `CAEStreamingChannel::PrepareStream`, `src/Game/Audio/AEStreamingChannel.cpp`.
- **PR / issue:** [#5448](https://github.com/Almamu/sa_modern/pull/5448) / [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux port (PC's DirectSound classes on OpenAL Soft's null output), the lowrider
  minigame's own scripts (LOWGAME, BDISPLY) started as "Cesar Vialpando" starts them, presses injected on the beats:
  with the previous track's slot at 1, the play time was 3,086-3,102 ms ahead for the first 4.0 s and beat 0 (4,375 ms)
  was judged "Too late" at 1.55 s with its press ignored; with the fix the play time stays within 6-21 ms of the
  audio cursor from the first frame and beat 0 is judged Perfect. At 0 nothing changed.
- **Frame-rate related:** no (the same at every rate; the user saw it playing uncapped).

### The beat minigames judge a press on the beat as on it, with slightly wider windows (behaviour change by request)

- **Behaviour change by request**, not a bug fix: the user found the lowrider minigame's hydraulics "a bit too
  unforgiving" and asked to "re-centre and widen slightly" (#4956 row 26).
- **What PC does:** `CAEAudioHardware::GetBeatInfo` gives the scripts each beat's time from the music's play time
  less a fixed 50 ms. The press is seen at the pad update after it. So a press exactly on the beat is judged 8-46 ms
  early at the 25-30 fps the beat minigames are held to, at the edge of the scripts' ±35 ms Perfect window: 55-75 of
  75 on-beat presses Perfect, and identical input scoring anywhere from 8,010 to 33,900.
- **Change, part 1 (game, `GTA_FIXES`):** half the last frame (the press's average input delay) is taken off instead
  of 50 ms. The arrows, drawn from the same times, reach the ring half a frame after the beat instead of 50 ms after.
- **Change, part 2 (scripts):** in Almamu/sa_scm_sources#6 the windows are slightly wider. Lowrider: Perfect ±35 → ±45 ms,
  Good ±50 → ±65, Alright ±100 → ±125. Dance: ±35 → ±45, ±60 → ±77, ±110 → ±127. The scripts' sizes are unchanged, so
  saves are unaffected.
- **Where:** `CAEAudioHardware::GetBeatInfo`, `src/Game/Audio/AEAudioHardwarePC.cpp`; `lowrider_game.sc` and
  `initial2.sc` in sa_scm_sources.
- **PR / issue:** [#5450](https://github.com/Almamu/sa_modern/pull/5450) and [sa_scm_sources#6](https://github.com/Almamu/sa_scm_sources/pull/6) /
  [#4956](https://github.com/Almamu/sa_modern/issues/4956).
- **Verified:** headless x86-64 Linux port, the lowrider minigame's own scripts, presses injected against the audio
  cursor. Press offsets always judged Perfect: at 25 fps -10..+40 ms became -40..0; at 30 fps 0..+40 became -40..+20.
  On-beat presses: 225 of 225 Perfect at both rates (201/225 and 55-75 of 75 a run before). Identical on-beat input
  now scores 33,900 every run. The dance minigame wasn't played; its change is the same constants on the same times.
- **Frame-rate related:** the beat minigames are held to 30 fps (25 with that limit); the half-frame delay follows the
  frame either way.

### The police scanner names Temple and Queens wrong

- **Symptom:** a crime reported in Temple (Los Santos) is called by another area's name, and one in Queens (San
  Fierro) gets no area name.
- **Cause:** `CAEPoliceScannerAudioEntity`'s zone table `gszCrimeAreaNameLookup` has `????` where Queens's label
  (`WESTP`) belongs, so Queens finds only a later `WESTP` entry with no sound, and two `SUN` entries (Temple's label),
  the first of which has the sound before Temple's.
- **Fix (from SilentPatch, MIT, by Silent):** Queens's entry has the label `WESTP`, and the first `SUN` entry is `????`.
- **Where:** `gszCrimeAreaNameLookup`, `src/Game/Audio/AEPoliceScannerAudioEntity.cpp`.
- **PR / issue:** [#5078](https://github.com/Almamu/sa_modern/pull/5078) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13); the zones' labels and positions read from `data/info.zon`; not
  listened to in game.
- **Frame-rate related:** no.

### CJ's chase quotes at 1 star; cops' surrender and cover lines

- **Symptom:** CJ almost never shouts his police chase quotes at 1 wanted star; cops never order CJ to give up or ask
  the others to cover them.
- **Cause:** CJ's `CHASED` lines only answer a cop's `SOLO`/`CHASE_FOOT` line in `CTaskComplexKillPedOnFootArmed`, and
  at 1 star cops arrest (`CTaskComplexArrestPed`, whose `SOLO` gets no answer). The kill task says `COVER_ME` and
  `SURROUNDED` only for a ped in a ped group, and cops aren't in one (`SURROUNDED` is a cops-only context).
- **Fix (from SilentPatch, MIT, by Silent):** CJ answers the arrest task's `SOLO` on foot (3.5 s later, probability
  0.6); a cop counts as having someone to shout to when more than one cop is in pursuit.
- **Where:** `CTaskComplexArrestPed::ControlSubTask`, `src/Game/Task/TaskPolice.cpp`;
  `CTaskComplexKillPedOnFootArmed::CreateNextSubTask`/`ControlSubTask`/`CreateSubTask`, `src/Game/Task/TaskAttack.cpp`.
- **PR / issue:** [#5103](https://github.com/Almamu/sa_modern/pull/5103) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Sprayed and gassed peds' pain line

- **Symptom:** peds sprayed with a spray can or an extinguisher, or choking on tear gas, give the usual pain grunt;
  their recorded "sprayed" lines are never heard.
- **Cause:** `CONTEXT_GLOBAL_PAIN_SPRAYED` has sounds in the speech table, but nothing says it:
  `CPedDamageResponseCalculator::ComputeWillKillPed` only says `PAIN_CJ_DROWNING`, `PAIN_LOW` or `PAIN_HIGH`.
- **Fix (from SilentPatch, MIT, by Silent):** for tear gas, the spray can and the extinguisher the victim says
  `PAIN_SPRAYED`, unless the can was used to pistol-whip.
- **Where:** `CPedDamageResponseCalculator::ComputeWillKillPed`, `src/Game/Event/Events.cpp`.
- **PR / issue:** [#5107](https://github.com/Almamu/sa_modern/pull/5107) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### CJ's shooting lines on mouse and keyboard

- **Symptom:** CJ shouts at the peds he shoots only when aiming with a gamepad's lock-on, never with the mouse.
- **Cause:** `CWeapon::Fire` says `CONTEXT_GLOBAL_SHOOT` only when its target entity is a ped, and the mouse's free aim
  gives no target entity.
- **Fix (from SilentPatch, MIT, by Silent):** with no target entity, the ped under the mouse crosshair
  (`CPlayerPed::m_pMouseLockOnRecruitPed`) is the one shot at.
- **Where:** `CWeapon::Fire`, `src/Game/Weapons/Weapon.cpp`.
- **PR / issue:** [#5108](https://github.com/Almamu/sa_modern/pull/5108) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Passengers comment on running peds over, not on pushing them

- **Symptom:** passengers in the player's car comment on hitting a ped when a ped is gently pushed against a wall, but
  not when the player runs one over.
- **Cause:** the only `CAR_HIT_PED` line is in `CAutomobile::VehicleDamage`, run when a collision damages the car;
  `CPed::KillPedWithCar`, where a ped is knocked down, says nothing. The pedestrians' voices have no `CAR_HIT_PED`
  lines, only `TAXI_HIT_PED`.
- **Fix (from SilentPatch, MIT, by Silent):** a random passenger says `CAR_HIT_PED` (else `TAXI_HIT_PED`) when the
  player's vehicle knocks a ped down; `VehicleDamage` no longer says it.
- **Where:** `CPed::KillPedWithCar`, `src/Game/Peds/PedFight.cpp`; `CAutomobile::VehicleDamage`,
  `src/Game/Vehicles/Automobile.cpp`.
- **PR / issue:** [#5110](https://github.com/Almamu/sa_modern/pull/5110) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

### Good Citizen Bonus

- **Symptom:** stopping a criminal who is running from the cops gives nothing; the "Good Citizen Bonus" and the cops'
  thank-you line are never seen or heard.
- **Cause:** `CCrime::ReportCrime`'s bonus case tests `bBeingChasedByPolice`, a ped flag nothing in the game sets; the
  `GOODBOY` text isn't in the game's text, and the cops' `GOOD_CITIZEN` line is never said.
- **Fix (from SilentPatch, MIT, by Silent):** a ped fleeing a cop (its current event is `EVENT_PED_TO_FLEE` from a cop)
  counts. The bonus ($50 and the big message, "$50 Good Citizen Bonus!" when `GOODBOY` is missing) is given once per
  ped, and the chasing cop says `GOOD_CITIZEN`. Hitting that ped again still isn't a crime.
- **Where:** `CCrime::ReportCrime`, `src/Game/Core/Crime.cpp`.
- **PR / issue:** [#5111](https://github.com/Almamu/sa_modern/pull/5111) / [#5007](https://github.com/Almamu/sa_modern/issues/5007).
- **Verified:** compiled with the fixes (cl 13, and the Linux port's clang 21); not checked in game.
- **Frame-rate related:** no.

---

[← Back to Fixes](Fixes)
