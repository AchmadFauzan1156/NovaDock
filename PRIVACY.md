# Privacy

NovaDock runs entirely on your PC.

- **No telemetry, no analytics, no account.**
- **No network connections by default.** Online features are off until you turn them on in Control Center → *Privasi dan tentang*. Each has its own switch, and each sends only what is listed here:

| Feature | Sends to | What is sent |
|---|---|---|
| Song lyrics | lrclib.net | title, artist and length of the song that is playing |
| Weather | open-meteo.com | the city you typed, or your location rounded to about 1 km (every 30 minutes) |
| Update check | api.github.com | a request for the latest NovaDock release (once a week at most, or when you press the button) |

- **Location** for weather is asked from Windows only when you press *Deteksi* or turn on detection, and only if Windows location is allowed for apps. NovaDock rounds it to two decimals (about 1 km) before saving or sending it. Windows' own location service is covered by Microsoft's privacy statement.
- **Prayer times** are calculated on your PC from the city you choose; nothing is sent.
- **Copy text from screen** takes one picture of the screen when you press it, reads the part you select with the OCR in Windows, and discards the picture. Nothing is saved or sent.
- **Recent files** in the dock's app menus come from Windows' own Recent folder and are read only when you open the menu. They follow the Windows setting for recently opened items and can be turned off.
- **Clipboard history** (optional) is kept in memory only and is cleared when NovaDock closes. Content that password managers mark as private is skipped.
- **Microphone/camera indicator** reads which app is using them from Windows' own privacy records; nothing is recorded.
- **Crash reports** are saved locally in the `logs` folder. You decide whether to attach one to a GitHub issue.
- NovaDock does not install keyboard hooks and does not read what you type. Its shortcuts (Ctrl+Alt+N, Ctrl+Alt+D) are standard Windows hotkeys.

Settings, pins, shelf, to-dos, today's water and focus counts and lyric timing are stored in `%APPDATA%\NovaDock` (or `data\` next to the exe in the portable build).
