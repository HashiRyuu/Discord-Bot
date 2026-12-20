# KUSA — Discord Bot

An asynchronous Python Discord bot built with `discord.py`, featuring voice-channel integration, local music playback, media URL playback, and server utilities.

## Features

- Event-driven commands and message/reaction handlers
- Voice channel connection and disconnection
- Local audio playback with FFmpeg, song listing, pause and resume
- Audio stream extraction with yt-dlp for permitted media sources
- Server information, arithmetic commands, and administrator-only command example
- Attachment handling and command error reporting

## Setup

Install Python 3, FFmpeg (available on PATH), and the Python dependencies:

```sh
python -m pip install -r requirements.txt
```

Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications). Configure its message-content intent and grant only the permissions needed for your test server. Set the `TOKEN` environment variable locally using your shell; never commit the actual token. The `.env.example` is a configuration reference only; the bot does not automatically load dotenv files.

Create `songs/` and `downloads/` locally. The bot requires at least one supported local audio file in `songs/` at startup. Use audio you have permission to play.

## Testing

I ran KUSA on a Discord server and tested its voice and audio commands. I had the bot join and leave voice channels, play, pause, and resume local songs through FFmpeg, and stream audio from a link using yt-dlp. I also tested the server-info and arithmetic commands and downloaded attachments through the bot. Everything worked as expected.

## Engineering concepts

Asynchronous programming, API integration, event handlers, dependency management, media processing, error handling, environment-based configuration, and access control.
