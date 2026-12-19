# Design Tree

Native Android app for mechanical design projects. This repository hosts the
app builds so the app itself can check for updates.

## Releases

Every release carries one APK asset named `DesignTree.apk`. The release tag is
the app version, for example `v3.3`.

- Latest release page: https://github.com/ahmedsayed-taha/designtree/releases/latest
- Latest APK, stable link: https://github.com/ahmedsayed-taha/designtree/releases/latest/download/DesignTree.apk

## In-app update check

1. `GET https://api.github.com/repos/ahmedsayed-taha/designtree/releases/latest`
2. Read `tag_name` (for example `v3.3`) and compare it with the installed version.
3. If it is newer, download
   `https://github.com/ahmedsayed-taha/designtree/releases/latest/download/DesignTree.apk`
   and hand the file to the Android package installer.

The GitHub API allows 60 unauthenticated requests per hour per IP address.

No secrets or signing keys are stored in this repository.
