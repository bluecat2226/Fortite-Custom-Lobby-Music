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

**Fortnite Custom Lobby Music (FCLM)** is a Windows application that lets you enjoy your own music while waiting in the Fortnite lobby.

The application detects your Fortnite activity through Discord and automatically controls music playback depending on your current game state.

Browse your personal music library, select your favorite tracks, and let FCLM handle the rest.

Your lobby. Your music. Your experience.

## Features

- **Custom Music Library** — Import and manage your own audio files.
- **Automatic Fortnite Detection** — Detects when Fortnite is running and identifies lobby and match states.
- **Discord Integration** — Uses Discord activity to determine your current game state.
- **Automatic Playback** — Starts and stops music depending on your Fortnite activity.
- **Smooth Crossfade** — Transitions between tracks without abrupt interruptions.
- **Volume Control** — Adjust your music volume directly from the application.
- **Automatic Repeat** — Keeps your selected track playing in a loop.
- **Modern Interface** — A clean, compact desktop experience.

## Built With

- Python
- PySide6
- discord.py
- VLC Media Player
- Mutagen
- Python Dotenv

## Installation

### Prerequisites

Before installing, make sure you have:

- Windows 10 or Windows 11
- Python 3.10 or newer (for running from source)
- VLC Media Player
- Discord Desktop
- A Discord bot configured with the required permissions

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Neon2077xd/Fortnite-Custom-Lobby-Music.git
   ```

2. Open the project folder.

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure your Discord bot (see [Configuration](#configuration)).

5. Run the application:

   ```bash
   python main.py
   ```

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

### Environment Variables

Create a `.env` file in the main project folder:

```env
DISCORD_TOKEN=YOUR_BOT_TOKEN
DISCORD_USER_ID=YOUR_DISCORD_USER_ID
VLC_PATH=C:\Program Files\VideoLAN\VLC
```

Replace the example values with your own configuration.

**Important:** Never share your Discord bot token or upload your `.env` file to GitHub.

## Usage

1. Launch Discord Desktop.
2. Make sure your Discord bot is online and shares a server with you.
3. Start Fortnite.
4. Launch Fortnite Custom Lobby Music.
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
Fortnite-Custom-Music/
├── images/
│   └── logo.png
├── music/
├── main.py
├── .env
├── requirements.txt
├── README.md
└── LICENSE
```

*The `.env` file is created and configured locally. It should not be committed to the repository.*

## Roadmap

- [x] Initial application development
- [x] Discord activity detection
- [x] Automatic lobby music playback
- [x] Custom music library
- [x] Volume control
- [x] Crossfade transitions
- [x] Automatic track repeat
- [ ] Improved configuration experience
- [ ] Installer and easier setup
- [ ] More customization options
- [ ] Improved documentation

## Contributing

Contributions, suggestions, and bug reports are welcome!

If you have an idea that could improve FCLM, feel free to open an issue or submit a pull request.

## Disclaimer

Fortnite Custom Lobby Music is an independent fan-made project and is not affiliated with, endorsed by, or sponsored by Epic Games or Discord.

**Fortnite** is a trademark of Epic Games.

---

<p align="center">
  Made for players who want their own soundtrack.
</p>
