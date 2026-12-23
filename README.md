# Spotify Ad Mute for Windows

A small personal tool for Windows 10/11: it **mutes only Spotify while an ad is playing** and turns the sound back
on when the music returns. Other apps are never muted.

## How it works

Once per second, the script (about 120 lines of `asyncio` Python) checks what Spotify is playing through the Windows media
controls (**SMTC**, via WinRT). If the current item has no artist or album, it treats it as an ad and mutes the
`spotify.exe` audio session through **Core Audio** (`pycaw`). When a normal track starts again, it unmutes it.

## Run it

Requires Python 3.11+ and the Spotify desktop app.

```powershell
git clone https://github.com/f1anatriello/automute_W11.git
cd automute_W11
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass   # only for this PowerShell session
.\start_automute.ps1
```

The launcher creates a virtual environment on first run, installs the dependencies and starts the script.
Stop it with `Ctrl + C`.

Ad detection depends on the metadata the Spotify client exposes to Windows, so a Spotify update can break it.
