# NovaDock

A fast, native dock and living notch for Windows 10 and 11. Free to use.
**Bahasa Indonesia di bawah.**

NovaDock adds three things to your desktop:

- **Nova Dock** - a clean dock for your pinned and running apps: window previews with media controls, drag to pin and reorder, recent files, folder stacks, auto-hide, any screen edge, any monitor. It can replace the taskbar (optional, always reversible).
- **Nova Notch** - a small pill at the top of the screen: clock, now playing with artwork and controls, tasks with reminders, a month calendar, one-click focus / stopwatch / water / keep screen on / screenshot / copy text from screen, prayer times, volume / network / battery pop-ups and a file shelf. Optional: a synced lyrics view and weather.
- **Nova Control Center** - every setting in one window, applied instantly.

Built in Rust on Win32 + Direct2D. No .NET, no web runtime, no telemetry.

| Measured on a Windows 11 desktop (v0.3) | |
|---|---|
| Memory, Dock + Notch idle | ~31–33 MB |
| CPU when idle | 0 ms in 62 s, no redraws |
| Download | < 1 MB |

## Download

Get the latest build from **[Releases](https://github.com/AchmadFauzan1156/NovaDock/releases)**:

- `NovaDock-<version>-portable.zip` - unzip anywhere and run `novadock.exe`. Settings stay next to the exe.
- `SHA256SUMS.txt` - checksums to verify the download.

Windows SmartScreen may warn that the app is unrecognized, because builds are not code-signed yet. Choose **More info → Run anyway** if you trust the download (compare the SHA-256 checksum first).

## Requirements

Windows 10 22H2 or Windows 11, 64-bit.

## Feedback

Found a bug or want a feature? Open an **[issue](https://github.com/AchmadFauzan1156/NovaDock/issues)**. If NovaDock crashed, it saved a report in `%APPDATA%\NovaDock\logs` (or `data\logs` for the portable build); you can attach it - nothing is sent automatically.

## Privacy

NovaDock makes no network connections unless you turn on an online feature. See [PRIVACY.md](PRIVACY.md).

## License

Freeware, closed source. See [LICENSE.md](LICENSE.md).

---

## Bahasa Indonesia

NovaDock adalah dock dan notch native untuk Windows 10/11 yang ringan dan gratis.

- **Nova Dock** - dock untuk aplikasi yang disematkan dan yang sedang berjalan; bisa menggantikan taskbar (opsional, selalu bisa dikembalikan).
- **Nova Notch** - pill di atas layar: jam, lagu dan lirik, tugas dengan pengingat, kalender, salin teks dari layar, waktu sholat, timer fokus, target minum, rak file.
- **Nova Control Center** - semua pengaturan di satu jendela, langsung diterapkan.

**Unduh** dari halaman [Releases](https://github.com/AchmadFauzan1156/NovaDock/releases), ekstrak zip, jalankan `novadock.exe`. Jika SmartScreen memperingatkan, pilih **More info → Run anyway** setelah mencocokkan checksum SHA-256.

**Laporan bug:** buka [Issues](https://github.com/AchmadFauzan1156/NovaDock/issues). Laporan crash tersimpan lokal di folder `logs`; tidak ada yang dikirim otomatis.
