# 使用机器上已有的 Zig

[中文](link.md) | [English](../link.md)

`vfox link --detect zig` 可以链接机器上已有的 Zig，例如通过 Homebrew、Scoop、WinGet（未发布）、mise、asdf、zvm 安装的版本、自己解压的副本，以及符合下方检测条件的其他软件包。这个命令需要 vfox 1.1.0 或更新的版本（用 `vfox --version` 查看）。

```bash
vfox link --detect zig
```

vfox 会列出插件找到的安装，你选择要链接的。`vfox link --detect -y zig` 不询问，全部链接。之后 `vfox use zig@...` 照常工作：`vfox list zig` 会用路径标出已链接的版本，`vfox uninstall` 只删除链接，Zig 本身留在原处。

## 会找什么

- 在 `PATH` 的各个目录中查找 `zig`（Windows 上是 `zig.exe`）。软件包安装的 Zig 还需满足下方的目录结构要求。在 Linux 和 macOS 上，插件会跟随符号链接，所以指向 `/usr/lib/zig/zig` 的 `/usr/bin/zig` 会被报告为 `/usr/lib/zig`。在 Windows 上，插件不解析符号链接的目标。
- 版本管理器（Linux 和 macOS）：mise（`~/.local/share/mise/installs/zig`）、asdf（`~/.asdf/installs/zig`）和 zvm（`~/.zvm`）。它们为每个版本保存一个目录；mise 和 asdf 还会再往下查一层，因为它们可能在版本目录里再放一层文件夹。Windows 上同样查找 mise（`%USERPROFILE%\.local\share\mise\installs\zig`）和 zvm（`%USERPROFILE%\.zvm`）。
- Windows 上 Scoop 的应用（`%USERPROFILE%\scoop\apps\zig`）。
- 未发布：在 Windows 上，插件会在当前用户的 `%LOCALAPPDATA%\Microsoft\WinGet\Packages` 和全机的 `%ProgramFiles%\WinGet\Packages` 中查找 WinGet 软件包。插件只在这些目录下的 `zig.zig_<来源>` 包目录及其直接子目录中查找 `zig.exe` 和标准库。WinGet 加入 `PATH` 的 `Links` 目录中只有指向 `zig.exe` 的链接，没有标准库。
- 系统目录：Linux 和 macOS 上的 `/usr/local`、`/opt`、`/usr/lib`，以及 Windows 上的 `C:\Program Files\zig`。每个目录本身及其下一层子目录都会被查找，所以 `/opt/zig-linux-x86_64-0.12.1` 能被找到。

## 什么样的目录算作 Zig

同时满足下面三条的目录才会被报告：

- 里面有 `zig` 可执行文件（Windows 上是 `zig.exe`）；
- 标准库位于可执行文件旁边的 `lib/std/std.zig`，这是官方压缩包的目录结构。在 macOS 或 Linux 上，也可以位于安装前缀下的 `lib/zig/std/std.zig`。使用后一种结构时，`bin` 的目录列表里只能有 Zig 可执行文件，因为 vfox 会把整个目录加入 `PATH`；
- `zig version` 能运行并打印版本号，这就是安装的名字（`0.13.0`，或开发版的 `0.14.0-dev.2577+271452d22`）。

下面这些会被跳过：

- vfox 自己的安装：它的主目录下的一切（设置了 `VFOX_HOME` 时为该目录，否则为 `.vfox` 目录），以及任何 `cache/zig/v-<版本>` 目录，那是 vfox 保存每个安装的位置，不论它是在哪个主目录中安装的；
- shim 目录，例如 `~/.asdf/shims`、`~/.local/share/mise/shims`，或 Chocolatey 的 `bin`。shim 运行的是管理器当前选中的版本，而不是旁边的那一个；
- `PATH` 中的相对路径条目；
- 位于 `/usr/bin` 等共享目录的软件包，即使标准库位于安装前缀下也会被跳过。如果希望 vfox 将该目录加入 `PATH`，请手动链接；
- 已经安装或已经链接的版本，以及同一版本的第二份副本（保留先找到的那一个，而 `PATH` 排在最前）。

在 Windows 和 macOS 上，检查 vfox 自己的安装和 shim 目录时不区分字母大小写，因为这两个系统的文件系统默认不区分大小写。其它系统（包括 Linux）按写法逐字比较：`/srv/VFox/bin` 不在 `VFOX_HOME=/srv/vfox` 之内，因此其中的 Zig 会被报告。

如果两种目录结构下都找不到标准库，就会跳过这个副本，因为 Zig 无法在这些位置找到标准库。

## 手动链接

要链接 `--detect` 跳过的副本，请指定存放可执行文件的目录。对于解压后的副本，`lib` 目录就在可执行文件旁边。

```bash
vfox link zig@0.12.1 /opt/zig-linux-x86_64-0.12.1
vfox use --global zig@0.12.1
```

如果软件包将 Zig 安装在共享的 `bin` 目录，请指定该目录。例如，当该版本的可执行文件位于 `/usr/bin` 时，运行 `vfox link zig@0.17.1 /usr/bin`。使用该链接会把共享目录加入 `PATH`。

## 删除链接

`vfox uninstall zig@0.12.1` 只删除链接，不删除其它内容。Zig 留在原处，安装它的包管理器或版本管理器仍然可以使用。
