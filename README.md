CLAVIS FOR FIRE TABLET, ANDROID, IPHONE AND IPAD  |  Copyright (c) 2026 Yannie D. Forest. All rights reserved.
NO LICENCE IS GRANTED. See `Fire tablet project/LICENCE.txt` and `iphone-ipad/LICENCE.txt`.

# Clavis for tablets and phones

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
