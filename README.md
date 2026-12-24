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

![Home screen with car, radio, navigation, assistant and camera widgets](docs/home-light-0.0.20.webp)

![The same home screen in dark mode with another color](docs/home-dark-0.0.20.webp)

![The same home screen in the colors of the wallpaper](docs/home-wallpaper-0.0.20.webp)

*The home screens are from an emulator, with made-up car and radio values.*

![The apps list in the car, with the car's own icons](docs/apps-list-0.0.20.webp)

*The apps list in a BYD Destroyer 05 (a photo of the screen), with the car's own icons.*

## Features

**Home screen**
- Hold and drag apps and widgets anywhere, also to another page or to **Remove**
- Widgets of all your apps. Hold one to resize it with its handles
- Grid of 4 to 8 columns and 2 to 5 rows
- Floating dock with up to 10 apps: left, centre or right, for left- or right-hand driving, and as wide as you like
- Hold an empty spot for Wallpaper & style, Widgets, Home settings and **Add apps button**

**Apps list**
- Swipe up or tap **All apps**, with search
- 5 to 9 columns, and long names on two lines
- Hide apps you don't want to see
- The four squares in the car's own bar open this list too, once the launcher is the default desktop (BYD's may show for a moment first)
- Hold an app for App info, Split screen, Make an app pair, Uninstall, Hide app or Add to home screen

**Own cards** (all can be resized)
- **Navigate to:** one tap starts navigation in Google Maps to Home, Work or any place you add, with its own name and icon
- **Radio:** the station's frequency and name (FM or AM), previous, next and play, from the car's own radio. Android shows the station only to apps with notification access, so the launcher asks the car for that; it reads no notifications
- **App pairs:** two apps in one card that open side by side
- **Time and date:** digital, stacked, analogue, one line or date only, with 12 or 24 hours, color, weight, position and background

**Widgets of the other BYD Destroyer apps**
- They take the launcher's colors, wallpaper colors too, and change with them. Each app has a switch for it, **Match launcher colors**
- **[Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)** 1.7.8 or later: tyres, doors and lights, battery and fuel, fuel use, and gear, mode and range
- **[Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant)** 1.1.11 or later: talk or type
- **[Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera)** 0.0.13 or later: photo, video and time lapse
- The launcher also works without them

**Wallpaper & style**
- A small preview of your own home screen
- 23 color sets, the same as in the other BYD Destroyer apps (Dusty Nebula is the default), or colors from your wallpaper
- Five icon shapes: square, circle, two cookies and arch
- Built-in designs, your own photos (move and zoom) and live wallpapers
- Light and dark, with the car
- **Redrawn icons for BYD apps**, if you want them (off at first)

**In the car**
- Can become the car's **default desktop**, for the home button and when the car starts. You can undo it at any time
- Never covers the reversing camera: it draws nothing over other apps
- BYD's usage trackers and web addresses are taken out

**Updates**
- Checks GitHub once a day, downloads a new version and shows what's new. Android always asks before it installs
- **Home settings › Updates** has **Check now** and **Get test versions**

## Install
1. Download the newest `BYD-Destroyer-Launcher-<version>.apk` from [**Releases**](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher/releases).
2. Install it on your head unit and open it like any other app.
3. For the car widgets, also install BYD Destroyer Services. Android asks once: tick **Always allow**, then **Create**.
4. To make it the car's desktop: hold an empty spot › **Home settings** › **Default desktop** › **Make default**. This needs USB debugging on; the car asks once to allow it.

**To remove it:** choose **Use BYD's again** under Default desktop first, then uninstall the app.

## Tried in a car
On a BYD Destroyer 05: becoming the default desktop, widgets of other apps, and the radio widget.

**Not confirmed yet**
- Split screen and app pairs
- The frequency of radio stations that send their name instead
- The four squares opening this apps list
- Installing an update while it is the default desktop
- Whether a tap on **Navigate to** starts the trip at once or shows the route first

See the [changelog](CHANGELOG.md) for what is new.

## Notes
- Android 10. Made for the BYD Destroyer 05 (DiLink 3.0, 1920×1080). Use it at your own risk, and set it up while parked.
- Not affiliated with BYD or Google. The app contains parts of BYD's launcher, which belong to BYD.
