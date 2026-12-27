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
- **[LiveKit wake word maker](https://github.com/darkfakinaway69/livekit-wakeword-maker)** — Generates custom on-device `.onnx` wake word models on your own Windows PC, free, for BYD Destroyer Assistant 1.1.12 and newer. An NVIDIA graphics card is recommended; without one it takes many hours.

---

# BYD Destroyer Launcher

A Material 3 home screen for BYD head units (DiLink 3.0, Android 10). It installs like any other app and can become the car's default desktop. Since 1.0.2 it is an app of its own and contains nothing of BYD's launcher.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

![Home screen with car, radio, navigation, assistant and camera widgets](docs/home-light-1.0.5.webp)

![The same home screen in the colors of the wallpaper](docs/home-wallpaper-1.0.5.webp)

*The home screens are from an emulator, with made-up car and radio values.*

![The home screen in the car](docs/home-car-1.0.0.webp)

*The home screen in a BYD Destroyer 05 (a photo of the screen with version 1.0.0, so with older cards, and an example song, station and assistant name).*

![The apps list in the car, with the car's own icons](docs/apps-list-0.0.20.webp)

*The apps list in a BYD Destroyer 05 (a photo of the screen), with the car's own icons.*

## Features

**Home screen**
- Hold and drag apps and widgets anywhere, also to another page or to **Remove**
- Widgets of all your apps. Hold one to resize it with its handles
- **Folders:** drag an app onto another one. Give the folder a name, sort it, add apps to it, or put it in the dock
- Grid of 3 to 10 columns and 2 to 8 rows, with the space around it as you like
- Size of icons and names, colour of the names, or no names. Give any app your own name
- **Notification dots**, with or without the number (off at first)
- **Lock home screen**, so nothing is moved by accident
- Floating dock with up to 10 apps: left, centre or right, for left- or right-hand driving, and as wide as you like. Its background, corners, icon size and names can be changed too
- **Gestures:** choose what swiping up or down (one or two fingers), a double tap, home and back do: apps list, search, notifications, recent apps, the assistant or any app
- **Backup:** save your home screen and settings to a file, and read it back
- Hold an empty spot for Wallpaper & style, Widgets, Home settings and **Add apps button**

**Apps list**
- Swipe up or tap **All apps**, with search
- 3 to 10 columns, row height, icon size, and long names on two lines
- Folders in the list too: hold an app › **Put in a folder**
- Your most used apps on top, if you want them. They are counted in the car only
- Hide apps you don't want to see
- The four squares in the car's own bar open this list too, once the launcher is the default desktop (BYD's may show for a moment first)
- Hold an app for App info, Split screen, Make an app pair, Uninstall, Rename, Put in a folder, Hide app or Add to home screen

**Own cards** (all can be resized)
- **Navigate to:** one tap starts navigation in Google Maps to Home, Work or any place you add, with its own name and icon. As a tall or wide card with only Home and Work, or with all your places; hold a card › **Edit places** to choose what it shows, also its Maps and Add buttons
- **Radio:** the station's frequency and name (FM or AM), previous, next and play, from the car's own radio. Android shows the station only to apps with notification access, so the launcher asks the car for that; it reads no notifications, and only counts them if you switch the dots on
- **At a glance:** the date, and if you like the time, what is playing and the next alarm. Nothing from the internet
- **Search bar:** opens the apps list with the keyboard. It searches your apps, not the web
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
- **Home settings › Default desktop** always says which one the home button opens now
- If it ever keeps crashing, BYD's desktop comes back by itself
- Never covers the reversing camera: it draws nothing over other apps
- No trackers. It only goes online for its updates

**Updates**
- Checks GitHub once a day, downloads a new version and shows what's new. Android always asks before it installs
- **Home settings › Updates** has **Check now** and **Get test versions**: newer, but not tried in the car yet

## Install
1. Download the newest `BYD-Destroyer-Launcher-<version>.apk` from [**Releases**](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher/releases).
2. Install it on your head unit and open it like any other app.
3. For the car widgets, also install BYD Destroyer Services. Android asks once: tick **Always allow**, then **Create**.
4. To make it the car's desktop: hold an empty spot › **Home settings** › **Default desktop** › **Make default**. This needs USB debugging on; the car asks once to allow it.

**To remove it:** choose **Use BYD's again** under Default desktop first, then uninstall the app.

## Notes
- See the [changelog](CHANGELOG.md) for what is new.
- Android 10. Made for the BYD Destroyer 05 (DiLink 3.0, 1920×1080). Use it at your own risk, and set it up while parked.
- Navigate to needs no Maps patch. Home and Work come from your Google Maps account, or type an address.
- Not affiliated with BYD or Google.

