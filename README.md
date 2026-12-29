CLAVIS FOR FIRE TABLET, ANDROID, IPHONE AND IPAD  |  Copyright (c) 2026 Yannie D. Forest. All rights reserved.
NO LICENCE IS GRANTED. See `Fire tablet project/LICENCE.txt` and `iphone-ipad/LICENCE.txt`.

# Clavis for tablets and phones

<!-- download:begin -->
## Download Clavis

Each device's newest build is on its repository's Releases page, named "Clavis <build> for <device> (<day>)" and marked the latest. The links below always give that newest build. Every file of this device's newest build is on [the Releases page](https://github.com/DevGroup2313/Clavis-IOS-Android/releases/latest).

| Your device | Download | How to install |
| --- | --- | --- |
| **Mac** | [Clavis-Mac.zip](https://github.com/DevGroup2313/Clavis-Mac/releases/download/clavis-mac/Clavis-Mac.zip) | Unzip it and drag the app to Applications. The first time, right-click it and choose Open (on macOS 15 and later: System Settings, Privacy and Security, Open Anyway). |
| **Windows** | [Clavis-Windows-Setup.exe](https://github.com/DevGroup2313/Clavis-Window/releases/download/clavis-windows/Clavis-Windows-Setup.exe) (the installer), or [Clavis-Windows.zip](https://github.com/DevGroup2313/Clavis-Window/releases/download/clavis-windows/Clavis-Windows.zip) (one program, no install) | Double-click it. If SmartScreen warns, choose More info, then Run anyway. It needs no administrator password. |
| **iPhone and iPad** | [Clavis.ipa](https://github.com/DevGroup2313/Clavis-IOS-Android/releases/download/clavis-ios/Clavis.ipa) | On a computer (Windows or Mac), open Sideloadly, connect the iPhone or iPad with its cable, drag the file into Sideloadly, type your Apple ID and press Start. With a free Apple ID it must be installed again this way every 7 days; your work stays. |
| **Fire tablet and Android** | [clavis.apk](https://github.com/DevGroup2313/Clavis-IOS-Android/releases/download/clavis-apk/clavis.apk) | Open it on the tablet and tap Install (allow apps from unknown sources once). A new build installs over the old one and keeps your work. |

<!-- download:end -->


The Offline Project's search engine, as an app for a Fire tablet or any Android device, and for iPhone and iPad.
Everything in this repository is written by `tools/make_apps.py` in DevGroup2313/Clavis-Mac (the app's own sources live
there); change it there, not here.

**Fire tablet, Android**: from the Releases page, download `clavis.apk` on the tablet and open it (allow your browser
to install apps when it asks). Every build is signed with the same key, so a new one installs over the old one and
keeps your library. Uninstall: hold Clavis's icon, Uninstall.

**iPhone, iPad**: from the Releases page, download `Clavis.ipa` on a computer, open Sideloadly, connect the iPhone or
iPad with its cable, drag `Clavis.ipa` in and press Start, as the family's apps are installed. Uninstall: hold its
icon, Remove App.

Every change to `Fire tablet project/` or `iphone-ipad/` builds it again on GitHub (`.github/workflows/clavis-apk.yml`,
`.github/workflows/clavis-ios.yml`) and publishes it.
