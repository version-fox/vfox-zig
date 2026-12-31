# Using a Zig that is already on the machine

[中文](zh-CN/link.md) | [English](link.md)

`vfox link --detect zig` can link an existing Zig from Homebrew, Scoop, WinGet (Unreleased), mise, asdf, zvm, an unpacked archive, or another package that meets the checks below. It needs vfox 1.1.0 or later (`vfox --version`).

```bash
vfox link --detect zig
```

vfox lists what the plugin found and links what you pick. `vfox link --detect -y zig` links everything without asking. Afterwards `vfox use zig@...` works as usual: `vfox list zig` shows the linked versions with their paths, and `vfox uninstall` removes only the link, leaving the Zig where it is.

## What it finds

- The directories on `PATH` are searched for `zig` (`zig.exe` on Windows). Package installs are subject to the layout checks below. On Linux and macOS the plugin follows symbolic links, so `/usr/bin/zig` that links to `/usr/lib/zig/zig` is reported as `/usr/lib/zig`. On Windows it does not resolve the link target.
- The version managers, on Linux and macOS: mise (`~/.local/share/mise/installs/zig`), asdf (`~/.asdf/installs/zig`) and zvm (`~/.zvm`). Each keeps a directory per version, and mise and asdf are searched one level deeper as well, since they can keep the zig in a folder inside a version's directory. On Windows, mise (`%USERPROFILE%\.local\share\mise\installs\zig`) and zvm (`%USERPROFILE%\.zvm`) are searched the same way.
- Scoop's apps (`%USERPROFILE%\scoop\apps\zig`) on Windows.
- Unreleased: on Windows, the plugin looks for WinGet packages in `%LOCALAPPDATA%\Microsoft\WinGet\Packages` for the current user and `%ProgramFiles%\WinGet\Packages` for the machine. The plugin checks each `zig.zig_<source>` directory and its immediate subdirectories for `zig.exe` and its library. WinGet's `Links` directory on `PATH` contains only a link to `zig.exe`, not the library.
- The system directories: `/usr/local`, `/opt` and `/usr/lib` on Linux and macOS, and `C:\Program Files\zig` on Windows. Each is searched itself and one level below it, so `/opt/zig-linux-x86_64-0.12.1` is found.

## What counts as a Zig

A directory is reported when all of these hold:

- it holds the `zig` executable (`zig.exe` on Windows);
- the standard library is in `lib/std/std.zig` beside the executable, as in the official archives, or in `lib/zig/std/std.zig` under the package prefix on macOS or Linux. In the packaged layout, the executable must be the only entry in the package's `bin` listing, because vfox adds that directory to PATH;
- `zig version` runs and prints a version, which is the name the install gets (`0.13.0`, or `0.14.0-dev.2577+271452d22` for a development build).

These are left out:

- vfox's own installs: everything under its home directory, which is `VFOX_HOME` when that is set and a `.vfox` directory otherwise, and any `cache/zig/v-<version>` directory, where vfox keeps each install, whichever home it was made in;
- shim directories, such as `~/.asdf/shims`, `~/.local/share/mise/shims`, or Chocolatey's `bin`. A shim runs whichever version the manager selected, not the one beside it;
- relative entries on `PATH`;
- a packaged Zig in a shared directory such as `/usr/bin`, even when its standard library is under the package prefix. Link it by hand if you want vfox to add that directory to `PATH`;
- a version that is already installed or linked, and a second copy of a version that was found already (the first one found is kept, and `PATH` comes first).

The checks for vfox's own installs and for shim directories ignore letter case on Windows and macOS, whose file systems ignore case by default. Everywhere else, Linux included, names are compared as spelled: `/srv/VFox/bin` is not inside `VFOX_HOME=/srv/vfox`, so a zig there is reported.

A copy without a standard library in either layout is left out, because zig could not find its library there.

## Linking by hand

To link a copy that `--detect` leaves out, give vfox the directory holding the executable. For an unpacked archive, that is the directory that holds both `zig` and its `lib` folder.

```bash
vfox link zig@0.12.1 /opt/zig-linux-x86_64-0.12.1
vfox use --global zig@0.12.1
```

For a packaged Zig that shares a `bin` directory, give vfox that directory. For example, use `vfox link zig@0.17.1 /usr/bin` if that is where this release's executable lives. Using the link adds the shared directory to `PATH`.

## Removing a link

`vfox uninstall zig@0.12.1` removes the link and nothing else. The Zig stays where it was, so it is still there for the package manager or the version manager that installed it.
