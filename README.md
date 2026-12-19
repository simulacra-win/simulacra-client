<p align="center">
  <img src="assets/simulacra.svg" alt="Simulacra" width="160">
</p>

<h1 align="center">Simulacra</h1>

A free desktop companion for Raid: Shadow Legends. Simulacra reads your own account from the
running game and helps you get more out of what you already have: gear, teams, events and
progression.

**[Download the latest version](https://github.com/simulacra-win/simulacra-client/releases/latest)**:
run `Simulacra_<version>_x64-setup.exe`.

- Windows 10 or 11, 64-bit.
- Installs for your Windows user only; no administrator rights needed.
- Updates itself: when a new version is out, an **Install update** button appears at the bottom
  of the window.

## What it does

- **Gear optimiser**: builds for your champions from the artifacts and accessories you own.
- **Teams**: find teams for a stage from your roster, and gear a team together.
- **Champion and stage info**: skills, stats and what each stage throws at you.
- **Events planner**: plan points for events and tournaments.
- **Progression**: books, masteries, empowerment, relics and Chimera trials, against your
  account.

## How it works, and is it safe?

- **Read only.** Simulacra reads your account from the game's memory while the game is running,
  from outside the game. It asks Windows for permission to read only: it never writes to the
  game, changes its files, or sends anything to the game's servers.
- **Your login stays yours.** It never asks for your Plarium account, password or anything to
  sign in with.
- **The game's data comes from your own install.** Champion details and art are read from the
  game installed on your PC. Simulacra doesn't host or download any of the game's files.

Simulacra is an unofficial tool. Using any third-party tool with a game is your own decision;
check the game's terms if you're unsure.

## Privacy

What leaves your PC, and nothing else:

- **Update check**: the app fetches `latest.json` from this repository's releases to see whether a
  newer version is out.
- **Game version check**: on start, the app sends its own version and the game's version to
  `simulacra.win`, and downloads the small files it needs to read a newly patched game. The app
  works without it: if the check can't reach the server, install the next version of the app after
  a patch instead.
- **Error reports** (you can turn them off on the Config page): when the app crashes or a page fails, a
  report goes to our error tracker (Sentry) with the app's and the game's version. Reports carry
  no computer name, Windows username, home folder or location.

Your account, gear and settings stay on your PC, in `%LOCALAPPDATA%\simulacra`.

The full details: [Privacy Notice](PRIVACY.md).

## Checking your download

Each release comes with `SHA256SUMS.txt`. To check the installer, in PowerShell:

```powershell
Get-FileHash .\Simulacra_<version>_x64-setup.exe -Algorithm SHA256
```

and compare the hash with the one in `SHA256SUMS.txt`.

Until the installer is code-signed, Windows SmartScreen may say it "protected your PC" because
it doesn't know the publisher yet. If you downloaded it from this page, choose **More info → Run
anyway**.

## Uninstalling

Windows Settings → Apps → Installed apps → Simulacra → Uninstall. Your data stays in
`%LOCALAPPDATA%\simulacra` in case you reinstall; delete that folder to remove it too.

## Help and feedback

- **Bugs and ideas**: [open an issue](https://github.com/simulacra-win/simulacra-client/issues).
  Say which version of Simulacra you're on (Config page) and what you were doing. Issues are
  public: leave out anything you'd rather not share.
- **Anything else**: admin@simulacra.win

## Legal

Simulacra is free to use under its [End User Licence Agreement](EULA.txt), which the installer
asks you to accept. Its source code isn't public. How it handles data: [Privacy Notice](PRIVACY.md).

Simulacra is not affiliated with, endorsed, sponsored or approved by Plarium. Raid: Shadow Legends
and its content are trademarks and copyright of Plarium Global Ltd.
