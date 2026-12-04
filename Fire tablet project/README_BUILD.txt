CLAVIS  |  Copyright (c) 2026 Yannie D. Forest. All rights reserved. NO LICENCE IS GRANTED.

Clavis for Fire tablet and Android
=====================================

INSTALL. On the tablet, open the Releases page of this repository ("clavis-apk"), tap clavis.apk, then open it
from Downloads and press Install. The first time, the tablet asks to allow installs from the browser (Silk): allow
it. Each new build installs over the old one and keeps your library.

UNINSTALL. Hold the seal on the home screen, then Uninstall (or Settings, Apps & Notifications, Clavis, Uninstall).

EN FRANÇAIS. Sur la tablette, téléchargez clavis.apk depuis la page Releases, ouvrez-le depuis Téléchargements et
appuyez sur Installer. Pour désinstaller : maintenez le sceau appuyé, puis Désinstaller.

HOW IT IS MADE. A web view holds the page the app carries (app/src/main/assets/clavis.html), served from the app at
https://appassets.androidplatform.net, so the library persists on the tablet. GitHub builds it with Gradle 8.7
(.github/workflows/clavis-apk.yml). The app is signed with the same key every time, so updates install over each
other; the key is never among this project's files (SIGNING.txt says where it comes from).
