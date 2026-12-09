[← Back to Port fixes](Port-fixes)

## Audio

**Contents (1 entries)**

- [Sounds hop between speakers (EAX reverb)](#sounds-hop-between-speakers-eax-reverb)

---

### Sounds hop between speakers (EAX reverb)

- **Symptom:** voices and other sounds seemed to jump from one speaker to the other, especially between syllables.
- **Cause:** the port's EAX-on-OpenAL reverb was 7.8 dB too loud (the dry path's level was left out of the send, and a
  stereo source fed the reverb twice in phase), and OpenAL Soft's decorrelated reverb tails swung from side to side.
- **Fix:** the 3D samples carry their -4.8 dB again, the send takes 1/√2, and both tails' pans are focused towards
  the front (`GTASA_PORT_EAX_FOCUS`, 0-1, sets how much). The presets' levels, delays and decays are unchanged.
- **Where:** `port/linux/audio/dsound_openal.cpp`.
- **PR / issue:** [#4928](https://github.com/Almamu/sa_modern/pull/4928) /
  [#4923](https://github.com/Almamu/sa_modern/issues/4923).
- **Verified:** a test harness (`port/linux/tools/eaxtail.py`) through the port's audio code: in five test cases
  the gaps between syllables went from 31-46 blocks leaning more than 3 dB to one side to 0-1.
- **Frame-rate related:** no.

---

[← Back to Port fixes](Port-fixes)
