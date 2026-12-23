# Spotify Ad Mute for Windows

A small background tool for Windows 10/11 that **mutes only Spotify while an ad is playing** and restores the
sound when the music comes back. The rest of the system audio is never touched.

Personal side project.

## How it works

1. Every second it reads Spotify's playback state through **SMTC** (System Media Transport Controls,
   `Windows.Media.Control` via WinRT).
2. It treats the current item as an ad when Spotify reports it without an artist or album.
3. It mutes only the `spotify.exe` audio session through **Core Audio / WASAPI** (`pycaw`).
4. When a normal track starts again, it unmutes the session.

The core logic is a ~120-line `asyncio` script: `spotify_ad_mute.py`.

## Requirements

- Windows 10 or 11
- Spotify desktop app, running
- Python 3.11 or newer

## Usage

The PowerShell launcher creates a `venv` in the project folder on first run, installs the dependencies if they
are missing and starts the script:

```powershell
git clone https://github.com/f1anatriello/automute_W11.git
cd automute_W11
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass   # only for this PowerShell session
.\start_automute.ps1
```

Manual setup, if you prefer:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe .\spotify_ad_mute.py
```

Stop it with `Ctrl + C`.

## Troubleshooting

| Problem | What to check |
|---|---|
| `ModuleNotFoundError` for `winrt` or `pycaw` | Dependencies are missing from the venv: run `.\venv\Scripts\python.exe -m pip install -r requirements.txt` |
| Spotify is not detected | Spotify must be open with an active media session (not updating or closing) |
| Nothing gets muted | `spotify.exe` must be running; if Spotify was restarted, restart the script too |
| PowerShell refuses to run the launcher | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` and try again |

## Limitations

Ad detection relies on how the Spotify client exposes its media metadata to Windows, so a client update can
change its behaviour and make detection less reliable.
