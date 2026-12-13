# android_tv_project

Turn an old Samsung Galaxy phone into a "TV stick" (like a Roku or Fire TV stick): plugged into the TV, always powered, controlled with a remote, showing a TV-style home screen.

## The plan

### 1. Get the picture onto the TV
Pick the first option your phone supports:

| Phone | How to connect | What you need |
|---|---|---|
| USB-C flagship (Galaxy S8 and newer, Note 8 and newer, Tab S) | Wired, DisplayPort Alt Mode / Samsung DeX | USB-C to HDMI hub **with USB-C power pass-through** (PD) |
| Micro-USB Galaxy S3 to S5 / Note 2 to 4 | Wired, MHL | Samsung MHL to HDMI adapter (with power input) |
| Most Galaxy A / M series (no video out over USB) | Wireless, Smart View (Miracast) or Chromecast | A TV that supports Miracast, or a cheap Chromecast |

Wired is best: no lag, no Wi-Fi drops.

### 2. Keep it powered safely
- Use a hub/adapter that charges the phone while outputting HDMI.
- Turn on **Settings > Battery > Protect battery** (caps charge at 80-85%) so the battery doesn't swell from being plugged in 24/7.
- Remove the case and keep the phone somewhere with airflow.

### 3. Make it feel like a TV box
- **Launcher:** a TV-style home screen (for example Projectivy Launcher or FLauncher) set as default launcher.
- **Apps:** Netflix, Prime Video, YouTube (or SmartTube), Kodi / VLC for local media, Plex or Jellyfin for a home media server.
- **Settings:** screen timeout off while charging (Developer options > Stay awake), auto-rotate off, landscape lock, Do Not Disturb on.
- **Optional:** Samsung DeX mode on supported phones gives a desktop-style UI on the TV.

### 4. Control it from the couch
- Cheapest: a Bluetooth **air-mouse remote** (Android TV style, with voice button).
- Or a Bluetooth keyboard with touchpad.
- Or a remote-control app on your current phone.

### 5. (Advanced, optional) Real Android TV OS
If your model has an unlocked bootloader (Exynos international models usually; US Snapdragon models usually don't), a custom ROM such as LineageOS Android TV builds can replace the phone UI entirely. This wipes the phone and voids warranty, so it's a later step.

## Project layout (planned)
- `docs/` hardware notes and setup guide for the specific phone model
- `scripts/` adb scripts to debloat the phone and apply TV settings automatically
- `config/` launcher and app lists

## Status
- [ ] Identify phone model and video-out support
- [ ] Buy/borrow the right adapter and remote
- [ ] Write adb setup script
- [ ] Test streaming apps on the TV
