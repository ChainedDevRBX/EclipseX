> [!CAUTION]
> This GitHub repository is the only official place to download EclipseX.
> A copy found anywhere else is not ours: do not run it.

<div align="center">

<img src="Images/Banner.png" alt="EclipseX" width="100%">

![][badge-platform]
[![][badge-release]][repo-latest]
![][badge-downloads]
[![][badge-discord]][discord]
![][badge-stars]

**[Download][download]** · **[Discord][discord]** · **[Report a bug][repo-issue]** · **[Français](README.fr.md)**

</div>

EclipseX is a custom launcher for Roblox, made by Chained. It installs Roblox, keeps it up to date and
adds a game library, color filters and plenty of settings on top. It is built on
[Fishstrap][fishstrap] and [Bloxstrap][bloxstrap].

> [!NOTE]
> EclipseX needs **Windows 10 or newer** and the [.NET 6 Desktop Runtime (x64)][dotnet].

## What's new compared to Fishstrap

- **My games**: pin your favorites, launch them in one click and see how long you play them.
  Everything stays on your computer.
- **Game profiles**: give a game its own color filter, FPS limit and mods. They apply on their own.
- **Color filters**: vivid, neon, Evade, cinema, warm, cool, night, black and white, or your own that you share with a
  short code. Windows recolors the screen while Roblox is in front, the game is not modified.
- **Eclipse Graphics Engine**: cinematic looks drawn over Roblox, with a profile for Evade (wet streets, warm lamps),
  one for THE BLEAK (cold and dark corridors) and one for the other games. EclipseX recognizes the game and loads its
  profile. Twelve looks, 27 options, three quality modes and a before/after preview, in Visual Engine > Graphics Engine.
  F8 turns it off. Nothing is added to the game: reflections, wet ground, haze and ambient occlusion are estimated from the picture.
- **Performance mode**: gives Roblox priority over your other apps, and can offer to close the heavy ones.
- **Break reminder**: a small message after the play time you choose.
- **Visual Engine**: reads your hardware, suggests graphics settings that suit it and says why. Three modes, presets,
  your own profiles to share, live usage charts, and a backup before each change.
- **FPS counter**: your real FPS over any Roblox game, in the corner you choose.
- **Rejoin**: after losing the connection or a crash, one click brings you back to the same server.
- **Players who use your language**: let Roblox look first for players with the same language as your account, in
  all of its languages, or pick the closest server instead.
- **Favorite updates**: a small message when one of your favorite games has been updated.
- **Repair button**: reinstalls Roblox cleanly and keeps your settings, mods and games.
- **Updates on their own**: every time EclipseX opens, it checks for a new version, verifies it
  and installs it. No reinstalling, and your settings are kept. Then a window shows what's new.
- **Beta versions**: volunteer testers can turn them on to get new versions early.
- **Easy switch**: import your settings from Fishstrap or Bloxstrap during the installation.

## Also included

- FastFlags editor
  - Roblox only accepts the flags on [its allowlist][allowlist]. This does not affect Roblox Studio.
- Global Settings editor, with the frame rate cap and the graphics quality
- Mods, custom cursors, fonts and launcher themes
- Server details and Discord Rich Presence
- Roblox Studio support, channel switcher and cache cleaner

<div align="center">

<img src="Images/Showcase.png" alt="The My games and Integrations pages" width="100%">

<sub>Design preview with example games. Details may differ on your computer.</sub>

</div>

## Install

1. [Download `EclipseX.exe`][download]. The current version is on the [releases page][repo-latest].
2. Open it and follow the steps. Windows may show a warning, because the app is not signed.
   Smart App Control in Windows 11 may also block it.
3. Play. EclipseX takes care of the updates from there.

## Is it safe?

- `EclipseX.exe` is built by GitHub's servers, not on someone's computer. Its SHA-256 hash is shown next to each download.
- An update is only installed if its SHA-256 hash matches the one published by GitHub.
- EclipseX never reads your Roblox password or cookie.
- EclipseX is not a cheat and gives no advantage in game. It is still a third-party app, so nobody can
  promise how Roblox will treat it.
- Found a security problem? See [SECURITY.md](SECURITY.md).

## Help

In EclipseX, open **Deployment** and choose **Report a bug**: it prepares a report without your personal
information, that you read and post yourself. You can also post in `#support-and-bugs` on [our Discord server][discord] or [open an issue][repo-issue].
Please don't ask the Fishstrap or Bloxstrap teams for help with EclipseX.

## Thanks

- [Fishstrap][fishstrap] and [Bloxstrap][bloxstrap], which EclipseX is based on
- [WPF UI](https://github.com/lepoco/wpfui) for the interface components

EclipseX is free to use, but it is not open source: please don't copy, modify or republish it. See the
[license](LICENSE). The parts made by others keep their own licenses, listed in the
[third-party notices](THIRD-PARTY-NOTICES.md).

<sub>EclipseX is not affiliated with Roblox, Fishstrap or Bloxstrap.</sub>

[badge-platform]:  https://img.shields.io/badge/platform-Windows_10%2B-8b7cf6?style=flat-square
[badge-release]:   https://img.shields.io/github/v/release/ChainedDevRBX/EclipseX?style=flat-square&color=6d5ce0&cacheSeconds=3600
[badge-downloads]: https://img.shields.io/github/downloads/ChainedDevRBX/EclipseX/total?style=flat-square&color=5a4bc4&cacheSeconds=3600
[badge-stars]:     https://img.shields.io/github/stars/ChainedDevRBX/EclipseX?style=flat-square&color=c9c9d6&cacheSeconds=3600
[badge-discord]:   https://img.shields.io/badge/discord-join-5865f2?style=flat-square&logo=discord&logoColor=white

[download]:    https://github.com/ChainedDevRBX/EclipseX/releases/latest/download/EclipseX.exe
[repo-latest]: https://github.com/ChainedDevRBX/EclipseX/releases/latest
[repo-issue]:  https://github.com/ChainedDevRBX/EclipseX/issues/new/choose
[discord]:     https://discord.gg/TSmp5S5rGM
[fishstrap]:   https://github.com/fishstrap/fishstrap
[bloxstrap]:   https://github.com/bloxstraplabs/bloxstrap
[dotnet]:      https://dotnet.microsoft.com/download/dotnet/6.0
[allowlist]:   https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569
