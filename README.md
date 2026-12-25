<img src="icon.svg" alt="" width="84">

# Lumen for Android

A gallery that understands your photos and keeps every one of them on your phone. Search in your own words, people and pets, albums that fill themselves, a photo and video editor. It has no internet permission at all.

**[Download Lumen.apk](https://github.com/Akspro2006/lumen-download/releases/latest/download/Lumen.apk)** · about 1.2 GB · [what it can do](https://lumenphotos.pages.dev)

**[Download Lumen-Lite.apk](https://github.com/Akspro2006/lumen-download/releases/latest/download/Lumen-Lite.apk)** · about 1.0 GB · for older phones with a 32-bit Android. It can do the same, except searching with whole sentences.

Not sure which one? Take Lumen. If Android says that it is not compatible with your phone, take Lumen Lite.

## Installing

1. Your phone needs Android 10 or newer and about 4.5 GB of free space while it installs: Android keeps the file several times until it is done. Afterwards you can delete the downloaded file; Lumen then takes about 2 GB. 6 GB of memory or more is best for Lumen; Lumen Lite was tried on a phone with 4 GB.
2. Open the link above on the phone, and open the file when it has arrived.
3. Android asks once whether your browser may install apps. Allow it, then tap **Install**. Play Protect may ask too, because Lumen does not come from the Play Store.
4. Lumen takes a quick look at every photo first, so search works soon. Reading them thoroughly takes longer; it goes on with the screen off, and a notification says how far it is.

A new version is installed over the old one; albums, names and settings stay. Lumen cannot look for new versions by itself, because it never goes online.

The checksum (SHA-256) of every file is in its [release](https://github.com/Akspro2006/lumen-download/releases).

## Licences

Lumen is a free student project for study and research. It is not a business, and **it may not be used or sold commercially**, because some of the AI models inside do not allow that:

| Model | What for | Licence |
|---|---|---|
| MobileCLIP2-S0 (Apple) | search | [Apple Machine Learning Research Model License](https://huggingface.co/apple/MobileCLIP2-S0): research only |
| InsightFace buffalo_s | faces | [non-commercial research only](https://github.com/deepinsight/insightface#license) |
| YOLO-World-S (Tencent) | things in photos | [GPL-3.0](https://github.com/AILab-CVC/YOLO-World/blob/master/LICENSE), source: [AILab-CVC/YOLO-World](https://github.com/AILab-CVC/YOLO-World) |

Apple Machine Learning Research Model is licensed under the Apple Machine Learning Research Model License Agreement; its text part was changed to 8 bits for Lumen. Lumen is not connected with Apple, Google, Meta, Samsung or Tencent.

All other models and libraries are under MIT, BSD, Apache 2.0 or the ML Kit terms. [LICENCES.txt](LICENCES.txt) has the full list and texts; the app shows the same under Settings.

Lumen is given as it is, without any warranty. Keep a backup of photos you care about.
