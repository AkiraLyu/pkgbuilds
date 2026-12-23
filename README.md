# Personal Arch Linux packages

Each package directory contains its PKGBUILD, required support files and `.SRCINFO`.
KDE plugins, themes and settings live in [AkiraLyu/kde-plugins](https://github.com/AkiraLyu/kde-plugins).
Third-party packages continue to use their AUR maintainers.

Configure `~/.config/paru/paru.conf`:

```ini
[options]
PgpFetch
Devel
Provides

[bin]
Sudo = run0

[pkgbuilds]
Url = https://github.com/AkiraLyu/pkgbuilds.git
```

```sh
paru --sudo run0 -Sy --pkgbuilds
paru --sudo run0 -S kde-config
kde-config
```

`kde-config` pulls in App Grid, Adjustable Task Manager, Kate translucent bars,
WeChat Glass, `darkly-akira-git`, and the Darkly translucent Plasma theme. Rebuild
`wechat-glass-live` after KWin ABI changes and log in again.

`darkly-akira-git` builds the `fix/surface-format-reentrancy` branch of
[AkiraLyu/Darkly](https://github.com/AkiraLyu/Darkly/tree/fix/surface-format-reentrancy).
It provides `darkly` and `darkly-bin`, runs the `kstyle6` unit tests during build,
and replaces upstream `darkly-bin` until the Wayland surface format regression is
fixed upstream.

Other personal packages include `wps-fps-unlock-git`, `zhihu-collection-export-git`,
`gamescope-git` (the Anime4K fork)  and `foxvault-git`.

`niri-akira-git` builds the `feat/popup-shadows` branch of
[AkiraLyu/niri](https://github.com/AkiraLyu/niri/tree/feat/popup-shadows).
It provides `niri` and conflicts with other niri packages. The recipe uses
size-oriented Rust optimization, full LTO, stripped symbols, and XZ compression.
Panics terminate the process without stack unwinding. Default compositor features
and session files are included.

```sh
paru --sudo run0 -S niri-akira-git
```

`shiguang-diary-git` tracks
[AkiraLyu/shiguang-diary](https://github.com/AkiraLyu/shiguang-diary). It builds the
native C17 and GTK4 desktop client with Meson, runs the upstream C unit tests in
isolated configuration directories, and installs the Wayland background-effect protocol
license, desktop launcher, icons, and documentation.

```sh
paru --sudo run0 -S shiguang-diary-git
shiguang-diary
```

`kde-mimeapps-export-git` exports effective KDE file associations for other desktops.
It tracks
[AkiraLyu/kde-mimeapps-export](https://github.com/AkiraLyu/kde-mimeapps-export).

```sh
paru --sudo run0 -S kde-mimeapps-export-git
kde-mimeapps-export --dry-run
```

`ceramics-mk2-ctl-git` tracks
[AkiraLyu/ceramics-mk2-ctl](https://github.com/AkiraLyu/ceramics-mk2-ctl). It builds
the pure-C11 Session D-Bus daemon (`ceramicsd`), native CLI (`ceramics-ctl`), and
GTK4/Libadwaita desktop controller (`ceramics-mk2-gtk`) with Meson, runs the
protocol unit tests, and installs the D-Bus activation service, `systemd --user`
unit, desktop launcher, monochrome icon, protocol documentation, and MIT license.

```sh
paru --sudo run0 -S ceramics-mk2-ctl-git
ceramics-mk2-gtk
```

`noto-sans-akira-git` installs six desktop font weights from
[AkiraLyu/noto-sans](https://github.com/AkiraLyu/noto-sans). The family preserves
Noto Sans CJK SC Latin glyphs and provides proportional Western punctuation.
The optional DemiLight face is stored outside the font search path. The package
enables its Fontconfig configuration by default for `sans-serif`, `system-ui`,
and symbol fallback while preserving explicitly requested fonts and monospace
selection. Arch Linux's Fontconfig hook manages the system configuration
link on installation, upgrade, and removal.

```sh
paru --sudo run0 -S noto-sans-akira-git
```

Restart browsers after installation or upgrade.

The archive, Fcitx5, TeX Live and Wine meta packages are maintained only here.

After editing a recipe, regenerate its `.SRCINFO` with `makepkg --printsrcinfo`.
Package sources and build output are not committed.
