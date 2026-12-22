![ESPHome and Home Assistant voice assistant on the Waveshare ESP32-S3-AUDIO-Board](docs/hero.jpg)

# ESPHome Voice Assistant for the Waveshare ESP32-S3-AUDIO-Board

A **Home Assistant voice satellite** running on the
[Waveshare ESP32-S3-AUDIO-Board](https://www.waveshare.com/esp32-s3-audio-board.htm),
the little AI smart-speaker devkit with a dual-mic array, an ES8311 codec, three
buttons and a 7-LED RGB ring. Pure ESPHome, no custom C firmware: an always-on
core you pull as a package, plus one thin config file you actually edit.

> [!TIP]
> ⭐ **Enjoying this project?** Every star is real motivation to keep it going.
>
> ☕ Want to say thanks another way? You can [buy me a coffee](https://buymeacoffee.com/zanula).

<!-- The badges live OUTSIDE the alert on purpose: Home Assistant rewrites a
GitHub alert into <ha-alert> and drops every child whose textContent is empty,
which silently removes any <img> placed inside it. -->

[![Star this repo](https://img.shields.io/github/stars/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va?style=for-the-badge&logo=github&label=STAR%20THIS%20REPO&labelColor=555555&color=ffc107)](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va) [![Buy me a coffee](https://img.shields.io/badge/BUY%20ME%20A%20COFFEE-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/zanula)

![Trailer: the voice assistant, the LED ring animations and the Home Assistant controls](docs/trailer.webp)

> **Status: stable (v1.4.0).** Wake word, STT/TTS, echo cancellation, clean
> playback and the LED ring are confirmed on-device. Full docs are in the
> [Wiki](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki);
> the release history is in [CHANGELOG.md](CHANGELOG.md).

```
You  ──▶  Waveshare ESP32-S3  ──▶  Home Assistant Assist
         (wake word + audio)      (STT / LLM / TTS)
```

## What it does

![Home Assistant entities, the LED ring animation picker, the media player and the wake-word controls](docs/features.jpg)

- **Voice assistant**: on-device wake word via `micro_wake_word` (Alexa, Okay
  Nabu, Hey Jarvis or Hey Mycroft, picked in Home Assistant), the full Home
  Assistant Assist pipeline (STT / LLM / TTS), a wake beep and music ducking
  while it listens.
- **Echo cancellation**: the board's speaker loopback is the echo reference, so
  the device removes its own playback from the mic. The wake word works while
  music, a reply or the timer alarm plays, and saying it mid-reply interrupts
  the reply and listens again.
- **Simultaneous music and announcements**: a mixer speaker blends the media and
  announcement pipelines, so a doorbell announcement ducks the music instead of
  fighting it. Both are exposed to Music Assistant.
- **LED ring**: one state machine drives it. Boot, no-Wi-Fi, no-HA, listening,
  thinking, replying, timer counting, ringing, volume changed - each a distinct
  colour/effect. Brightness, the accent colour (violet by default, any colour
  from a picker) and the animation for the listening / thinking / replying
  phases are pickable from HA: solid plus 14 animations - pulses, breathe,
  wipe, scan, spinner, comet, twinkle, fireworks, fire, rainbows.
- **Replies on another speaker**: spoken replies can go to any Home Assistant
  media player, or to an Amazon Echo, instead of or as well as the board.
- **Wake word verification**: with Home Assistant's Voice Support, false wake
  words are dropped before Assist starts (see [below](#wake-word-verification)).
- **Timers**: set by voice, with an on-ring countdown and a "Next timer" sensor
  in HA. A ringing timer or alarm is silenced by saying "Stop" or the wake
  word, or by pressing Play/Pause. (A daily-alarm engine is present but its entities are
  hidden by default.)
- **Buttons**: the three onboard keys do volume down, play-pause, volume up.
  While a timer or alarm is ringing, Play/Pause silences it instead.
- **Boot chime**: a short "ready" sound once the device connects to HA
  (toggleable, and it also settles the amp so the ring boots silent).
- **Night mode**: one switch dims the ring to its own brightness and skips the
  wake beep and boot chime. Drive it from any Home Assistant automation.
- **Tunable live from HA**: the wake word, microphone mute, ES7210 mic gain, LED
  brightness and wake-word sensitivity are all entities, so there's no
  reflashing to tune it.

https://github.com/user-attachments/assets/3236cd4f-7184-4eee-a16a-0db6fe1603a3

## Quick start

> Requires **ESPHome 2026.12.1+**.

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your Wi-Fi. The
   native API is unencrypted by default; enable encryption in `base/core.yaml`
   if you want it (see the commented block there).
2. Copy **`waveshare-va.yaml`** next to it and edit the `substitutions:` at the
   top (device name, timezone, volume limits). That thin file is the only
   firmware file you keep. The core is **pulled from GitHub at compile time**,
   see its `packages:` block.
3. **First flash over USB**, then updates go wireless:
   ```
   esphome run waveshare-va.yaml
   ```
   Or drop both files into the ESPHome dashboard's `/config/esphome/` and hit
   Install.
4. In Home Assistant: the new ESPHome device appears, open **Configure** and
   assign an Assist pipeline.
5. Say "Alexa". The ring should go violet (changeable with **Ring colour**).
   To use another wake word, change **Wake word** on the device page (see [Wake words](#wake-words)).

The example config tracks `main` with `refresh: 0s`, so every build fetches the
latest version. To update, just run `esphome run waveshare-va.yaml` (or
**Install** in the dashboard). After upgrading ESPHome itself, run
`esphome clean waveshare-va.yaml` first if the build fails.

**Upgrading from v1.2.x or older to v1.3.0 (echo cancellation)** needs three
changes, all listed under "Before you update" in the
[CHANGELOG](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/blob/main/CHANGELOG.md):

1. Update ESPHome to **2026.12.1 or newer**, then clean and rebuild.
2. Remove a `microphone:` block with `!extend i2s_mics` from `waveshare-va.yaml`
   if you added one. To use the other mic, set `aec_mic_slot: '2'` instead.
3. Change `volume_min: '0.4'` to `'0.5'` (or delete the line), or the bottom of
   the volume slider is inaudible.

**Upgrading from v1.3.0 to v1.4.0** only needs ESPHome **2026.12.1 or newer**.

## Documentation

The [Wiki](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki)
has the full guide:

- **[Installation](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/Installation)**: first flash, Home Assistant setup, updating.
- **[Configuration](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/Configuration)**: every substitution and every Home Assistant entity.
- **[Audio architecture](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/Audio-architecture)**: the TDM bus and echo cancellation, in depth.
- **[LED ring](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/LED-ring)**: the state machine and every ring effect.
- **[Hardware](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/Hardware)**: pinout, I2C map, and sourced gotchas.
- **[Troubleshooting](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/Troubleshooting)** and **[FAQ](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/wiki/FAQ)**.

## How the audio path works

The board wires the **ES8311 (DAC) and the ES7210 (ADC) to the same
MCLK/BCLK/LRCLK pins**, with one data line each way. Stock `i2s_audio` cannot
run one bus full-duplex ("Parent bus is busy"), and splitting it into two buses
gives no echo reference that is in step with the mic.

The firmware runs **one full-duplex, four-slot TDM bus** owned by
[aec_speexdsp](https://github.com/matt123p/esphome-aec) (pinned to a fork with
an ESP32-S3 buffer alignment fix and a configurable playback buffer):

- The **ESP is the I2S master**. Both codecs are stock ESPHome drivers; the
  ES7210 runs in its TDM mode (`tdm: true`, ESPHome 2026.11.0 and newer).
- Every 16 kHz frame carries the ES7210's four inputs: the two mics, **MIC3**
  (the board's analog loopback of the speaker) and an unused MIC4. The DAC
  plays from the same frame.
- **SpeexDSP** cancels the loopback out of the mic signal, then suppresses
  noise. Wake word and Assist only hear the cleaned signal.

Because the reference and the mic share one clock, the canceller can line them
up exactly, which two separate buses could not do. The annotated config is in
the audio section of `base/core.yaml`.

## Repository layout

```
waveshare-va.yaml          # YOUR config: copy + edit this (pulls the rest from GitHub)
secrets.example.yaml       # copy to secrets.yaml
base/
  core.yaml                # the always-on core, pulled as a remote package
ci/
  build.yaml               # CI build target: compiles the core from the working tree
.github/workflows/
  build.yml                # compiles the firmware on every push and pull request
docs/
  HARDWARE.md              # pinout, I2C map, gotchas
scripts/
  validate.py              # offline YAML check (syntax, substitutions, duplicate ids)
  esplog.py                # stream device logs over the native API
skill/
  waveshare-esp32-s3-audio/  # Claude Code skill: pinout + hard-won gotchas
```

## Configuration

Everything worth changing day to day is a Home Assistant entity, not a config
edit: mic gain, LED brightness, the ring colour and animation per
assistant phase (Listening / Thinking / Replying colour and effect), the wake word and its sensitivity,
night mode, wake sound, boot sound, microphone mute.

What lives in `waveshare-va.yaml`:

| Substitution | Default | What it does |
|---|---|---|
| `name` / `friendly_name` | `waveshare-va` / `Waveshare Voice` | Device name. Changing `name` re-creates every entity in HA. |
| `posix_timezone` | `CET-1CEST,...` | Clock zone in POSIX form (the device has no IANA database). DST automatic. |
| `volume_min` / `volume_max` | `0.5` / `0.8` | Media player clamps. The top is limited because the onboard amp distorts near it; the bottom keeps the lowest slider positions audible. |
| `hidden_ssid` | `false` | `true` enables `fast_connect` for a hidden SSID. |
| `boot_sound_file` | repo `startup.mp3` | The connect-to-HA chime. Any URL or local MP3/FLAC/WAV. |
| `external_media_player_id` | `media_player.none` | A Home Assistant media player that spoken replies can go to instead of (or as well as) the board, chosen live with the **TTS output** select: `This device`, `External player` or `Both`. Any player that can play a URL works (Sonos, Google/Nest, Chromecast, Music Assistant). Needs "Allow the device to perform Home Assistant actions" in the ESPHome integration options. Timer alarms and sounds stay on the board. |
| `tts_output_default` | `This device` | Boot default of the **TTS output** select. |
| `external_tts_announce` | `true` | Sends the reply to the external player in announce mode, so music playing there pauses for the reply. Whether it resumes afterwards is up to the player: Google Cast speakers stop a live radio stream for good, and pointing `external_media_player_id` at the Music Assistant player for that speaker works better. Set `false` for players that refuse announce mode. |
| `external_tts_text_entity` | `none` | For an Amazon Echo: sends the reply **text** instead of the audio URL, and the Echo says it in its own Alexa voice. Use the Echo's `notify.<echo>_speak` entity (Alexa Devices integration, built into HA) or its `media_player.<echo>` (Alexa Media Player from HACS). Routed by the same **TTS output** select. |
| `timer_ring_pause_ms` | `2000` | Silence between repeats of the timer alarm, so the wake word can stop it. |
| `aec_mic_slot` / `aec_ref_slot` | `0` / `1` | TDM slots of the mic and the speaker loopback used for echo cancellation. |
| `aec_ref_gain` | `30db` | ES7210 gain on the loopback channel. The board's loopback is weak, so it needs boosting for the canceller to model the echo. Lower it if "AEC reference peak" approaches 32767 at full volume. |
| `aec_frame_size` / `aec_filter_length` | `128` / `512` | Canceller frame and echo tail in samples at 16 kHz. Larger values need more internal RAM, which the S3 is short of. |
| `aec_playback_gain_db` | `-12` | Attenuation before the DAC and the echo reference, so the reference does not clip. |

Pins and the audio format are substitutions too (in `base/core.yaml`), but you
should not need them unless you are porting to another board.

### Selecting the other microphone

The canceller processes one microphone, **TDM slot 0** by default. The other
mic is slot 2. If the default input is weak or unresponsive, set this in the
`substitutions:` of `waveshare-va.yaml`, then rebuild and install:

```yaml
substitutions:
  aec_mic_slot: '2'
```

Remove the line to go back to slot 0. The "AEC slot N level" diagnostic
sensors show which slots follow room sound. Slot numbers are positions in the
TDM frame, not verified physical capsule positions.

### Wake words

The firmware ships four wake word models: `alexa` (the default), `okay_nabu`,
`hey_jarvis` and `hey_mycroft`. Pick the active one with the **Wake
word** select on the device page in Home Assistant; the choice is stored on the
device and survives reboots and updates.

If several satellites share one Home Assistant instance and can hear the same
voice, give each a different wake word. Home Assistant ignores a wake word it
already heard within the last two seconds, on any device, so two satellites on
the same word cancel each other out (the second one beeps and does nothing).

### Wake word verification

With Home Assistant's Voice Support (a Labs feature), Home Assistant listens to
the wake word again and drops false triggers before Assist starts. The firmware
supports this out of the box and needs Home Assistant 2026.12 or newer. It
covers `okay_nabu`, `hey_jarvis` and `hey_mycroft`, and only when every active
wake word is one of them, so it does nothing with `alexa`.

While verification is active the wake beep is skipped, because it would play
before Home Assistant has decided; the ring lights up right away instead.
Without Voice Support nothing changes.

### Saying "Stop"

While the device is playing a reply, a Home Assistant announcement or a timer
alarm, saying **"Stop"** ends it without starting a new request. The model is
armed only for the length of that sound (from about one second in), so the
word does nothing during music or silence. It uses its own fixed threshold,
independent of the wake word sensitivity settings. To interrupt a reply and ask
something else instead, say the wake word: the reply stops and the device
listens again.

### Ring colour

The **Ring colour** entity on the device page is a colour picker for the
assistant's accent colour: listening, thinking, replying, the timer countdown
and a ringing alarm. Only the colour is used; its on/off toggle and brightness
do nothing (the ring level comes from **LED Ring Brightness**). Status colours
stay fixed so they keep their meaning: red for an error or no Home Assistant
connection, green for a volume change, a rainbow while booting.

To tell the phases apart by colour, set **Listening colour**, **Thinking
colour** or **Replying colour**. Each is off by default, which means the phase
follows **Ring colour**. Picking a colour turns it on; turn it off to go back.
The Rainbow, Fire, Random Twinkle and Fireworks effects keep colours of their
own. Wipe is multicoloured until the phase has its own colour. A red or green phase can look like the error or volume signal.

### Speaker hiss while idle

The amplifier is held off until the first sound after boot, then left on, so
that no sound starts or ends with a click. On most boards the driven line then
sits at clean silence. On some it hisses audibly for as long as the amplifier
is enabled.

Turning the **Amp off when idle** switch on makes the amplifier follow playback
instead: off while the board is idle and while a wake word and a command are
being processed, on the moment a reply, an announcement or music starts, and off
again about a second after playback ends. The trade is a faint click at the
start and end of each sound, which is why the switch is off by default.

### Night mode

The **Night mode** switch dims the ring to **Night LED Ring Brightness** and
skips the wake beep and the boot chime. Replies, timers and the alarm still
play at the normal volume. It is a plain switch, so any automation can drive it:

```yaml
automation:
  - alias: Voice satellite night mode
    triggers:
      - trigger: sun
        event: sunset
        id: "on"
      - trigger: sun
        event: sunrise
        id: "off"
    actions:
      - action: switch.turn_{{ trigger.id }}
        target:
          entity_id: switch.waveshare_va_night_mode
```

### Custom wake word models

Any of the four slots can be replaced with any microWakeWord v2 model by
extending it by `id` in your own config:

```yaml
micro_wake_word:
  models:
    - id: !extend alexa
      model: https://example.com/my_wake_word.json
      # probability_cutoff: 0.85   # optional, overrides the manifest default
```

The **Wake word sensitivity** presets are relative to each model's default
cutoff (its manifest value, or `probability_cutoff:` above): *Slightly
sensitive* uses the default, *Moderately* and *Very sensitive* lower it step by
step. For exact control, set the select to **Custom** and use the **Wake word
threshold** slider, from 0.50 to 0.99. It applies to whichever wake word is
active. Lower values trigger more easily and give more false activations. On
first boot the slider starts at the active model's default cutoff; the models
differ (0.90 for Alexa, 0.97 for Okay Nabu), so revisit it after changing the
wake word.

## Claude Code skill

This repo ships a [Claude Code](https://claude.com/claude-code) skill at
[`skill/waveshare-esp32-s3-audio/`](skill/waveshare-esp32-s3-audio/SKILL.md):
the pinout, the shared-I2S constraint, and the gotchas that cost real debugging
time. Install it user-wide so any session picks it up:

```bash
cp -r skill/waveshare-esp32-s3-audio ~/.claude/skills/
```

## Contributors

Thanks to everyone who sent code to this project:

- <img src="https://github.com/clemenszwerg.png?size=40" width="20" height="20" alt=""> [@clemenszwerg](https://github.com/clemenszwerg): the ESPHome 2026.10 build fix (`const` audio files)
- <img src="https://github.com/nikolai-matijevic.png?size=40" width="20" height="20" alt=""> [@nikolai-matijevic](https://github.com/nikolai-matijevic): selecting the other microphone, the fix for boards with a weak or dead mic

## Credits

- **[jensenbox](https://github.com/jensenbox/waveshare-esp32-s3-audio)**: the
  ESP-master I2S layout for this board that the audio setup is based on.
- **ESPHome**: everything the firmware is built out of.
- **[matt123p](https://github.com/matt123p/esphome-aec)**: the `aec_speexdsp`
  echo canceller and the TDM mode of the ES7210 driver in ESPHome.
- **[2steuer](https://github.com/2steuer)**: pointed to the echo canceller
  ([#13](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/issues/13)).
- **[Home Assistant Voice PE](https://github.com/esphome/home-assistant-voice-pe)**:
  the sounds, and the phase/ducking model the LED state machine follows.
