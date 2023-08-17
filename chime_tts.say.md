# `chime_tts.say` Service

The `chime_tts.say` service can play to multiple `media_player` targets and supports a number of features.

## Parameters

These tables lists all available parameters and examples for how to use them are included below.


### Standard Parameters
#### `message` string
#### `tts_platform` string
#### `chime_path` string
#### `end_chime_path` string
#### `delay` integer
#### `final_delay` integer
#### `tts_playback_speed` integer
#### `volume_level` float
#### `join_players` boolean
#### `cache` boolean
#### `announce` boolean
### Additional parameters (not supported by all TTS platforms)
#### `language` string
#### `tld` string
#### `gender` string

---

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
| **Possible Values:** | `amazon_polly`<br>`baidu`<br>`google_cloud`<br>`google_translate`<br>`watson_tts`<br>`marytts`<br>`microsoft`<br>`cloud_say`<br>`picotts`<br>`tts.piper`<br>`voicerss`<br>`yandextts` |

#### `chime_path`

| **Description:**     | The file path for the audio to insert **before** the TTS audio |
| -------------------- | -------------------------------------------------------------- |
| **Required:**        | No                                                             |
| **Example 1:**       | One of the Chime TTS presets:<br>`custom_components/chime_tts/mp3s/bells.mp3`<br>`custom_components/chime_tts/mp3s/bells_2.mp3`<br>`custom_components/chime_tts/mp3s/bright.mp3`<br>`custom_components/chime_tts/mp3s/chirp.mp3`<br>`custom_components/chime_tts/mp3s/choir.mp3`<br>`custom_components/chime_tts/mp3s/chord.mp3`<br>`custom_components/chime_tts/mp3s/classical.mp3`<br>`custom_components/chime_tts/mp3s/ding_dong.mp3`<br>`custom_components/chime_tts/mp3s/drumroll.mp3`<br>`custom_components/chime_tts/mp3s/error.mp3`<br>`custom_components/chime_tts/mp3s/glockenspiel.mp3`<br>`custom_components/chime_tts/mp3s/hail.mp3`<br>`custom_components/chime_tts/mp3s/marimba.mp3`<br>`custom_components/chime_tts/mp3s/mario_coin.mp3`<br>`custom_components/chime_tts/mp3s/tada.mp3`<br>`custom_components/chime_tts/mp3s/twenty_four.mp3` |
| **Example 2:**       | Your own audio file from your local media library:<br>`/media/sounds/notification.mp3` |
| **Default:**         | None                                                           |

#### `end_chime_path`

| **Description:**     | The file path for the audio to insert **after** the TTS audio |
| -------------------- | -------------------------------------------------------------- |
| **Required:**        | No                                                             |
| **Example 1:**       | One of the Chime TTS presets:<br>`custom_components/chime_tts/mp3s/bells.mp3`<br>`custom_components/chime_tts/mp3s/bells_2.mp3`<br>`custom_components/chime_tts/mp3s/bright.mp3`<br>`custom_components/chime_tts/mp3s/chirp.mp3`<br>`custom_components/chime_tts/mp3s/choir.mp3`<br>`custom_components/chime_tts/mp3s/chord.mp3`<br>`custom_components/chime_tts/mp3s/classical.mp3`<br>`custom_components/chime_tts/mp3s/ding_dong.mp3`<br>`custom_components/chime_tts/mp3s/drumroll.mp3`<br>`custom_components/chime_tts/mp3s/error.mp3`<br>`custom_components/chime_tts/mp3s/glockenspiel.mp3`<br>`custom_components/chime_tts/mp3s/hail.mp3`<br>`custom_components/chime_tts/mp3s/marimba.mp3`<br>`custom_components/chime_tts/mp3s/mario_coin.mp3`<br>`custom_components/chime_tts/mp3s/tada.mp3`<br>`custom_components/chime_tts/mp3s/twenty_four.mp3` |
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

| **Description:** | Play the audio simultaneously on multiple media_players (that support speaker groups). |
| ---------------- | ---------------------------------------------------------------------------------------|
| **Required:**    | No                                                                                     |
| **Example:**     | `true`                                                                                 |
| **Default:**     | `false`                                                                                |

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

| **Description:**     | Use a male or female voice | [Nabu Casa Cloud TTS](https://www.nabucasa.com/config/tts/). |
| -------------------- | ------------------------------------------------------------------------------------------|
| **Required:**        | No                                                                                        |
| **Example:**         | `female`                                                                                  |
| **Default:**         | None                                                                                      |
| **Possible Values:** | `male`<br>`female`                                                                        |

---

## Examples

### Basic
In the simplest use case you should include your `media_player` entity targets and in the data, your TTS `message`, `tts_platform` and chime audio (`chime_path` and/or `end_chime_path`):

```
service: chime_tts.say
target:
  entity_id:
    - media_player.homepod_mini
data:
  message: Hello world!
  tts_platform: google_translate
  chime_path: custom_components/chime_tts/mp3s/bright.mp3
```


### Example

```
service: chime_tts.say
data:
  chime_path: custom_components/chime_tts/mp3s/tada.mp3
  message: The washing's done!
  tts_platform: google_translate
  tts_playback_speed: 120
  volume_level: 0.7
  cache: true
  announce: true
  language: en
  tld: com.au
target:
  entity_id:
    - media_player.homepod_mini
    - media_player.kitchen
```