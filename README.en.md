<div align="center">

[Indonesia](README.md) · **English**

<img src="ikon.svg" width="96" alt="">

# ZENPLAY

**A light video and music player for Windows and Linux.**<br>
Translates English subtitles to Indonesian without the internet. Free, no ads, no account.

[**Download for Windows**](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Pemasang.exe) ·
[Portable Windows](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Portabel.zip) ·
[Linux](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Linux.zip) ·
[Website](https://zenplay-app.github.io/en/)

<img src="gambar/utama-en.webp" alt="ZENPLAY playing a film with subtitles and a floating control bar">

</div>

## What it does

- **English subtitles become Indonesian** with `Shift+J`, one film or a whole folder, without the internet.
- **Search the dialogue in all your films** with `Ctrl+/`, then go straight to the scene.
- **Learn a language**: press `D`, pick a word, see its meaning from a dictionary you add yourself, save it, then practise.
- **Skip intros and credits** with `K`.
- **A series library** that remembers the episode and the minute you stopped at.
- **Your phone as the remote** over the same Wi-Fi.
- **Play on TV**: Chromecast, Google TV, Android TV, or a TV that supports DLNA, with ZENPLAY as the remote.
- **Save clips** with `Ctrl+B` as MP4, GIF, or sound only, and **convert** your films.
- **DVD, Blu-ray and audio CD**, from a disc, an ISO or its folder. Locked discs are not opened.
- **Japanese, Korean and Chinese subtitles** become Indonesian or English, once their data is downloaded.
- **123 interface languages**: eight complete (Indonesian, English, Malay, Spanish, Portuguese, Japanese, Korean and Chinese), and 115 more with the main menus, buttons and settings, including Javanese, Surabaya Javanese, Sundanese, Minangkabau and Balinese. Except for Indonesian and English, the translations were made with the help of a machine and have not been checked by native speakers.
- **Almost every format**, including HEVC, AV1, HDR10 and Dolby Vision. Tested up to 8K.

<sub>"Play on TV" and disc playback have only been tested with simulated TVs and discs. If something looks wrong on yours, [report it](https://github.com/AuraXaviera/ZENPLAY/issues).</sub>

| Translation on your own computer | Dialogue search |
|---|---|
| ![Translated subtitles](gambar/baca-en.webp) | ![Dialogue search results](gambar/kalimat-en.webp) |
| **Word meanings** | **Light mode** |
| ![Word meaning card](gambar/kata-en.webp) | ![Sound and equalizer panel](gambar/suara-terang-en.webp) |

## Compared with PotPlayer

Measured in turns on one computer, with PotPlayer's graphics acceleration switched on.

| | ZENPLAY | PotPlayer |
|---|---|---|
| Memory while playing 4K HDR | **80 MB** | 202 MB |
| Memory while playing 1080p | **46 MB** | 66 MB |
| Graphics memory in 4K HDR | **289 MB** | 648 MB |
| Until the first picture shows | **0.46 s** | 1.9 s |
| Load on one CPU core in 4K HDR | **8.2%** | 12.3% |
| Load on one CPU core in 1080p | **2.9%** | 16.9% |

<sub>28 December 2026, ZENPLAY 0.6.0 and PotPlayer 26.10.21, Core i5-10500, GTX 1650 SUPER, Windows 11, 60 fps test videos without sound, windows of equal size, medians of 4 to 8 runs. PotPlayer's playlist was open, as it is by default, so its video was shown smaller. Results on your computer may differ. A feature comparison with VLC is on the [website](https://zenplay-app.github.io/en/#pilih).</sub>

## Installing

**Windows 10 and 11 (64-bit).** Run `ZENPLAY-Pemasang.exe`. The installer is not digitally signed yet, so Windows may warn you: choose "More info", then "Run anyway".

**Ubuntu 26.04 (Intel or AMD 64-bit).** Extract `ZENPLAY-Linux.zip`, open a terminal in the folder, then:

    bash pasang.sh

**Updating.** Press `F5`, open About, then "Check" on the Updates row.

## Licence

ZENPLAY is free for personal use and other noncommercial purposes, under the [PolyForm Strict License 1.0.0 and its additional terms](LICENSE).

| | |
|---|---|
| Using it at home, at school, or in a non-profit | Allowed, free |
| Sharing the official download link | Always allowed |
| Redistributing its files, selling it, changing it, or including it in another product | Needs written permission and a paid licence |
| Using it for a business | Needs written permission and a paid licence |

Want to use it for a business? [Ask here](https://github.com/AuraXaviera/ZENPLAY/issues). Version 0.8.0 and earlier stay under GPL-3.0.

Built with [mpv](https://mpv.io) and [FFmpeg](https://ffmpeg.org) (LGPL 2.1; their source code is in every release). The translation data is from [Mozilla](https://github.com/mozilla/translations). The films in the pictures are our own illustrations.

Found a problem? [Report it here](https://github.com/AuraXaviera/ZENPLAY/issues).
