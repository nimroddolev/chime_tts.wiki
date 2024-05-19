# [‼️ This page has been replaced. Click here for the current version](https://nimroddolev.github.io/chime_tts/docs/quick-start/installing-chime-tts)

# Installing Chime TTS

## 1. Installation

The easiest way to install Chime TTS is though [HACS (the Home Assistant Community Store)](https://hacs.xyz/)

### Via HACS (Recommended)

1. If you don't have HACS installed yet, follow the [official installation guide](https://hacs.xyz/docs/installation/manual). 

2. Add the Chime TTS repository to HACS by clicking here:
<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=nimroddolev&repository=chime_tts&category=integration" title="Chime TTS HACS repository" target="_blank"><img loading="lazy" src="https://my.home-assistant.io/badges/hacs_repository.svg"></a>

3. Click `ADD`:
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/add_custom_repository-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/add_custom_repository-light.png">
<img src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/add_custom_repository-dark.png">

4. Click `DOWNLOAD`:
<img src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/download_button.png" style="height:80%">

5. Restart Home Assistant.

Or:

### Manual Installation

1. Using your file browser of choice open the directory for your HA configuration (where you find configuration.yaml).
2. Create a ```custom_components``` directory if it does not already exist.
3. Add a subdirectory inside ```custom_components``` named ```chime_tts```.
4. Download all the files from the ```custom_components/chime_tts/``` directory in this repository.
5. Place them into the new ```custom_components/chime_tts``` directory you created.
6. Restart Home Assistant.

---
## NOTE: If you are not using running Home Assistant Operating System (HAOS) please make sure to install ffmpeg.
---

## 2. Add the Chime TTS Integration

1. Click this button:
<a href="https://my.home-assistant.io/redirect/config_flow_start/?domain=chime_tts" rel="nofollow"><img src="https://camo.githubusercontent.com/637fd24a458765d763a6dced4b312c503f54397bdd9b683584ef8054f305cd7f/68747470733a2f2f6d792e686f6d652d617373697374616e742e696f2f6261646765732f636f6e6669675f666c6f775f73746172742e737667" alt="Open your Home Assistant instance and start setting up a new integration." data-canonical-src="https://my.home-assistant.io/badges/config_flow_start.svg" style="max-width: 100%;"></a> to add the integration.

2. Click `OK`:
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/setup-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/setup-light.png">
<img src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/setup-dark.png">

3. Click `FINISH`
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/success-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/success-light.png">
<img src="https://raw.githubusercontent.com/nimroddolev/chime_tts/main/images/wiki/installation/success-dark.png">

### You should now be ready to start using Chime TTS!

