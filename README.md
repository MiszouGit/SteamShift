# SteamShift

A small Windows utility from 2015 for moving games between Steam libraries, such as from an SSD to
a larger hard drive, without uninstalling and downloading them again.

**This project is archived and kept for historical interest only.** Steam can now do this itself:
right-click a game, then choose Properties > Installed Files > Move install folder.

## Please don't run it

- **It can delete game files.** If a move fails or is cancelled, it deletes the destination folder,
  including anything that was already there.
- **One of its warnings names the wrong folder.** If it can't remove the original copy after a move,
  it tells you to delete the new one.
- **It can't read current Steam libraries.** The format of Steam's `libraryfolders.vdf` file has
  changed since this was written.

These problems won't be fixed. The code is as it was in 2015.

## About the code

A C# Windows Forms application for .NET Framework 4.5. It found the Steam libraries by reading
`libraryfolders.vdf`, listed the games in each one from their `appmanifest_*.acf` files, then moved
the game's folder and its manifest to the other library. Nearly all of it is in
[SteamShift/Form1.cs](SteamShift/Form1.cs).

## License

[GNU General Public License v2](LICENSE)
