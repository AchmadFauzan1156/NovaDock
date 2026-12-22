# Changelog

## 0.3.1-beta - 2026-12-22
A fuller notch, a smarter dock, and the same light footprint.

- **Lyrics**: a lyrics view in the open notch that follows the song. Click a line to jump there, scroll to browse, and shift the timing per song if a lyric runs early or late.
- **Tasks with reminders**: end a task with a time ("Meeting 14:30") and the notch reminds you.
- **Copy text from the screen**: drag over anything on screen and its text is on your clipboard. Read on your PC by the OCR in Windows.
- **Month calendar**, daily **water goal** and **focus session** count, **keep screen on**, optional **volume by mouse wheel**, and three notch sizes.
- **Prayer times** for about 70 cities outside Indonesia, with the calculation method used in each country.
- **Dock**: a badge on the app that is playing with media controls in its window previews, recent files in the right-click menu, mouse wheel to switch an app's windows, and keyboard control for previews and folder stacks.
- **App Library**: dark theme and Microsoft Store apps with their own logos.
- **Fixed**: a dock that hides automatically came back only through the keyboard shortcut, not at the screen edge. Prayer reminders stay on time after sleep. The update check also finds pre-releases. Drop-downs in dark mode, Chrome profile shortcuts and several smaller problems.

## 0.3.0-beta - 2026-12-18
Notch tools you can reach in one click, optional online features, and smoother motion.

- **Nova Notch**: add and tick off tasks right in the notch, with a clipboard tab beside them. Quick-action buttons (focus, stopwatch, water reminder, screenshot, lock) light up while running and show their name on hover. Island style, microphone/camera indicator, CPU/RAM, brightness and output-device HUDs, media seek, drag files out of the shelf, tuck over maximized windows, keyboard mode (Ctrl+Alt+N). Restyled right-click menu with icons, light and dark.
- **Prayer times** with reminders, computed on your PC (Kemenag parameters); the next prayer shows on the clock card.
- **Optional online features**, each off until you turn it on: synced lyrics in the notch (long lines scroll with the song), weather for a typed city or your detected location, and an update check. See [PRIVACY.md](PRIVACY.md).
- **Nova Dock**: Utilities item (optional) with the same quick actions and their live state, keyboard mode (Ctrl+Alt+D), hide the dock and notch while chosen apps (games) are in front, safer drops on the Recycle Bin.
- **Nova Control Center**: new design with sidebar pages and dark mode, a new welcome screen on first start; still works with the keyboard and Narrator.
- **Performance**: animations follow your display's refresh rate (smooth at 60 Hz and above); 0 % CPU and no redraws when idle; Dock + Notch about 31–33 MB.
- **Fixes**: lyrics stay in sync when NovaDock starts mid-song; broken or non-UTF-8 data files are never overwritten; a maximized window with a title bar no longer hides the notch or the dock.

## 0.2.0-beta - 2026-12-10
First public beta.

- **Nova Dock**: pinned + running apps, grouping, window list, drag & drop pinning, custom icons, App Library, Start button, tray icon, Ctrl+scroll icon size, auto-hide, any edge, monitor choice, optional taskbar hiding with watchdog restore.
- **Nova Notch**: clock & date, now playing with artwork and controls, volume / network / battery HUD, focus timer, water reminder, file shelf, to-do count, hides for fullscreen apps.
- **Nova Control Center**: all settings, to-do list, memory info, restore defaults.
- **Languages**: Indonesian and English (follows Windows by default).
- **Crash reports**: saved locally, offered on the next start; nothing is sent.
- **Performance**: Dock + Notch ~29 MB idle, 0 % CPU when idle.
