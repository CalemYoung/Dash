<h1 align="center">
   <img src="assets/banner.png" alt="Dash" width="320">
</h1>

<p align="center">
   <strong>A keyboard launcher for Windows where the same letters always open the same thing.</strong>
</p>

<p align="center">
   <a href="https://github.com/CalemYoung/Dash/releases"><img src="https://img.shields.io/badge/download-Releases-2EA44F?style=flat-square&amp;logo=github" alt="Download from GitHub Releases"></a>
   <img src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square" alt="Windows">
   <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="MIT License"></a>
</p>

---

Press `Alt+Space`, type a few letters, and Dash opens the app, file, folder or
website you gave those letters to. Nothing runs in the background indexing
your PC, so results are instant and never shuffle around.

<p align="center">
   <img src="assets/dash-demo.gif" alt="Dash demo: recommended commands from this PC, typing github or the alias gh, a Google search with g weather, the built-in calculator, adding the alias music to Spotify, adding the Pictures folder from this PC with down arrow and Enter, and giving it a pink photo icon" width="100%">
</p>

```powershell
winget install -e dash
```

Or download the installer from [Releases](https://github.com/CalemYoung/Dash/releases).
Requires Windows 10 or 11.

## Why another launcher?

Dash came out of using launchers that index everything on the machine. They
lagged while typing, and the same search could rank results differently from
one day to the next, so you still had to scan a list for the right one. Dash
only knows what you've told it about, so the same letters always give the same
result.

If you want a launcher that searches all your files, there are good options
(Flow Launcher, Everything, PowerToys). Dash is for people who want a small set
of commands that always behave the same way.

## What it does

- Opens apps, files, folders, websites, Microsoft Store apps and Windows
  Settings pages.
- Aliases: `gh` opens GitHub. If nothing else starts with those letters, the
  alias opens as soon as you type it, no Enter needed.
- Site search: give a website `{query}` in its address and `g weather` searches it.
- Quick sums: `12*8` or `200+15%`, Enter copies the answer.
- Type something you haven't added and press `↓` to see matching apps,
  folders and sites on your PC, ready to add as a command. Dash only looks
  when you ask it to.
- Works entirely from the keyboard, Settings included.

## Default Keys

| Key | Does |
| --- | --- |
| `Alt+Space` | Open Dash |
| `Enter` | Open the selected command |
| `Tab` | Complete the selected name or alias |
| `Ctrl+Enter` | Edit the selected command |
| `Ctrl+N` | Add a new command from what you typed |
| `Ctrl+,` | Settings |
| Right-click | More: run as admin, open folder, copy path |
| `Esc` | Close |

The keyboard icon in the launcher's corner lists the rest. The hotkey and
shortcuts can be changed in Settings, which helps if another app already uses
`Alt+Space`.

## Your commands

Your commands and settings are stored in `%APPDATA%\Dash\`, so updates keep
them. Copy that folder to back them up or move them to another PC.

## Privacy

No telemetry. Dash only goes online to check for updates, fetch website icons
and open the sites you ask for, and the first two can be turned off.
[PRIVACY.md](PRIVACY.md) lists every request.

## Problems

The log is at `%APPDATA%\Dash\logs\dash.log` ("Open Log Folder" in the tray
menu). Attach it when you [report a bug](https://github.com/CalemYoung/Dash/issues/new/choose).
Release notes are in [CHANGELOG.md](CHANGELOG.md).

## Contributing

Setup, tests, building and releasing are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
