# `chime_tts.say` Service

The `chime_tts.say` service joins together audio files ("chimes") and TTS audio, and then streams it to `media_player` target/s.

**Please note** that Chime TTS works __with__ [TTS Platform integrations](https://www.home-assistant.io/integrations/#text-to-speech), but you need to add them to your Home Assistant instance beforehand.

---

- [TTS Audio with Chime](#tts-audio-with-chime)
  - [From the chime list UI](#1-from-the-chime-list-ui)
  - [From a custom file path](#2-from-a-custom-file-path)
  - [Custom chime slots for the chime list UI](#3-custom-chime-slots-for-the-chime-list-ui)
- [Parameters](#parameters)
  - [Standard Parameters](#standard-parameters)
  - [Additional Parameters](#additional-parameters)
- [YAML Examples](yaml-examples)

---

## TTS Audio with Chime
You can add audio "chimes" before and/or after the TTS audio, by adding `chime_path` and `end_chime_path` values, respectively.

Chimes can be added via the UI in 3 ways:

### 1. From the chime list UI
Use the drop-down chime list in the UI to select a preset chime sound effect:

![chime_options](https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/chimes/chime_options.gif)


or

### 2. From a custom file path
You can use your own custom audio files from your Home Assistant instance by including the full file path to the file:

![chime_path](https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/chimes/chime_path.png)

or

### 3. Custom chime slots for the chime list UI
You can set up to 5 custom chime slots which appear at the end of the drop-down list in the UI, allowing you to save your own custom chimes for easier use.
Enter the full file paths to your custom audio files in the Chime TTS configuration page:

`Settings` --> `Devices & services` --> `Chime TTS` --> `CONFIGURE`

Once added, you can select your custom chimes from the chime list UI:

![config_custom_1](https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/chimes/config_custom_1.png)
![custom](https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/chimes/custom_1.gif)

---

## Parameters
The `chime_tts.say` service has [standard parameters](#standard-parameters) used by all TTS platforms, and [additional parameters](#additional-parameters) used by specific TTS platforms.

---

### Standard Parameters
  - [`message`](#message)
  - [`tts_platform`](#tts_platform)
  - [`chime_path`](#chime_path)
  - [`end_chime_path`](#end_chime_path)
  - [`delay`](#delay)
  - [`final_delay`](#final_delay)
  - [`tts_playback_speed`](#tts_playback_speed)
  - [`volume_level`](#volume_level)
  - [`join_players`](#join_players)
  - [`unjoin_players`](#unjoin_players)
  - [`cache`](#cache)
  - [`audio_conversion`](#audio_conversion)
  - [`announce`](#announce)
  - [`options`](#options)

#### `message`

| **Description:** | The text to be converted into TTS audio. |
| ---------------- | ---------------------------------------- |
| **Required:**    | Yes                                      |
| **Example:**     | `The washing's done!`                    |
| **Default:**     | None                                     |

#### `tts_platform`

**Note:** Chime TTS works __with__ [TTS Platform integrations](https://www.home-assistant.io/integrations/#text-to-speech), but you need to add them to your Home Assistant instance yourself beforehand.


| **Description:**     | TTS platform to be used to create TTS audio. |
| -------------------- | -------------------------------------------- |
| **Required:**        | Yes                                          |
| **Example:**         | `amazon_polly`                               |
| **Default:**         | None                                         |
| **Possible Values:** | `amazon_polly` (Amazon Polly)<br>`baidu` (Baidu)<br>`edge_tts` (Microsoft Edge TTS)<br>`google_cloud` (Google Cloud)<br>`google_translate` (Google Translate)<br>`watson_tts` (IBM Watson TTS)<br>`marytts` (MaryTTS)<br>`microsoft` (Microsoft Text-To-Speech)<br>`cloud` (Nabu Casa Cloud TTS)<br>`picotts` (Picto TTS)<br>`tts.piper` (Piper)<br>`voicerss` (VoiceRSS)<br>`yandextts` (Yandex TTS) |

#### `chime_path`

| **Description:**     | The file path for the audio to insert **before** the TTS audio |
| -------------------- | -------------------------------------------------------------- |
| **Required:**        | No                                                             |
| **Example 1:**       | One of the Chime TTS presets:<br>`mp3_path_placeholder-bells`<br>`mp3_path_placeholder-bells_2`<br>`mp3_path_placeholder-bright`<br>`mp3_path_placeholder-chirp`<br>`mp3_path_placeholder-choir`<br>`mp3_path_placeholder-chord`<br>`mp3_path_placeholder-classical`<br>`mp3_path_placeholder-ding_dong`<br>`mp3_path_placeholder-drumroll`<br>`mp3_path_placeholder-dun_dun_dun`<br>`mp3_path_placeholder-error`<br>`mp3_path_placeholder-glockenspiel`<br>`mp3_path_placeholder-hail`<br>`mp3_path_placeholder-marimba`<br>`mp3_path_placeholder-mario_coin`<br>`mp3_path_placeholder-microphone_tap`<br>`mp3_path_placeholder-tada`<br>`mp3_path_placeholder-toast`<br>`mp3_path_placeholder-twenty_four`<br>`mp3_path_placeholder-sad_trombone`<br>`mp3_path_placeholder-whistle` |
| **Example 2:**       | Your own audio file from your local media library:<br>`/media/sounds/notification.mp3` |
| **Default:**         | None                                                           |

#### `end_chime_path`

| **Description:**     | The file path for the audio to insert **after** the TTS audio |
| -------------------- | -------------------------------------------------------------- |
| **Required:**        | No                                                             |
| **Example 1:**       | One of the Chime TTS presets:<br>`mp3_path_placeholder-bells`<br>`mp3_path_placeholder-bells_2`<br>`mp3_path_placeholder-bright`<br>`mp3_path_placeholder-chirp`<br>`mp3_path_placeholder-choir`<br>`mp3_path_placeholder-chord`<br>`mp3_path_placeholder-classical`<br>`mp3_path_placeholder-ding_dong`<br>`mp3_path_placeholder-drumroll`<br>`mp3_path_placeholder-dun_dun_dun`<br>`mp3_path_placeholder-error`<br>`mp3_path_placeholder-glockenspiel`<br>`mp3_path_placeholder-hail`<br>`mp3_path_placeholder-marimba`<br>`mp3_path_placeholder-mario_coin`<br>`mp3_path_placeholder-microphone_tap`<br>`mp3_path_placeholder-tada`<br>`mp3_path_placeholder-toast`<br>`mp3_path_placeholder-twenty_four`<br>`mp3_path_placeholder-sad_trombone`<br>`mp3_path_placeholder-whistle` |
| **Example 2:**       | Your own audio file from your local media library:<br>`/media/sounds/notification.mp3` |
| **Default:**         | None                                                           |

#### `delay`

| **Description:** | The delay (in milliseconds) to insert between the chime audio and the TTS audio |
| ---------------- | ------------------------------------------------------------------------------- |
| **Required:**    | No                                                                              |
| **Example:**     | `200`                                                                           |
| **Default:**     | `450`                                                                           |

#### `final_delay`

| **Description:** | The delay (in milliseconds) to insert after the chime audio and the TTS audio |
| ---------------- | ----------------------------------------------------------------------------- |
| **Required:**    | No                                                                            |
| **Example:**     | `200`                                                                         |
| **Default:**     | `0`                                                                           |

#### `tts_playback_speed`

| **Description:** | The playback speed for the TTS audio, between from 100% - 200% |
| ---------------- | ---------------------------------------------------------------|
| **Required:**    | No                                                             |
| **Example:**     | `120`                                                          |
| **Default:**     | `100`                                                          |

#### `volume_level`

| **Description:** | The volume level (between 0.0 - 1.0) to play the audio.<br>The original volume is restored after playback. |
| ---------------- | -----------------------------------------------------------------------------------------------------------|
| **Required:**    | No                                                                                                         |
| **Example:**     | `0.75`                                                                                                     |
| **Default:**     | `1.0`                                                                                                      |

#### `join_players`

| **Description:** | Play the audio simultaneously on multiple media_player entities (that support speaker groups). |
| ---------------- | -----------------------------------------------------------------------------------------------|
| **Required:**    | No                                                                                             |
| **Example:**     | `true`                                                                                         |
| **Default:**     | `false`                                                                                        |

#### `unjoin_players`

| **Description:** | Unjoin the speakers after playback has completed. |
| ---------------- | --------------------------------------------------|
| **Required:**    | No                                                |
| **Example:**     | `true`                                            |
| **Default:**     | `false`                                           |

#### `cache`

| **Description:** | Save generated audio to the cache for reuse in future service calls. |
| ---------------- | ---------------------------------------------------------------------|
| **Required:**    | No                                                                   |
| **Example:**     | `true`                                                               |
| **Default:**     | `false`                                                              |

#### `audio_conversion`

| **Description:** | Convert the generated audio via FFmpeg to work with Alexa speakers, or convert with any FFmpeg arguments. |
| ---------------- | ----------------------------------------------------------------------------|
| **Required:**    | No                                                                          |
| **Example:**     | `Alexa` or any FFmpeg arguments, eg: `-y -ac 2 -codec:a libmp3lame -b:a 48k -ar 24000 -write_xing 0` |
| **Default:**     | None                                                                        |

#### `announce`

| **Description:** | Current media paused the announcement and then resumed (on supported devices) |
| ---------------- | ------------------------------------------------------------------------------|
| **Required:**    | No                                                                            |
| **Example:**     | `true`                                                                        |
| **Default:**     | `false`                                                                       |

#### `options`

| **Description:** | YAML options field used by TTS services |
| ---------------- | ------------------------------------------------------------------------------|
| **Required:**    | No                                                                            |
| **Example:**     | voice: Wendy                                                                  |

---

### Additional Parameters
The following parameters can be used with select TTS platforms, as outlined below:

- [`language`](#language)
- [`tld`](#tld)
- [`gender`](#gender)

#### `language`

| **Description:** | The language to use for the TTS audio. This parameter is only supported by [Google Translate](https://www.home-assistant.io/integrations/google_translate/) and<br>[Nabu Casa Cloud TTS](https://www.nabucasa.com/config/tts/). This parameter should also be used to set [IBM Watson TTS](https://www.home-assistant.io/integrations/watson_tts/)'s `voice` value. |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Required:**    | No                                                                            |
| **Example:**     | `en`                                                                          |
| **Default:**     | None                                                                          |

#### `tld`

| **Description:**     | The domain region to use for a specific dialect/accent. Refer to the documentation for [Google Translate](https://www.home-assistant.io/integrations/google_translate/) |
| -------------------- | ------------------------------------------------------------------------------|
| **Required:**        | No                                                                            |
| **Example:**         | `com.au`                                                                      |
| **Default:**         | None                                                                          |
| **Possible Values:** | `com`<br>`co.uk`<br>`com.au`<br>`ca`<br>`co.in`<br>`ie`<br>`co.za`<br>`fr`<br>`com.br`<br>`pt`<br>`es` |

#### `gender`

| **Description:**     | Use a male or female voice [Nabu Casa Cloud TTS](https://www.nabucasa.com/config/tts/). |
| -------------------- | ----------------------------------------------------------------------------------------|
| **Required:**        | No                                                                                      |
| **Example:**         | `female`                                                                                |
| **Default:**         | None                                                                                    |
| **Possible Values:** | `male`<br>`female`                                                                      |

---

## YAML Examples
The following YAML examples cover additional features provided by the `chime_tts.say` service:

- [Basic TTS Audio](#basic-tts-audio)
- [TTS Audio with Chime](#tts-audio-with-chime)
  - [Use `chime_path` to play a chime before the TTS audio](#use-chime_path-to-play-a-chime-before-the-tts-audio)
  - [Use `end_chime_path` to play a chime after the TTS audio](#use-end_chime_path-to-play-a-chime-after-the-tts-audio)
  - [Use `chime_path` and `end_chime_path` to play a chime before and after TTS audio](#use-chime_path-and-end_chime_path-to-play-a-chime-before-and-after-tts-audio)
- [More complex examples](#more-complex-examples)
  - [Use `tts_playback_speed` to increase the TTS audio playback speed](#use-tts_playback_speed-to-increase-the-tts-audio-playback-speed)
  - [Use `language` and `tld` to play TTS audio with an Australian accent on the Google Translate TTS platform](#use-language-and-tld-to-play-tts-audio-with-an-australian-accent-on-the-google-translate-tts-platform)
  - [Use `join_players` to hear the announcement across multiple speakers at the same time (only on supported speakers)](#use-join_players-to-hear-the-announcement-across-multiple-speakers-at-the-same-time-only-on-supported-speakers)
  - [Full example](#full-example)

### Basic TTS Audio
All service calls to `chime_tts.say` must include one or more `media_player` entity targets, and a data object with the TTS `message` and `tts_platform` values:

```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
```

#### Use `chime_path` to play a chime before the TTS audio (using a 'Chime TTS' chime):
```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
  chime_path: mp3_path_placeholder-tada
```


#### Use `end_chime_path` to play a chime after the TTS audio (from your media folder)
```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
  end_chime_path: /media/sounds/doorbell.mp3
```

#### Use `chime_path` and `end_chime_path` to play a chime before and after TTS audio
```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
  chime_path: mp3_path_placeholder-drumroll
  end_chime_path: /media/sounds/doorbell.mp3
```

### More complex examples

#### Use `tts_playback_speed` to increase the TTS audio playback speed
```
service: chime_tts.say
data:
  chime_path: mp3_path_placeholder-tada
  message: The washing's done!
  tts_platform: amazon_polly
  tts_playback_speed: 120
target:
  entity_id:
    - media_player.kitchen
    - media_player.dining_room
```

#### Use `language` and `tld` to play TTS audio with an Australian accent on the [Google Translate TTS platform](#b-play-tts-audio-with-an-australian-accent-using-the-language-and-tld-parameters-on-the-google-translate-tts-platform)
```
service: chime_tts.say
data:
  chime_path: mp3_path_placeholder-tada
  message: The washing's done!
  tts_platform: google_translate
  language: en
  tld: com.au
target:
  entity_id:
    - media_player.kitchen
    - media_player.dining_room
```

#### Use `join_players` to hear the announcement across multiple speakers at the same time (only on supported speakers)
```
service: chime_tts.say
data:
  chime_path: mp3_path_placeholder-tada
  message: The washing's done!
  tts_platform: amazon_polly
  join_players: true
  unjoin_players: true
target:
  entity_id:
    - media_player.kitchen
    - media_player.dining_room
    - media_player.bedroom
```

#### Full example
```
service: chime_tts.say
data:
  chime_path: mp3_path_placeholder-drumroll
  end_chime_path: /media/sounds/cheer.mp3
  message: The washing's done!
  tts_platform: google_translate
  tts_playback_speed: 120
  volume_level: 0.7
  join_players: true
  unjoin_players: true
  cache: true
  announce: true
  language: en
  tld: com.au
target:
  entity_id:
    - media_player.kitchen
    - media_player.dining_room
    - media_player.bedroom
```
In this example:
- A drumroll is heard before the TTS audio (in an Australian accent at 120% speed), followed by a cheer sound effect from the media folder.
- The three speakers are joined together for simultaneous playback and unjoined afterwards.
- The volume is set to 70% for the announcement, and restored afterwards.
- The audio file generated is cached.
- If music was playing on the speakers before the service was called, it will be resumed afterwards.
