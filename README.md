# VistaSync

Wallpaper manager for Windows 11 and Linux with mixed landscape and portrait displays. It never puts a landscape image on a portrait screen, and it picks wallpapers that look good side by side. It does nothing between changes.

## Install on Windows

1. Download [VistaSync-Setup.exe](https://github.com/manuelrdev/multipaper/releases/latest/download/VistaSync-Setup.exe) and run it. It needs no administrator rights and adds VistaSync to the Start menu.
2. The installer is not code-signed, so Windows may show "Windows protected your PC". Choose More info > Run anyway.

To update, open VistaSync and press the version number at the bottom right, then **Update to …**. It downloads the new version, installs it and reopens. Your library, folders and settings are kept.

## Install on Linux

Download the package for your system from the [latest release](https://github.com/manuelrdev/multipaper/releases/latest), then install it from the folder it is in:

| System | Command |
|---|---|
| Ubuntu, Debian, Mint | `sudo apt install ./vistasync-linux-x64.deb` |
| Fedora | `sudo dnf install ./vistasync-linux-x64.rpm` |
| CachyOS, Arch | `sudo pacman -U vistasync-linux-x64.pkg.tar.zst` |
| Others | Unpack `vistasync-linux-x64.tar.gz` and run `vistasync/vistasync` |

Start VistaSync from the applications menu. **Check for updates** in the window installs newer versions the same way and asks for your password.

It works on KDE Plasma, GNOME, XFCE, Cinnamon, MATE, Sway and Hyprland. Sway, Hyprland and similar need the package `swaybg`. On those, add `vistasync --background` to the start-up commands of your configuration. `vistasync status` shows what VistaSync sees on your computer.

Closing the window keeps wallpapers changing without a tray icon. For keyboard shortcuts, let your desktop run `vistasync next`, `vistasync favorite`, `vistasync hide` or `vistasync pause`.

## Choose your pictures

- **What you like.** The first start asks which kinds of pictures you want, such as nature, space, cyberpunk or anime scenery. Suggestions and automatic downloads use only these.
- **Get more online.** Choose Vertical or Horizontal, tick the pictures you like and press Download.
- **Your own folders.** Select a display, then add a folder for that display alone or for all displays: **Pictures** on Windows, **Folders…** on Linux. Pictures in a display's own folder are shown there whatever their shape. **Online** uses suggestions only.
- **Videos (Windows only).** **Pictures > Play a video** plays a file of yours behind the desktop icons, silently. It uses the graphics card while it plays, and pauses when a window covers the display or on battery. VistaSync offers no videos to download.

Online pictures are always limited to safe for work. Pictures of people, above all women and anime girls, are refused by their tags unless you allow them. This relies on how the website's users tagged a picture, so one can occasionally slip through: choose **Never show again**. Your own blocked words are in Settings.

## Hotkeys on Windows

Default hotkeys: `Win+Alt+N` next, `Win+Alt+S` favorite, `Win+Alt+X` never show again, `Win+Alt+U` pause.

## Check the resource budgets on Windows

| Budget | Limit |
|---|---|
| CPU, idle | 0.1% |
| GPU, idle | 0% |
| Working set, idle | 35 MB |

1. Start VistaSync, let it finish downloading, close the window and wait two minutes.
2. In a terminal, run `& "$env:LOCALAPPDATA\Programs\VistaSync\vistasync-cli.exe" profile 60`. It prints CPU, working set and private bytes, and exits with code 1 if CPU or working set is over budget.
3. For GPU, open Task Manager > Details, right-click a column header > Select columns > GPU. It should read 0.
4. For wake-ups, run this in an elevated prompt while idle, then open the file in Windows Performance Analyzer and look at CPU Usage (Precise) for VistaSync.exe:

```
wpr -start CPU
timeout /t 60
wpr -stop idle.etl
```

Read the memory numbers with care. Task Manager's Processes tab shows the private working set. VistaSync asks Windows to page out unused memory after each burst of work, which lowers the working set but not private bytes, so `profile` prints both.

To look for leaks, press `Win+Alt+N` fifty times, wait two minutes and profile again. Working set and handle count should return to about where they were.

## Data

The library, settings and `vistasync.log` are in `%LocalAppData%\VistaSync`. The program is in `%LocalAppData%\Programs\VistaSync`. Problems are written to the log and never shown as popups. Uninstall from Windows Settings > Apps; this leaves the library, which you can delete yourself.

On Linux the library is in `~/.local/share/VistaSync` and the program in `/usr/lib/vistasync`. After an upgrade that changes the database, the copy from before is kept next to it as `vistasync.db.backup`.

## Help and ideas

Found a problem, or want to suggest something? [Open an issue](https://github.com/manuelrdev/multipaper/issues).

