## BYD Destroyer 05 Suite

Apps, [Morphe](https://morphe.software) patches, and tools made to work together on BYD Destroyer 05 (DiLink) head units without Google services:

**Apps**
- **[BYD Destroyer Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant)** — A Gemini voice assistant overlay using your own API key, with custom themes (default **Dusty Nebula**), permanent bubble mode, wake word support, and hands-free car & camera control.
- **[BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)** — Background service that reads live car data and **integrates climate control into BYD Destroyer Assistant's voice commands**. It also powers **real-time battery, fuel, and range estimates inside the patched Google Maps Automotive** EV/Hybrid planner and Car info live card, plus home screen widgets for car status, tyres, levels, and fuel use.
- **[BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera)** — Pixel Camera-based app for taking photos, Night shots, videos, and time lapses for fun (not intended for continuous dashcam security recording), with HDR, 22 color palettes, and voice control via BYD Destroyer Assistant.
- **[BYD Destroyer Launcher](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher)** — A Material 3 home screen with widgets, a floating dock, and an apps list, with car cards from BYD Destroyer Services.

**Morphe Patches**
- **[Google Maps Automotive](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer)** — MicroG-RE & Android 10 support, EV/Hybrid battery & fuel planner, 3D vehicle icon, voice engine, Now playing & Car info live cards, and BYD Destroyer Assistant button integration.
- **[YouTube Music & Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer)** — Adds Now playing live card & lyrics support for the patched Google Maps Automotive, and BYD Destroyer Assistant autoplay integration for BYD head units.
- **[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer)** — MicroG-RE, Android 10, and USB drive support for Files by Google on DiLink head units.
- **[Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer)** — Runs Google's Files (DocumentsUI) on Android 10 BYD head units with internal storage, Downloads, SD card, and USB drive support.

**Tools**
- **[openWakeWord maker](https://github.com/darkfakinaway69/openwakeword-maker)** — Generates custom on-device `.tflite` wake word models for BYD Destroyer Assistant on GitHub Actions.

---

# BYD Destroyer Launcher

A home screen for BYD head units (DiLink 3.0, Android 10) in Material 3, based on BYD's own launcher. It installs like any other app.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

> **Test version.** So far it has only been tried on an Android 10 emulator, **not in a car yet**. BYD's own launcher stays installed, and you can go back to it at any time.

![Home screen with car, weather and fuel cards](docs/home-1.webp)

![Resizing a widget on the home screen](docs/home-2.webp)

*Screens from an emulator, with made-up car, radio and weather values.*

## Features
- **Home screen you arrange yourself:** hold and drag apps and widgets, resize widgets, choose rows and columns
- **Floating dock** with up to 8 apps, on the left, in the centre or on the right, as wide as you like
- **Apps list** with search; swipe up to open it. Apps can be hidden
- **Widgets of all your apps**, plus our own: time and date (several styles), weather, and music and radio
- **Navigate to:** one tap starts navigation in Google Maps to Home, Work or any place you add
- **Car cards:** tyres, doors and lights, battery and fuel, fuel use, gear, mode and range. These are widgets of [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) 1.7.0 or later; the launcher also works without it
- **Wallpaper & style:** 23 colour sets or the wallpaper's own colours, icon shapes, built-in wallpapers, your photos and live wallpapers
- **BYD's usage trackers and web addresses are taken out**
- **Never covers the reversing camera:** it draws nothing over other apps

## Install
1. Download `BYD-Destroyer-Launcher.apk` from [**Releases**](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher/releases).
2. Install it on your head unit and open it like any other app.
3. For the car cards, also install BYD Destroyer Services. Android asks once: tick **Always allow**, then **Create**.
4. To make it the car's desktop: hold an empty spot › **Home settings** › **Default desktop** › **Make default**. This needs USB debugging on; the car asks once to allow it.

**To remove it:** choose **Use BYD's again** under Default desktop first, then uninstall the app.

## Not confirmed in a car yet
- Becoming the default desktop
- Showing the station of BYD's own radio (play, next and previous use Android's media buttons)
- Weather, which comes from the car's own weather app
- The car cards inside this launcher
- Whether a tap on **Navigate to** starts the trip at once or shows the route first

See the [changelog](CHANGELOG.md) for what is new.

## Notes
- Android 10. Made for the BYD Destroyer 05 (DiLink 3.0, 1920×1080). Use it at your own risk, and set it up while parked.
- Not affiliated with BYD or Google. The app contains parts of BYD's launcher, which belong to BYD.
