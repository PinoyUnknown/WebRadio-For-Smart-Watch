# WebRadio Watch — Standalone Wear OS Smartwatch App (`v1.0.0`)

**Folder:** `WebRadio-For-SmartWatch/` *(separate from `WebRadio/` phone app & `WebRadio-Extension/` Chrome/Edge extension)*  
**Package ID:** `com.WebRadioWatch.FuturisticSoftwares` *(overridable via `-PwrWatchAppId=...`)*  
**Version:** `1.0.0` (`versionCode 1`) · **SDK:** `minSdk 30` (Wear OS 3.0+) · `targetSdk 36` (Android 16)  
**Developed by:** FuturisticSoftwares | Owner: Cabin Castle  

100% **native Kotlin** standalone Wear OS smartwatch radio tuner — **zero WebView**, **zero Google Play Services dependencies**, **true `#000000` OLED black UI**, and **full round & square screen support**.

## Supported Smartwatches (Wear OS 3 / 4 / 5 / 6)
- **Samsung:** Galaxy Watch 4, Watch 4 Classic, Watch 5, Watch 5 Pro, Watch 6, Watch 6 Classic, Watch FE, Watch 7, Watch Ultra *(including rotating bezel control!)*
- **Google:** Pixel Watch 1, Pixel Watch 2, Pixel Watch 3 *(including rotary crown control!)*
- **Other Wear OS Watches:** OnePlus Watch 2 / 3, Mobvoi TicWatch Pro 3 / 5 / Atlas, Xiaomi Watch 2 / 2 Pro, Fossil Gen 6, Oppo Watch X, Tag Heuer Connected.

> **Honest Platform Note:** Smartwatches running non-Android proprietary operating systems cannot run Android `.apk`/`.aab` files: **Apple Watch** (requires macOS + Xcode + Swift), **Garmin / Fitbit / Zepp / Huawei LiteOS**, and discontinued pre-2021 **Samsung Tizen** watches (Galaxy Watch 1/2/3 — Samsung retired Tizen Watch store services on Sept 30, 2025).

## Features
- **Standalone Wi-Fi / LTE / Bluetooth Tether:** Works directly on your wrist without a companion phone app.
- **64 Pre-Verified Live International Stations (33 Countries + 8 Podcasts):** Instant playback out of the box, plus 1-tap live HTTPS directory sync via `radio-browser.info`.
- **AndroidX Media3 `ExoPlayer` + HLS:** Volatile RAM-only live buffer (`12s–36s`, zero offline stream recording or looping), authentic `stagefright/1.2` User-Agent, strict **Channel Lock**, 4-second rebuffer debounce, and live **ICY song titles (`♫`)**.
- **3 Zero-Internet Offline Ambient DSP Synths (Native `AudioTrack`):** `Deep Space 432Hz`, `Cyber Rain Focus`, and `Starship Cabin Hum` — play anywhere with 0 KB data usage.
- **3 OLED Neon Visualizers:** `ORBITAL` (bezel-hugging 48-tick radar), `BARS` (neon EQ spectrum), and `WAVE` (dual cyan/emerald laser sine).
- **Hardware Controls:** Rotating bezel / crown adjusts volume on Player screen and scrolls Stations/Offline/Settings lists. Full `MediaSession` support for **Galaxy Buds / Pixel Buds / Bluetooth earbuds** & watch speaker.
- **Background Playback & Sleep Timer:** `FOREGROUND_SERVICE_MEDIA_PLAYBACK` with ongoing media notification (`Prev / Play-Pause / Next / Stop`) + `OFF / 15m / 30m / 60m` Sleep Timer.
- **Ad-Free & Privacy-First:** Zero ads, zero analytics SDKs, zero external payment links (100% Google Play Paid App compliant).

## Rebuild Commands
```powershell
# Standalone paid Wear OS app (com.WebRadioWatch.FuturisticSoftwares):
gradle :app:bundleRelease :app:assembleRelease --no-daemon -PwrBuildDir=D:/wr-watch-build

# Optional: build as a Wear OS form-factor track inside your existing com.WebRadio.FuturisticSoftwares listing:
gradle :app:bundleRelease --no-daemon -PwrBuildDir=D:/wr-watch-build -PwrWatchAppId=com.WebRadio.FuturisticSoftwares -PwrWatchVersionCode=106 -PwrWatchVersionName=1.0.5-watch
```
