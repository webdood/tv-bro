# webdoodjarvis — our TV Bro fork

Branch `webdoodjarvis` of [webdood/tv-bro](https://github.com/webdood/tv-bro) (fork of truefedex/tv-bro).
Pushes go to `origin` (webdood/tv-bro) only, never to `upstream`, and never forced.

## What differs from upstream
- **Rebrand:** `applicationId` `com.webdood.webdoodjarvis`, app name *webdoodjarvis*. Installs side-by-side with
  stock TV Bro (`com.phlox.tvwebbrowser`).
- **Cursor OFF by default:** the TV D-pad sends real keydown events (Arrows 37-40, Enter 13) to the page, for both
  the WebView and Gecko engines (direct navigation in `CursorLayout`, `WebViewEx`, `GeckoViewWithVirtualCursor`).
- **No debug `.dev` suffix:** upstream adds `applicationIdSuffix ".dev"` to debug builds; removed so debug builds
  install over `com.webdood.webdoodjarvis`.

## Current state (2026-12-12)
- Version **3.2.1**: upstream master merged into `webdoodjarvis` (merge `066478c7`), then `.dev` suffix dropped (`17e16a37`).
- Installed on the Hisense Google TV (192.168.0.24). It is the primary browser for pages pushed by smartTV-app
  (`show_jarvis` / `show_url`, the Jarvis Voice NOC buttons); stock TV Bro is the fallback.
- If the app shows "Can not link to WebView component", its process outlived a WebView update: force-stop it and
  open the page again (smartTV-app's push does this retry automatically).

## Build and install (flavor `genericGeckoExcluded`, debug)
```
./gradlew :app:assembleGenericGeckoExcludedDebug      # JDK 21, Gradle 9.9.2
```
Then sign with the G1 debug keystore `W:\toolchain\android-user\debug.keystore` (apksigner) so
`adb install -r` upgrades the installed app in place, and install:
```
adb -s 192.168.0.24:5555 install -r webdoodjarvis-3.2.1-debug.apk
```

## Updating from upstream
```
git fetch upstream
git merge upstream/master        # on branch webdoodjarvis; keep the appId, cursor-OFF and no-.dev changes
git push origin webdoodjarvis
```
