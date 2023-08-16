# `chime_tts.say` Service

The `chime_tts.say` service can play to multiple `media_player` targets and supports the following a number of features.

The simplest use case includes the `tts_platform`, `message` and chime before (`chime_path`) or after (`end_chime_path`) the TTS messahe:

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

## `chime_path'
You can use any of the in-built audio files shipped with Chime TTS, located in the [`custom_components/chime_tts/mp3s`](https://github.com/nimroddolev/chime_tts/tree/main/custom_components/chime_tts/mp3s) folder.



| Name                   | YAML Key             | Required? | Description                                                                                                                                                          | Default |
| ---------------------- | -------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Chime Path             | `chime_path`         |           | Either an audio preset or a local audio file path to be played **before** the TTS message.                                                                           | None    |
| End Chime Path         | `end_chime_path`     |           | Either an audio preset or a local audio file path to be played **after** the TTS message.                                                                            | None    |
| Delay                  | `delay`              |           | Delay (ms) between chime audio and the TTS message.                                                                                                                  | 450ms   |
| Final Delay            | `final_delay`        |           | Final delay (ms) added after playback (useful for queued calls).                                                                                                                   | 0ms   |
| Message                | `message`            | Required  | The text to be converted into TTS audio.                                                                                                                             | None    |
| TTS Platform           | `tts_platform`       | Required  | TTS platform to be used to create TTS audio. **Note:** the [TTS platforms](https://www.home-assistant.io/integrations/#text-to-speech) must be installed separately. | None    |
| TTS Playback Speed     | `tts_playback_speed` |           | The desired playback speed for the TTS audio, anywhere from 100% - 200%.                                                                                             | 100     |
| Volume Level           | `volume_level`       |           | The volume level (between 0.0 - 1.0) to play the audio. The original value will be restored after playback.                                                          | 1.0     |
| Join Players           | `join_players`       |           | Play the audio simultaneously on media_players (that support speaker groups).                                                                          | False   |
| Cache                  | `cache`              |           | Save generated audio to the cache for reuse in future service calls.                                                                                                 | False   |
| Announce               | `announce`           |           | Stops current media during the announcement and then resume (on supported devices).                                                                                                | False   |

#### Additional parameters (not supported by all TTS platforms)
| Name     | Parameter  | Required? | Description                | Supported TTS Platforms                                                                                                                       | Default |
| -------- | ---------- | --------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Language | `language` |           | The speech language to use | [Google Translate](https://www.home-assistant.io/integrations/google_translate/), [Nabu Casa Cloud TTS](https://www.nabucasa.com/config/tts/) | None    |
| TLD      | `tld`      |           | The dialect domain         | [Google Translate](https://www.home-assistant.io/integrations/google_translate/)                                                              | None    |
| Gender   | `gender`   |           | Use a male or female voice | [Nabu Casa Cloud TTS](https://www.nabucasa.com/config/tts/)                                                                                   | None    |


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