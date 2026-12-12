# Fortnite Custom Lobby Music

<p align="center">
  <img src="images/logo.png" alt="Fortnite Custom Music Logo" width="120">
</p>

<h3 align="center">Your Fortnite. Your Soundtrack.</h3>

<p align="center">
  A personalized music experience for Fortnite.
  <br />
  Bring your own soundtrack into the lobby.
  <br />
  <br />
  <a href="#features">Features</a>
  ·
  <a href="#installation">Installation</a>
  ·
  <a href="#configuration">Configuration</a>
  ·
  <a href="#usage">Usage</a>
  ·
  <a href="#roadmap">Roadmap</a>
</p>

---

## About The Project

**Fortnite Custom Lobby Music (FCLM)** is a Windows desktop application that lets you enjoy your own music while waiting in the Fortnite lobby.

The application detects your Fortnite activity through Discord and automatically controls music playback depending on your current game state.

Browse your personal music library, select your favorite tracks, and let FCLM handle the rest.

No Python installation or command-line setup required.

Your lobby. Your music. Your experience.

## Features

- **Custom Music Library** — Import and manage your own audio files.
- **Automatic Fortnite Detection** — Detects Fortnite activity and identifies lobby and match states.
- **Discord Integration** — Uses Discord activity to determine your current game state.
- **Automatic Playback** — Starts and stops music depending on your Fortnite activity.
- **Smooth Crossfade** — Transitions between tracks without abrupt interruptions.
- **Volume Control** — Adjust your music volume directly from the application.
- **Automatic Repeat** — Keeps your selected track playing in a loop.
- **Portable VLC Engine** — Designed to include the required VLC playback components.
- **Modern Interface** — A clean, compact desktop experience.

## Built With

- Python
- PySide6
- discord.py
- libVLC
- Mutagen
- Python Dotenv
- PyInstaller

## Installation

### Requirements

Before installing, make sure you have:

- Windows 10 or Windows 11
- Discord Desktop
- A Discord bot configured with the required permissions

Python is not required when using the prebuilt application.

### Download

1. Open the [Releases](https://github.com/Neon2077xd/Fortnite-Custom-Lobby-Music/releases) page.
2. Download the latest FCLM release.
3. Extract the downloaded archive.
4. Launch `FCLM.exe`.

No manual Python installation or dependency setup is required.

**Note:** The portable VLC components will be included in the release, so a separate VLC installation should not be necessary.

## Configuration

FCLM uses a Discord bot to detect your Fortnite activity.

### Discord Bot Setup

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Create a new application.
3. Open the **Bot** section and create a bot.
4. Enable the following Privileged Gateway Intents:
   - Server Members Intent
   - Presence Intent
5. Invite your bot to a Discord server that you share with your Discord account.

### First Launch

On first launch, configure your Discord bot credentials.

You will need:

- Your Discord Bot Token
- Your Discord User ID

Your bot token should remain private and must never be shared publicly.

## Usage

1. Launch Discord Desktop.
2. Make sure your Discord bot is online and shares a server with you.
3. Start Fortnite.
4. Launch `FCLM.exe`.
5. Import your favorite music.
6. Select a track and enjoy!

FCLM automatically manages playback based on your Fortnite activity.

## Supported Audio Formats

- MP3
- WAV
- FLAC
- OGG
- M4A

## Project Structure

```text
Fortnite-Custom-Lobby-Music/
├── images/
│   └── logo.png
├── music/
├── VLC/
│   ├── libvlc.dll
│   ├── libvlccore.dll
│   └── plugins/
├── licenses/
├── FCLM.exe
├── README.md
├── CHANGELOG.md
├── LICENSE.txt
└── .gitignore
```

*The actual release structure may differ depending on the packaging method.*

## Roadmap

- [x] Initial application development
- [x] Discord activity detection
- [x] Automatic lobby music playback
- [x] Custom music library
- [x] Volume control
- [x] Crossfade transitions
- [x] Automatic track repeat
- [x] Windows executable build
- [ ] Portable VLC integration
- [ ] Improved configuration experience
- [ ] Installer and easier setup
- [ ] More customization options
- [ ] Improved documentation

## Contributing

Contributions, suggestions, and bug reports are welcome!

You are free to create modifications, publish forks, and contribute improvements under the project's non-commercial license.

Commercial use and distribution for commercial purposes are not permitted.

Please read the [LICENSE](LICENSE.txt) before contributing or redistributing modified versions.

## Disclaimer

Fortnite Custom Lobby Music is an independent fan-made project and is not affiliated with, endorsed by, or sponsored by Epic Games, Discord, or VideoLAN.

**Fortnite** is a trademark of Epic Games.

VLC and libVLC are third-party software distributed under their respective licenses. Their original authors retain all applicable rights.

---

<p align="center">
  Made for players who want their own soundtrack.
</p>
