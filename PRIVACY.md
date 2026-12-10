# Privacy

NovaDock runs entirely on your PC.

- **No telemetry, no analytics, no account.**
- **Version 0.2.0-beta makes no network connections at all.** The online features below arrive in a later version.
- **No network connections by default.** Online features are listed in Control Center → Online features, each with its own switch. When you turn one on, it sends only what is listed below:

| Feature | Sends to | What is sent |
|---|---|---|
| Song lyrics | lrclib.net | track title, artist, album, duration |
| Weather | open-meteo.com | the city you typed (or its coordinates) |
| Update check | api.github.com | a request for the latest NovaDock release |

- **Clipboard history** (optional) is kept in memory only and is cleared when NovaDock closes. Content that password managers mark as private is skipped.
- **Microphone/camera indicator** reads which app is using them from Windows' own privacy records; nothing is recorded.
- **Crash reports** are saved locally in the `logs` folder. You decide whether to attach one to a GitHub issue.
- NovaDock does not install keyboard hooks and does not read what you type.

Settings, pins, shelf and to-dos are stored in `%APPDATA%\NovaDock` (or `data\` next to the exe in the portable build).
