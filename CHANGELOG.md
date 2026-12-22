# Changelog

## [1.5.0] - 2026-12-22

Each assistant phase can have its own ring colour.

### Added
- **A separate ring colour per assistant phase.** New "Listening colour", "Thinking colour" and "Replying colour" pickers in Home Assistant. They are off by default, and a phase whose picker is off keeps following "Ring colour", so nothing changes until you pick a colour. "Wipe", normally multicoloured, fills and clears the ring in the phase's own colour once it has one. Thanks to Armbrusts for the idea (#26).

## [1.4.0] - 2026-12-18

Home Assistant can double-check the wake word, and replies can come out of
another speaker in the room.

### Before you update
- **ESPHome 2026.12.1 or newer is required**, for the wake word verification below. Skip 2026.12.0: it has a Wi-Fi bug that keeps boards from rejoining some routers.

### Added
- **Home Assistant can verify the wake word.** With Voice Support (Labs) turned on, the board now sends the audio from just before the wake word, so false triggers are dropped before Assist starts. Works with Okay Nabu, Hey Jarvis and Hey Mycroft, not with Alexa. The wake beep is skipped while verification is active, and the ring lights up right away instead. Without Voice Support nothing changes. Thanks to MarcDBehr for the report and for testing the option on a board (#22).
- **Replies on an external speaker.** New `external_media_player_id` substitution and a "TTS output" select (`This device` / `External player` / `Both`). In `External player` the board's amplifier is off for the reply; "Stop" and a new wake word stop the external speaker too. Needs "Allow the device to perform Home Assistant actions" in HA (#19).
- **Echo replies in Alexa's own voice.** New `external_tts_text_entity` substitution: instead of the audio URL, which an Echo usually cannot play, the reply text goes to the Echo's "Speak" notify entity (Alexa Devices) or to Alexa Media Player (`notify.alexa_media`), chosen by the entity prefix. Not yet tested on a real Echo, feedback welcome (#19).
- **"Amp off when idle" switch.** Some boards hiss audibly while the amplifier sits enabled on an idle line. With this switch on, the amplifier follows playback instead of staying on after the first sound: off while idle and while the wake word and a command are being processed, on the moment a reply, announcement or music starts, off again about a second after playback ends. Off by default, because powering the amplifier per sound adds a faint click at the start and end of each one, and most boards sit at clean silence with it on (#21).

### Fixed
- **Builds on ESPHome 2026.12.** That release line moves to ESP-IDF 6.1, where the echo cancellation component stopped compiling (`driver/i2s_tdm.h: No such file or directory`).

## [1.3.0] - 2026-11-21

### Before you update
- **ESPHome 2026.11.0 or newer is required.** The echo canceller needs the
  TDM mode of the stock ES7210 driver, which first shipped in 2026.11.0.
  Update ESPHome (or the ESPHome add-on) first, then run
  `esphome clean waveshare-va.yaml` and rebuild.
- **Remove a `microphone:` override with `!extend i2s_mics`** from your
  `waveshare-va.yaml` if you added one (`channel: left`). The new microphone
  has no `channel` option, so the build fails with it in place. To use the
  other mic, set `aec_mic_slot: '2'` in `substitutions:` instead.
- **Raise `volume_min` to `0.5`** if your `waveshare-va.yaml` still has
  `volume_min: '0.4'` from the old template. Echo cancellation turns playback
  down by 12 dB before the codec, so at `0.4` the bottom of the volume slider
  is inaudible. `0.5` is the new default; deleting the line works too.

### Added
- **Acoustic echo cancellation.** The wake word now works while music, a
  reply or the timer alarm plays. The audio path moves from two
  `i2s_audio` buses to one full-duplex TDM bus owned by
  [aec_speexdsp](https://github.com/matt123p/esphome-aec) (from a fork with a
  16-byte buffer alignment fix for the ESP32-S3 and a configurable playback
  buffer, kept at 0.5 s so ducking and barge-in act without a ~4 s lag), which uses the
  board's speaker loopback (ES7210 MIC3) as the echo reference and removes the
  device's own playback from the mic. New substitutions `aec_mic_slot`,
  `aec_ref_slot`, `aec_ref_gain`, `aec_frame_size`, `aec_filter_length`, `aec_playback_gain_db`; new diagnostic
  entities "AEC raw slot" and "AEC slot N level" for checking the slot map.
  Playback now runs at 16 kHz end to end. Thanks to
  [@2steuer](https://github.com/2steuer) for pointing to the component (#13).
- **Say "Stop" to end a reply, an announcement or a timer alarm.** An internal
  `stop` model (the one Home Assistant Voice PE uses) is armed only while such
  a sound plays and never starts Assist. It is not listed in the "Wake word"
  select and keeps its own threshold, so the sensitivity settings do not
  affect it.
- **"Ring colour" picker in Home Assistant.** Sets the accent colour of the
  ring for listening, thinking, replying, the timer countdown and the alarm,
  live and saved on the device. Violet stays the default; error red, volume
  green and the boot rainbow are unchanged.
- **How to switch to the other microphone.** The README shows how to pick
  the other mic with the `aec_mic_slot` substitution, which brings wake word
  back on boards with a weak or dead mic (#16). Thanks to
  [@nikolai-matijevic](https://github.com/nikolai-matijevic) for finding the
  problem and documenting the first fix.
- **Contributors section** in the README.

### Changed
- **The wake word now interrupts a reply and listens again** (barge-in).
  Saying it while the assistant is speaking or listening stops the session
  and the reply audio, beeps and starts a new request. Before, it only
  cancelled the session. A plain announcement is still just stopped.
- **The timer alarm now pauses 2 s between repeats** (was 0.5 s), so the wake
  word can be heard in the gaps and stop it. Tunable with the new
  `timer_ring_pause_ms` substitution. Key2 also stops a ringing timer (#13).
- **Updates no longer need a clean build.** The example config now uses
  `refresh: 0s`, so every build fetches the latest `main` and a plain
  **Install** is enough. Before, the package was re-checked only once a day.
  To get this, change `refresh: 1d` to `refresh: 0s` in your own
  `waveshare-va.yaml` (#11).

## [1.2.1] - 2026-10-21

### Fixed
- **Builds on ESPHome 2026.10.** ESPHome 2026.10 made audio files `const`,
  which broke the four `play_sound` calls with `invalid conversion from
  'const esphome::audio::AudioFile*'`. The core now compiles on 2026.10 and
  still on 2026.8 and 2026.9. If you added a local `!extend play_sound`
  workaround, remove it, then `esphome clean` and rebuild (#11). Thanks to
  [@clemenszwerg](https://github.com/clemenszwerg) for the report and the fix.

## [1.2.0] - 2026-10-07

**Switch your config to `ref: main`.** The example config now uses
`ref: main`, so every rebuild picks up the latest changes. If your
`waveshare-va.yaml` still has `ref: v1.1.1` (or older) in the `packages:` block,
change it to `ref: main` once, then `esphome clean` and rebuild.

### Added
- **Static IP example** at the bottom of `waveshare-va.yaml`: a commented-out
  `wifi: manual_ip:` and `mdns: disabled:` block. Your own `wifi:` keys are
  merged into the core config, so OTA and logs use the IP instead of
  `<name>.local` (#9).
- **Timer countdown on ring** switch (config). Turn it off to keep the ring
  dark while a timer counts down, e.g. for a nap timer in a dark room. The
  ring still lights when the timer rings and during a voice interaction.
  Defaults to on, so nothing changes until you flip it (#8).

### Changed
- **Example config tracks `main`** instead of a pinned tag.
- **Play/Pause silences a ringing timer or alarm.** While a timer or alarm is
  ringing, the Play/Pause key stops it instead of toggling playback. It works
  even with the microphone muted, when the wake word cannot be used. The rest
  of the time the key still does play/pause.

## [1.1.1] - 2026-10-02

Tagged `v1.1.1`; the example config now pins this tag.

### Changed
- **One wake word threshold slider instead of two.** *Wake word threshold*
  replaces *Wake word 1 threshold* and *Wake word 2 threshold*, which only
  covered the `alexa` and `okay_nabu` slots. In **Custom** sensitivity the single
  slider applies to whichever wake word is active, including Hey Jarvis and Hey
  Mycroft. On first boot it starts at the active model's default cutoff. The two
  old entities become unavailable in Home Assistant and can be deleted.

## [1.1.0] - 2026-10-02

Feature release: more wake words, a night mode, tunable wake word thresholds
and a CI build. Tagged `v1.1.0`; the example config now pins this tag. Requires
ESPHome 2026.8.0 or newer.

### Added
- **Two more wake words: Hey Jarvis and Hey Mycroft**, next to Alexa and Okay
  Nabu. The active one is picked with the **Wake word** select on the device
  page in Home Assistant. Models that are not selected are not loaded, so they
  cost flash only. Giving each satellite its own wake word avoids the
  `duplicate_wake_up_detected` beep-and-nothing when two satellites on one Home
  Assistant instance hear the same word.
- **Night mode.** A **Night mode** switch dims the ring to the new **Night LED
  Ring Brightness** slider and skips the wake beep and the boot chime. Replies,
  timers and the alarm are unaffected.
- **CI build.** A GitHub Actions workflow compiles the firmware with the latest
  ESPHome release on every push and pull request (`ci/build.yaml` builds the
  core from the working tree).
- The mic gain restored from flash at boot is now logged
  (`[MIC] restored ES7210 gain -> ... dB`).
- **Per-wake-word threshold sliders.** A new **Custom** option in *Wake word
  sensitivity* hands control to two sliders, *Wake word 1 threshold* (`alexa`
  slot) and *Wake word 2 threshold* (`okay_nabu` slot), from 0.50 to 0.99. On
  first boot they start at each model's default cutoff. This makes a custom
  wake word model tunable without editing the firmware.
- **Opt-in deep sleep** on a long press of the BOOT button (GPIO0), behind the
  `enable_deep_sleep` substitution (off by default).

### Changed
- **Wake word sensitivity presets are relative to each model's default
  cutoff** instead of fixed values tuned for the stock models, so they stay
  sensible after swapping a model. *Moderately sensitive* is the default minus
  0.16, *Very sensitive* the default minus 0.29. With the stock `alexa` model,
  *Very sensitive* is now 0.61 instead of 0.50 (`okay_nabu` is effectively
  unchanged).
- **The Restart button is enabled by default** in Home Assistant. On a device
  that was already added to Home Assistant the entity stays disabled, because
  Home Assistant remembers the earlier default; enable it once from the device
  page.
- **Minimum ESPHome version is now 2026.8.0.** The LED ring uses
  `channel_colors` in place of `rgb_order`, which ESPHome deprecated and will
  remove in 2027.3.0.
- **Mic gain slider moves in 3 dB steps, 0 to 36 dB** (was 1.5 dB steps up to
  37.5 dB). The ES7210 gain register only has 3 dB resolution below 33 dB, so
  every second slider position did nothing. A saved off-grid value keeps
  working until the slider is next moved.
- **Wake word sensitivity presets apply to every wake word model**, not only
  `alexa` and `okay_nabu`.

## [1.0.1] - 2026-09-20

Patch release fixing the mic gain control. Tagged `v1.0.1`; the example config
now pins this tag.

### Fixed
- **Mic gain slider snapped back to its old value in Home Assistant.** The
  `Mic gain (ES7210)` number had a `set_action` but was not `optimistic`, so the
  new value was never published back. The ES7210 was reprogrammed correctly (the
  device log showed the new gain), but HA kept displaying the previous value and
  reset the slider on the next visit. The number now publishes its state after
  every change.
- **A saved mic gain was not applied to the ES7210 after a reboot.** A template
  number restores its value from flash in `setup()` and publishes it, but does
  not run `set_action`, so HA showed the saved gain while the codec started at
  the default from `audio_adc`. `on_boot` (priority -100) now pushes the restored
  value to the ES7210. `set_mic_gain()` is safe to call there because the driver
  stores the value even before its own setup completes.

## [1.0.0] - 2026-07-18

First stable release. The full voice assistant is confirmed on hardware, the
regressions found during bring-up testing are fixed, and the project ships with
complete documentation and a wiki. Tagged `v1.0.0`; the example config pins this
tag so a build is reproducible instead of tracking a moving `main`.

### Fixed
- **Boot loop into safe mode after selecting a ring effect.** The three
  effect selects restore their saved option during `setup()` (at HARDWARE
  priority), which fired `on_value` and ran the LED state machine before the
  light/RMT and voice_assistant were initialised, painting an effect on an
  uninitialised strip and crashing the boot. The `on_value` is now gated on
  `init_in_progress` (cleared by `on_boot` at priority -100), so it only runs
  once setup is complete; a live effect change from HA still repaints the ring.

### Changed
- **Boot chime is now a bundled sound, not the wake-word beep.**
  `base/sounds/startup.mp3` (16 kHz mono, ~11 KB) plays on connect to HA and is
  swappable through the `boot_sound_file` substitution (any URL or local
  MP3/FLAC/WAV; the media player decodes all three).

### Removed
- **The Flicker ring effect** (weak visually); 15 effects remain.

## [0.2.0] - 2026-07-18

First on-hardware bring-up. The full voice assistant works: on-device wake word,
STT/intent/TTS, clean playback, no boot hiss - all on stock ESPHome components.

### Changed
- **Audio reworked to two I2S buses with the mic as master; the patched es8311
  and `force_master` are gone.** The board shares BCLK/LRCLK between the DAC and
  ADC, and ESPHome can't run one bus full-duplex (the speaker hits "Parent bus
  is busy"). Two buses over the shared pins, with the always-capturing mic
  mastering the clock and the speaker slaving to it, gives simultaneous capture
  and playback on stock components. The mic is pinned to 16-bit so its master
  frame matches the DAC (a 32-bit frame played back as noise).
- **The amplifier is gated on playback** (`ALWAYS_OFF` at boot, turned on by the
  media_player `on_state`) to remove the idle hiss the always-on amp produced
  before the first playback.
- **API encryption dropped** (LAN-only device); `secrets.yaml` is now just Wi-Fi.
  Re-enable it via the commented block in `base/core.yaml` if you want it.
- **Timers are visible in HA** (the "Next timer" / "Next timer name" sensors are
  no longer `disabled_by_default`).
- **Boot chime**: a short "ready" sound plays once the device connects to HA,
  played after the mic (I2S master) is clocking so the slave speaker can output
  it. New `boot_sound` switch toggles it. The sound ships with the repo
  (`base/sounds/startup.mp3`, 16 kHz mono) and is swappable via the
  `boot_sound_file` substitution (any URL or local MP3/FLAC/WAV).

### Added
- **Per-phase ring animation, pickable from HA.** New "Listening effect",
  "Thinking effect" and "Replying effect" selects choose the animation for those
  voice-assistant phases (the phase colour stays fixed). 15 effects to choose
  from: solid, three pulses, Breathe, Wipe, Scan, Spinner, Comet, Twinkle,
  Random Twinkle, Fireworks, Fire, and two rainbows. Breathe / Spinner /
  Comet / Fire are custom `addressable_lambda` effects.

### Fixed
- **The Pulse LED effects showed a solid colour instead of pulsing.** Their
  `update_interval` (16 ms) was shorter than the transition (300-1000 ms);
  `update_interval` is how often the pulse flips its brightness target, so it
  flipped faster than the brightness could move. Now ~2x the transition, with
  30-100% min/max brightness.
- Compile-time issues found during bring-up: a quoted `mclk_multiple`
  substitution (string vs the int a `cv.one_of` wants), a `template select`
  missing its `options:`, `select` `.state` -> `current_option()`, the dead
  microWakeWord model URLs (404), and a `/` in a switch name.

### Removed
- **The `stop` wake word.** This board has no usable hardware AEC, so the mic
  hears the device's own TTS far louder than the user; "stop" is detected only
  weakly and too late to be useful.
- **The daily-alarm entities** (Alarm time / Alarm on / Alarm action), the
  device-clock text sensor, and the diagnostic mic-disable switch are now
  `internal:` (hidden from HA). The logic stays; the clutter is gone.
- The dead "Mute and unmute sound" switch and its unused sound files.
- `components/es8311/` and the `external_components:` block - no longer needed.

## [0.1.0] - 2026-07-17

First cut. A working single-file config for the Waveshare ESP32-S3-AUDIO-Board,
restructured into a core package + a thin user config, with the patched
`es8311` component brought in-tree so nothing depends on an upstream repo that
has gone quiet.

### Added
- `base/core.yaml`: the always-on core with ES8311 speaker, ES7210 dual mic,
  on-device wake word (`alexa` + `okay_nabu`), the HA Assist pipeline,
  music/announcement mixing with ducking, the 7x WS2812 status ring state
  machine, the three onboard buttons, voice timers and an alarm clock.
- `waveshare-va.yaml`: thin user config. Pulls the core from GitHub at compile
  time, so it is the only file you keep.
- `components/es8311/`: vendored fork of ESPHome's `es8311` adding
  `force_master` + `mclk_multiple`. Origin, credits and the licensing situation
  are in the README.
- `docs/HARDWARE.md`: board pinout and the I2C device map.
- `skill/waveshare-esp32-s3-audio/`: Claude Code skill with pinout + gotchas.
- `scripts/validate.py`: offline YAML check (syntax, substitutions, duplicate
  ids) so a typo does not cost a dashboard round trip.
- `scripts/esplog.py`: stream device logs over the native API.

### Fixed
Bugs carried over from the config this started as:

- **The mic was stopped on every boot.** The `diag_disable_mic` check was
  inverted: with the switch in its default OFF position `on_boot` ran
  `micro_wake_word.stop` + `microphone.stop_capture`. It only ever recovered
  because `on_client_connected` restarted the wake word, so the switch also did
  not actually work, in either direction.
- **"Microphone Mute" did not mute.** It dropped the ES7210 gain to `0.0f`,
  but 0 dB is *unity* gain, not silence. The mic kept hearing the room and only
  the wake-word handler ignored it. It now uses ESPHome's own `microphone.mute`,
  which hands every consumer a zero-filled buffer, so the wake word hears actual
  silence with no I2S restart.
- **A test sound fired on every LED repaint during boot.** A leftover
  `id(play_sound).execute(1, id(wake_word_triggered_sound)); //TEST` sat in the
  `init_in_progress` branch of `control_leds`.
- **Wake word sensitivity did nothing.** The select only set cutoffs on
  `okay_nabu`, while the primary wake word is `alexa`. It now sets both.
- **Mic gain slider promised 42 dB.** The ES7210 caps at 37.5 dB and the driver
  silently clamps, so the top third of the slider was a lie. Range is now
  0 to 37.5 dB in 1.5 dB steps (the chip's real granularity), and the boot value
  in `audio_adc` matches the number entity instead of contradicting it (24 dB vs
  a 32 dB global).
- **The API encryption key was hard-coded in the config.** It now comes from
  `!secret api_encryption_key`.
- **The `time:` block was half-commented-out**, leaving `id: rtc` dangling under
  `platform: homeassistant`. Cleaned up. PCF85063 support is not in this build.
- **Two `on_boot: priority: -100` blocks** ran in an order nobody had chosen.
  Merged into one.

### Changed
- All pins, audio format and the HA-facing values are `substitutions:` with
  documented defaults, instead of literals scattered through the file.
- `${mic_channel_${which_mic}}` nested-substitution trickery replaced with two
  plainly named knobs: `mic_channel` (the I2S slot) and `mic_va_channel` (the
  index handed to Assist). These are genuinely different things and the old
  names implied they were the same one.
- Dropped dead substitutions (`i2s_bits_per_sample`, `i2s_mode_speaker`,
  `rtc_int`, `mic_channel_2`) and the now-unused `mic_gain_saved` global.
- Timezone is a `posix_timezone` substitution rather than a hard-coded `UTC0`.
