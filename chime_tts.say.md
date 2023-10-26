# `chime_tts.say` Service

The `chime_tts.say` service joins together audio files and TTS audio, and streams it to multiple `media_player` targets and supports a number of features.

[Parameters](#parameters)
- [Standard Parameters](#standard-parameters)
- [Additional Parameters (not supported by all TTS platforms)](#additional-parameters-not-supported-by-all-tts-platforms)

[YAML Examples](#yaml-examples)
- [Basic TTS Audio](#basic-tts-audio)
- [TTS Audio with Chime](#tts-audio-with-chime)
- [More complex examples](#more-complex-examples)

---

## Parameters

- [Standard Parameters](#standard-parameters)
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
  - [`announce`](#announce)
  - [`options`](#options)
- [Additional Parameters (not supported by all TTS platforms)](#additional-parameters-not-supported-by-all-tts-platforms)
  - [`language`](#language)
  - [`tld`](#tld)
  - [`gender`](#gender)


### Standard Parameters

#### `message`

| **Description:** | The text to be converted into TTS audio. |
| ---------------- | ---------------------------------------- |
| **Required:**    | Yes                                      |
| **Example:**     | `The washing's done!`                    |
| **Default:**     | None                                     |

#### `tts_platform`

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
| **Example 1:**       | One of the Chime TTS presets:<br>`custom_components/chime_tts/mp3s/bells.mp3`<br>`custom_components/chime_tts/mp3s/bells_2.mp3`<br>`custom_components/chime_tts/mp3s/bright.mp3`<br>`custom_components/chime_tts/mp3s/chirp.mp3`<br>`custom_components/chime_tts/mp3s/choir.mp3`<br>`custom_components/chime_tts/mp3s/chord.mp3`<br>`custom_components/chime_tts/mp3s/classical.mp3`<br>`custom_components/chime_tts/mp3s/ding_dong.mp3`<br>`custom_components/chime_tts/mp3s/drumroll.mp3`<br>`custom_components/chime_tts/mp3s/dun_dun_dun`<br>`custom_components/chime_tts/mp3s/error.mp3`<br>`custom_components/chime_tts/mp3s/glockenspiel.mp3`<br>`custom_components/chime_tts/mp3s/hail.mp3`<br>`custom_components/chime_tts/mp3s/marimba.mp3`<br>`custom_components/chime_tts/mp3s/mario_coin.mp3`<br>`custom_components/chime_tts/mp3s/microphone_tap`<br>`custom_components/chime_tts/mp3s/tada.mp3`<br>`custom_components/chime_tts/mp3s/toast`<br>`custom_components/chime_tts/mp3s/twenty_four.mp3`<br>`custom_components/chime_tts/mp3s/sad_trombone.mp3`<br>`custom_components/chime_tts/mp3s/whistle` |
| **Example 2:**       | Your own audio file from your local media library:<br>`/media/sounds/notification.mp3` |
| **Default:**         | None                                                           |

#### `end_chime_path`

| **Description:**     | The file path for the audio to insert **after** the TTS audio |
| -------------------- | -------------------------------------------------------------- |
| **Required:**        | No                                                             |
| **Example 1:**       | One of the Chime TTS presets:<br>`custom_components/chime_tts/mp3s/bells.mp3`<br>`custom_components/chime_tts/mp3s/bells_2.mp3`<br>`custom_components/chime_tts/mp3s/bright.mp3`<br>`custom_components/chime_tts/mp3s/chirp.mp3`<br>`custom_components/chime_tts/mp3s/choir.mp3`<br>`custom_components/chime_tts/mp3s/chord.mp3`<br>`custom_components/chime_tts/mp3s/classical.mp3`<br>`custom_components/chime_tts/mp3s/ding_dong.mp3`<br>`custom_components/chime_tts/mp3s/drumroll.mp3`<br>`custom_components/chime_tts/mp3s/dun_dun_dun`<br>`custom_components/chime_tts/mp3s/error.mp3`<br>`custom_components/chime_tts/mp3s/glockenspiel.mp3`<br>`custom_components/chime_tts/mp3s/hail.mp3`<br>`custom_components/chime_tts/mp3s/marimba.mp3`<br>`custom_components/chime_tts/mp3s/mario_coin.mp3`<br>`custom_components/chime_tts/mp3s/microphone_tap`<br>`custom_components/chime_tts/mp3s/tada.mp3`<br>`custom_components/chime_tts/mp3s/toast`<br>`custom_components/chime_tts/mp3s/twenty_four.mp3`<br>`custom_components/chime_tts/mp3s/sad_trombone.mp3`<br>`custom_components/chime_tts/mp3s/whistle` |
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

### Additional parameters (not supported by all TTS platforms)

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

# Table of Contents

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

### TTS Audio with Chime
Audio files ("chimes") can be added before and/or after the TTS audio, with `chime_path` and `end_chime_path`, respectively:

#### Use `chime_path` to play a chime before the TTS audio
```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
  chime_path: custom_components/chime_tts/mp3s/drumroll.mp3
```

#### Use `end_chime_path` to play a chime after the TTS audio
```
service: chime_tts.say
target:
  entity_id:
    - media_player.living_room
data:
  tts_platform: google_translate
  message: Hello world!
  end_chime_path: custom_components/chime_tts/mp3s/tada.mp3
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
  chime_path: custom_components/chime_tts/mp3s/drumroll.mp3
  end_chime_path: custom_components/chime_tts/mp3s/tada.mp3
```

### More complex examples

#### Use `tts_playback_speed` to increase the TTS audio playback speed
```
service: chime_tts.say
data:
  chime_path: custom_components/chime_tts/mp3s/tada.mp3
  message: The washing's done!
  tts_platform: amazon_polly
  tts_playback_speed: 120
target:
  entity_id:
    - media_player.kitchen
    - media_player.dining_room
```

#### Use `language` and `tld` to play TTS audio with an Australian accent on the Google Translate TTS platform](#b-play-tts-audio-with-an-australian-accent-using-the-language-and-tld-parameters-on-the-google-translate-tts-platform)
```
service: chime_tts.say
data:
  chime_path: custom_components/chime_tts/mp3s/tada.mp3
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
  chime_path: custom_components/chime_tts/mp3s/tada.mp3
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
  chime_path: custom_components/chime_tts/mp3s/drumroll.mp3
  end_chime_path: custom_components/chime_tts/mp3s/tada.mp3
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
- A drumroll is heard before the TTS audio (in an Australian accent at 120% speed), followed by a "ta-da!".
- The three speakers are joined together for simultaneous playback and unjoined afterwards.
- The volume is set to 70% for the announcement, and restored afterwards.
- The audio file generated is cached.
- If music was playing on the speakers before the service was called, it will be resumed afterwards.
