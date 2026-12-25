# Changelog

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

First version under the new numbering. The app hasn't been tried in a car yet, so it starts at 0.0.1 instead of 1.x. It replaces the earlier test versions 1.5.0 and 1.6.0 and contains everything they had.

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
