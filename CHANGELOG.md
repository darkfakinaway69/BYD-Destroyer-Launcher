# Changelog

## 1.0.9

### What's new in 1.0.9

- **Apps button in the car's bar:** it opens this launcher's apps list again, and keeps doing so after the car starts. New switch in **Home settings › Apps list**, on by default. Needs **Default desktop**.
- **Widgets:** they keep up with their apps, for example when you pause the music somewhere else.

Your home screen stays as you arranged it.

## 1.0.8

### What's new in 1.0.8

- **Languages:** Español, Русский, 简体中文, Português (Brasil), ไทย and Bahasa Indonesia, next to English. The launcher follows your head unit's language, or pick one in **Home settings › Language**.
- **Menus:** long lines show in full.

If a translation sounds wrong, please open an issue.

Your home screen stays as you arranged it.

## 1.0.7

### What's new in 1.0.7

- **New split screen:** two apps side by side at 30-70, 50-50 or 70-30. Maps always opens with 70%. Hold the bar to swap the apps, close both, or see one on the whole screen.
- **Radio widgets:** five new designs that match the YouTube Music widgets, with the station's name and frequency.
- **Rebuilt:** the whole launcher is now made in Kotlin and Rust.
- **Phones:** Home settings fit narrow screens by themselves.
- **New setting:** hide Android's "secondary displays" message, and other short system messages, while a split screen is open.

The split screen needs the car's ADB. Try it for the first time while parked.

Your home screen stays as you arranged it.

## 1.0.6

### What's new in 1.0.6

### Faster

- **Split screen:** opening it and going back to the home screen is much quicker. Your cards and widgets stay in place.
- **Widgets page:** opens much faster.

Your home screen stays as you arranged it.

## 1.0.5

### What's new in 1.0.5

### Changed

- **App pairs look like the other widgets:** two separate tiles, each with the app's logo and its name under it. The names are no longer cut when you make the widget larger.
- A logo on a white icon now lies directly on the tile, without a second white box around it.

Your home screen stays as you arranged it.

## 1.0.4

### What's new in 1.0.4

### New

- **More Navigate to widgets:** a tall and a wide one with only Home and Work, and a tall one with all your places. Hold the home screen › Widgets › Navigate to.
- **Choose the buttons:** hold a Navigate to card › Edit places to switch its Maps and Add buttons on or off.

### Changed

- The "One place" widget shows one place again. It starts with Home; choose another one under Edit places.

Your home screen stays as you arranged it.

## 1.0.3

### What's new in 1.0.3

Your home screen stays as you arranged it. The radio and Navigate to cards look new; the other new things are off, or stay as they were, until you choose them.

### New look for the cards

- **Radio:** the station with its name, square buttons instead of long ones, and the whole FM or AM band, which rises around your station while it plays.
- **Navigate to:** Maps, your places and "Add" are equal tiles, with more places in the same space.
- **Every size:** the radio, Navigate to, app pair and search cards fit any size, down to a single cell.
- Borders, corners and text sizes match the newest widgets of the other BYD Destroyer apps.

### New

- **Folders.** Drag an app onto another one. Tap to open, hold an app inside to move it or drag it out. Folders also fit in the dock. In the apps list: hold an app › Put in a folder.
- **At a glance**, a new widget: the date, and if you like the time, what is playing and the next alarm. Nothing from the internet.
- **Search bar**, a new widget: opens the apps list with the keyboard. It searches your apps, not the web.
- **Grid:** 3 to 10 columns, 2 to 8 rows, and the space at the sides and the top. Widgets can be made smaller than their app asks for, and keep their own corners.
- **Icons and names:** their size, the colour of the names, or no names. Hold an app › Rename to give it your own name.
- **Dock:** background, corners, icon size and names.
- **Notification dots**, with or without the number.
- **Gestures:** choose what swipes, a double tap, home and back do. They do nothing while the car is in reverse.
- **Apps list:** row height, icon size, your most used apps on top, a see-through background, a scroll bar.
- **Lock home screen**, pages that go round, and new apps on the home screen by themselves, each with a switch.
- **Backup:** save your home screen and settings to the Downloads folder, and read them back.

### Changed

- Home settings has pages now: Grid, Icons, Dock, Folders, Apps list, Gestures and Backup. Several show your home screen in small while you choose.
- No vibration in the launcher any more.

### Fixed

- In portrait the clock, date, radio, Navigate to and the dock keep the colors you chose.
- The one-line clock is readable in a low cell.

## 1.0.2

This is a big change inside: the launcher is now an app of its own and no longer built on BYD's launcher. It looks and works the same, and your home screen, settings and widgets stay when you update from 1.0.1.

### Changed

- **An app of its own.** Nothing of BYD's launcher is in it any more. The download is about 0.5 MB instead of 38 MB, and BYD's old apps list no longer loads in the background.
- **Default desktop is clearer.** The page says which desktop the home button opens now, with a tick when it is this launcher. After "Make default" it says "Done. This launcher is now the default"; "Use BYD's again" is there when you open the page again.

### Fixed

- A tap on the clock opens the clock app. Android refused it before, without a word.
- The radio widget no longer shows 98.7 after you opened the widgets list while the radio was paused.
- If the launcher ever keeps crashing, BYD's desktop comes back after four crashes, however slow they are.
- "Use BYD's again" no longer says it worked when it didn't.
- "Make default" can't clash any more with the helper app being replaced.
- A damaged ADB key repairs itself; the car then asks once more to allow USB debugging.

## 1.0.1

**Coming from 1.0.0 or older? Uninstall the old version first, once.** This one is signed with a new key, the same one as BYD Destroyer Services and Assistant. If you have 1.0.1.dev-1, it updates normally, and later versions do too.

1. If the launcher is your default desktop: Home settings › Default desktop › **Use BYD's again**.
2. Uninstall BYD Destroyer Launcher, then install this version.
3. Set up your home screen again (its layout and settings are lost) and choose **Make default** again.

### New

- Clock: a new style, **Calendar** (weekday, large day, month), and four more ways to write the date: 25 Dec, Friday, 25/12/2026 and 2026-12-25. You pick them by today's date.
- Time and date as **cards** that look like the other widgets, light and dark. In the widgets list they have their own group, "Time and date cards". A clock you already have: hold it › Customise › Background.

### Changed

- A new clock takes only the space it needs, one square on most home screens, also after a new installation. Long dates use two lines there. Clocks you already have keep their size; hold one to resize it.
- Holding an app moves the way Material 3 Expressive does: the icon gives under your finger, springs up, and the menu grows out of it.
- The helper app "BYD Destroyer Desktop" has the launcher's icon. An older helper is replaced by itself, some seconds after the launcher starts.

### Fixed

- With "Redrawn icons for BYD apps" off, the car's own apps show BYD's proper icons again. File Manager, Disable Autostart, DVR and others showed a wrong one since 0.0.12.

## 1.0.0

The first stable version. It is the same as 0.0.20, with the new version number.

## 0.0.20

### New

- The widgets of BYD Destroyer Services, Assistant and Camera use the launcher's colors, wallpaper colors too, and change with them. This needs Services 1.7.8, Assistant 1.1.11 and Camera 0.0.13; each has a switch "Match launcher colors".

### Changed

- The radio widget always shows a station's whole name: a long one gets smaller, takes two lines, or moves past.

## 0.0.19

### Fixed

- The radio widget shows the frequency together with the station's name, and no longer takes a name such as "FM2" for a frequency.

## 0.0.18

### Fixed

- The radio widget also understands stations shown by name, such as "RDS 89.9" or "Magic 89.9".
- Play and pause on the radio widget no longer open the radio's own page.

## 0.0.17

### Changed

- The dock holds up to 10 icons (was 8), and Add apps button puts a second one there too, at the end.

### Added

- **Radio widget:** the station, a tuning scale when it's large enough, and previous, play and next. Tap the station to open the car's radio. Android only shows the station to apps with notification access, so the launcher asks the car for that through its own ADB; it reads no notifications.

## 0.0.16

### Added

- **Add apps button:** hold an empty spot on the home screen. It puts the button for the apps list back in the dock, or another one on the home screen.

### Removed

- The Weather and "Music and radio" widgets: they didn't work in the car. The launcher no longer has, or asks for, access to see what's playing.

## 0.0.15

### Changed

- **The redrawn icons for BYD's apps are now a choice**, off at first: Wallpaper & style › Redrawn icons for BYD apps. Off shows the car's own icons.

## 0.0.14

### Changed

- **App pairs are cards now**, like the other widgets: two joined tiles with large icons and names that fill their place. Hold one to resize it. In the dock a pair stays an icon.

## 0.0.13

### Added

- **Split screen from the launcher:** hold an app, tap Split screen and choose the second app. Apps that are already open keep running.
- **App pairs:** two apps in one icon, for the home screen or the dock. One tap opens them side by side; hold it to swap the sides.
- Both use the car's own ADB, like Default desktop.

## 0.0.12

### Changed

- **Icons no longer have a dark version:** every app keeps its light icon, in light and dark mode.

## 0.0.11

### Added

- **Split screen:** widgets keep their size and order; swipe for the rest. What you move there doesn't change your normal home screen. An app you open from the launcher goes to the other half.

### Fixed

- The launcher and its own cards follow the car's light and dark mode at once.
- The home screen no longer starts again when split screen begins or ends, and the home button's helper no longer gets in the way while you pick the second app.

## 0.0.10

### Changed

- **Widgets of other apps have round corners**, like the launcher's own cards.

### Removed

- **Arrange as tiles** in Home settings: one tap replaced your own arrangement.

## 0.0.9

### Fixed

- **The apps button in the car's bar** (four squares) opens this launcher's apps list instead of BYD's, once the launcher is the default desktop. BYD's list may show for a moment first.

## 0.0.8

### Changed

- **New drawings for the icons of the car's own apps**, with a dark version for dark mode.
- Android Auto and Apple CarPlay show the car's own icons again.

## 0.0.7

### Changed

- The new icons of Navigation, Smart Charging and Vehicle Image also work when the car is set to another language.

## 0.0.5

### Changed

- Most of the new icons for the car's own apps now also work when the car is set to another language.

## 0.0.4

### Added

- **New icons for the car's own apps**, in the style of Google's: Albums, Android Auto, Apple CarPlay, BYD Assistant, BYD Store, Disable Autostart, DVR, File Manager, Manual, Media Center, Navigation, Phone, Radio, Settings, Smart Charging, Themes and Vehicle Image. They take the icon shape you chose.

### Changed

- **A new installation starts with only the clock** and the dock. An update leaves your home screen as it is.

### Fixed

- Car cards appear by themselves right after **Make default** worked, without a tap on each.

## 0.0.3

### Fixed

- **Default desktop** and **widgets of other apps:** the launcher couldn't read its own ADB key on the car's Android 10, so it never got as far as asking "Allow USB debugging?". The same fault stopped the title and picture in Music and radio, and live wallpapers set through ADB.

## 0.0.2

### Fixed

- **Widgets of other apps** and **Default desktop:** the setup tries again when the car drops the connection, one step that fails no longer stops the rest, and there is a second way to do most steps.

### Added

- When the car still says no, the launcher shows the car's own answer, and the command to run by hand in an ADB app such as ATV Tools.

## 0.0.1

First version under the new numbering. It replaces the earlier test versions 1.5.0 and 1.6.0 and contains everything they had.

### Added

- **Updates:** the launcher looks for a new version on GitHub once a day, downloads it and tells you with a notification. It shows what's new, and Android always asks before anything is installed.
- **Home settings › Updates:** see your version, check right away, and choose whether you also want test versions.

### Already there

- **Home screen:** hold and drag apps and widgets, resize widgets, choose rows and columns, tiles with a floating dock.
- **Apps list** with search, and apps you can hide.
- **Navigate to:** one tap starts navigation in Google Maps to Home, Work or your own places.
- **Own cards:** time and date, weather, and music and radio.
- **Car cards** from BYD Destroyer Services 1.7.0 or later.
- **Wallpaper & style:** 23 colour sets, colours from the wallpaper, icon shapes, built-in wallpapers, your photos and live wallpapers.
- **Default desktop:** opens with the home button, and can be undone.
