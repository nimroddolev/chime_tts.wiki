# Chime TTS Documentation

## Table of Contents

- [What is Chime TTS?](What-is-Chime-TTS?)
- [Features](Features)
- [Quick Start](https://github.com/nimroddolev/chime_tts/wiki/Home/_edit#quick-start)
- [Quick Start](Quick-Start)
- [Services](Services)
- [Support and Discussion](Support-and-Discussion)

## What is Chime TTS?

### The Problem:

<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/no_chime_tts-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/no_chime_tts-light.png">
<img alt="Latency is introduced between the notification chime and the TTS audio" src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/no_chime_tts-dark.png">

Home Assistant allows audio files and Text-To-Speech (TTS) audio messages to be played on speakers around your home. While TTS messages are a great way to provide updates based on real-time events, the audience often misses the start of the message - only realizing part way through it that it started playing.

Adding a notification chime before the TTS audio solves this problem, in theory, but in practice it introduces delay between the two snippets of audio, caused by latency from both network requests to the cloud TTS platform, and audio processing & networking delays before playback begins on the speakers.

### The Solution:

<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/wuth_chime_tts-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/with_chime_tts-light.png">
<img alt="Chime TTS removes the latency between the notification chime and the TTS audio" src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/home/with_chime_tts-dark.png">

Chime TTS is a custom Home Assistant integration that solves this issue by stitching these audio files together. Chime TTS generates a single audio file locally on your Home Assistant device, and plays it to your speakers in a single event, eliminating any lag.

***

## Features

Chime TTS offers various features that enhance TTS audio playback experience:

- **No lag or timing issues:** Precise timing between audio files without cloud TTS delays.
- **Customizable audio cues:** Play preset or custom audio before and after TTS messages.
- **Flexible TTS platform selection:** Supports various [TTS platform integrations](https://www.home-assistant.io/integrations/#text-to-speech).
- **Easy service invocation:** Use the 'say' service in automations and scripts.
- **Set media player notification volume:** Restore volume after playback.
- **Configurable TTS playback speed:** Control playback speed.
- **Configurable delay:** Set custom delays between audio and TTS.
- **Caching:** Cache audio for faster playback.
- **Speaker Groups:** Group speakers for simultaneous playback.

## Quick Start

Learn how to get started with Chime TTS quickly:

- [Installation](Installation): Install Chime TTS via HACS or manually.
- [Add the Integration](https://github.com/nimroddolev/chime_tts/wiki/Installation#2-add-the-chime-tts-integration): Set up Chime TTS in Home Assistant.

## Services

Discover the available services and their parameters:

- [chime_tts.say](chime_tts.say): Play audio and TTS messages with various settings.
- [chime_tts.clear_cache](chime_tts.clear_cache): Clear generated audio cache.

## Support and Discussion

For questions, suggestions, and community discussion about Chime TTS, visit our [Community Forum](https://community.home-assistant.io/t/chime-tts-play-audio-before-after-tts-audio-lag-free/578430).

## Show Your Support

If you find Chime TTS useful, consider showing your support by [buying me a coffee](https://www.buymeacoffee.com/nimroddolev).

[forum-shield]: https://img.shields.io/badge/community-forum-brightgreen.svg?style=popout
[forum]: https://community.home-assistant.io/t/chime-tts-play-audio-before-after-tts-audio-lag-free/578430
