# nekozame-debian

<p align="center"><img src="docs/logo.gif" alt="nekozame os logo: a pixelated catshark swimming above the chrome letters nekozame os and 猫鮫 in a bubble, underwater" width="640"></p>

nekozame os's desktop and apps, for Debian GNU/Linux 13 (trixie) and newer.

- [niri](https://github.com/YaLTeR/niri) with [DankMaterialShell](https://github.com/AvengeMedia/DankMaterialShell), from DMS's own Debian repos, the way its guide says
- nekozame os's shortcuts: Super for apps and windows, Alt+1-9 for workspaces. Super+Shift+/ shows every shortcut. Super+C/V/X work like Cmd on a Mac if you want (xremap)
- The animated catshark wallpaper, sharp on any screen shape, with the nekozame logo small, big or not at all <3
- The [nekozame theme](https://git.softnoise.space/nekozame-theme/) in DMS, GTK and Qt apps, Ghostty (see-through), btop, cava, yazi and Thunar, with the trans flag pointer and pink Tela circle icons
- Nerd Fonts everywhere, so icons show in the terminal and the bar. OpenDyslexic for the interface if you want it
- fastfetch with the bubble logo, and a prompt in the same colours
- Zen, ready for privacy: Dark Reader, uBlock Origin, Privacy Badger, LibRedirect, ClearURLs, Consent-O-Matic, DuckDuckGo, HTTPS-only, no telemetry, no WebRTC leaks. Zen in nekozame too
- [nala](https://gitlab.com/volian/nala) in place of apt: `apt` and `sudo apt` run nala, for parallel downloads and a clear list of what changes (`NEKOZAME_NALA=off` keeps plain apt)
- DankMaterialShell's login screen (greetd), in the same theme. It takes over from GDM or any other login screen; GNOME's isn't pulled in
- Discord with [Vencord](https://vencord.dev) and the nekozame theme, if you want it. It's the official download, not the flatpak, because a flatpak can't see your games, so Discord never shows what you're playing. Vencord goes back in by itself after Discord updates
- Music production and emulators on request

The theme and art come from [nekozame-os](https://github.com/purplekairi1312/nekozame-os) and nekozame-theme when you install, so each project keeps its own files. Only the Debian part lives here.

## Install

```sh
git clone https://git.softnoise.space/nekozame-debian.git ~/.local/share/nekozame-debian
~/.local/share/nekozame-debian/setup.sh
```

That downloads it with git and runs the setup. It asks about the optional bits and for your password when it installs packages. It keeps your own configs, and backs up what it changes to `~/.config-backup-nekozame-DATE` first. Run it again to update. Then log out and back in once.

`setup.sh --defaults` takes the defaults without asking. `setup.sh --no-sudo` changes nothing as root and writes those steps to `~/.local/share/nekozame/root-steps.sh` to run later.

## License

GPL-3.0-or-later. The wallpaper and logo (and `docs/logo.gif`) are nekozame art, CC BY-NC-SA 4.0; the wallpaper and logo are downloaded when you install.
