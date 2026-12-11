<h1 align="center"><img src="docs/hero.svg" width="100%" alt="FolderTint, folder colors and icons for Windows 10 and 11. Right-click a folder, choose Change Folder Icon, pick Red, and the folder turns red."></h1>

Give any folder on Windows 10 or 11 its own color and icon. Pick a color, a folder style, a cover picture or a
sticker, then apply it from the app, from the right-click menu or from the command line. Everything is drawn on
your PC: no account, no internet, nothing uploaded.

**[Download FolderTintSetup.exe](https://github.com/marrwan2005-coder/FolderTint/releases/latest/download/FolderTintSetup.exe)**
or [see all releases](https://github.com/marrwan2005-coder/FolderTint/releases).

By **[Marrwan Gamal Danewar](https://github.com/marrwan2005-coder)**.

## 12 main colors

Right-click any folder and choose *Change Folder Icon*: these twelve come first, in this order. They are always there
and can't be changed; *Tools > Menu Editor* adds your own favorite icons after them.

<img src="docs/colors.png" width="100%" alt="The 12 main colors as folders, in menu order: Red, Green, Blue, Orange, Azure, Pink, Violet, White, Black, Gray, Brown and Lemon.">

## Styles and covers

Pick the real Windows 11 folder, recolored, or one of five drawn styles: Windows 7, Windows 10, macOS Big Sur,
macOS Tahoe and FolderTint's own. Each takes any of 96 named colors or any color from the color wheel, and your own
picture or one of 16 built-in covers goes inside the folder front.

<img src="docs/styles.png" width="100%" alt="Folders in the Windows 7, Windows 10, macOS Big Sur, macOS Tahoe and FolderTint styles, and folders with the Sunrise, Lagoon, Meadow, Night Sky and Terrazzo covers.">

## What else it does

- **Stickers:** an emoji or picture on top of the folder. *Remove Background* cuts a plain background out of a picture.
- **Many folders at once:** drop folders on the window, or apply to every subfolder.
- **Right-click menu:** *Change Folder Icon* on any folder, in the Windows 11 menu or in the classic menu, which works
  everywhere.
- **Also:** undo and redo, favorites and recents, icon packs (`.tintpack`), the Thumbnail Generator (folder icons
  from album art and other pictures inside them), light and dark themes that follow Windows.

## Install it

Download `FolderTintSetup.exe` from the [Releases page](https://github.com/marrwan2005-coder/FolderTint/releases) and
run it. It installs for your account with no administrator prompt (or for all users, if you choose), adds FolderTint
to the Start menu, and uninstalls from *Settings > Apps*. Windows may warn about an unknown publisher the first time:
choose *More info > Run anyway*.

No installer wanted? Download `FolderTint-windows-x64.zip`, unzip it anywhere and run `FolderTint.exe`.

The Windows 11 right-click menu also needs Developer Mode and Microsoft's free
[.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (x64). FolderTint tells you if either is missing.

Your favorites, packs and settings are kept in `%APPDATA%\FolderTint`.

## Update it

Download the [newest `FolderTintSetup.exe`](https://github.com/marrwan2005-coder/FolderTint/releases/latest/download/FolderTintSetup.exe)
and run it: it installs over the old version and keeps your favorites, packs and settings. With the zip, replace the
old folder with the new one.

To hear when a new version is out, choose *Watch > Custom > Releases* at the top of this page.

## Command line

```powershell
FolderTint.exe --folder "D:\Photos" --color blue --apply
FolderTint.exe --folder "D:\Music" --style windows-7 --sticker "emoji:🎵" --apply
FolderTint.exe --folder "D:\Photos" --reset
FolderTint.exe --color teal --style macos-tahoe --output teal.png
FolderTint.exe --help
```

## License

Free to use and share, not open source: anyone may download, use and pass on the installer unchanged, but it may not
be sold, modified or reverse-engineered. The source code is kept privately by the author. See [LICENSE](LICENSE).
© 2026 Marrwan Gamal Danewar.

The app includes third-party software under its own licenses: Qt 6 and PySide6 (LGPL-3.0, source at
<https://code.qt.io>), NumPy (BSD-3-Clause) and Python (PSF License). Their license texts ship with the app, in the
`licenses` folder next to `FolderTint.exe`.

## Author

Marrwan Gamal Danewar ([@marrwan2005-coder](https://github.com/marrwan2005-coder) on GitHub)
