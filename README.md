# RuneDesk — Releases

Download builds of **RuneDesk**, a desktop app for SSH, RDP, SFTP and port forwards.

There are two versions right now:

- **RuneDesk Preview 0.2** is the new app, native and written in Rust, for Windows and Linux. There is one for macOS as well, but nobody has tried it on a Mac yet.
- **RuneDesk 0.1** is the app that most people have, for Windows and Linux.

Both can be installed at the same time.

## Download

Everything is on the [**Releases page**](https://github.com/runedesk/runedesk-releases/releases). The previews are marked as prereleases there.

| Platform | RuneDesk Preview 0.2 | RuneDesk 0.1 |
|---|---|---|
| Windows 10+ (x64), installer | `runedesk-preview-v<version>-x86_64-pc-windows-msvc-setup.exe` | `RuneDesk-<version>-x64.exe` |
| Windows 10+ (x64), portable | `runedesk-preview-v<version>-x86_64-pc-windows-msvc.zip` | — |
| Debian, Ubuntu | `runedesk-preview-<version>-amd64.deb` | `RuneDesk-<version>-amd64.deb` |
| Fedora (0.1 also RHEL, openSUSE) | `runedesk-preview-<version>-x86_64.rpm` | `RuneDesk-<version>-x86_64.rpm` |
| Arch, CachyOS | `runedesk-preview-<version>-x86_64.pkg.tar.zst` | `RuneDesk-<version>-x86_64.pkg.tar.zst` |
| Other Linux systems | `runedesk-preview-<version>-x86_64.AppImage` | `RuneDesk-<version>-x86_64.AppImage` |
| macOS 11+, Apple and Intel chips, experimental | `runedesk-preview-<version>-macos-universal.zip` | — |

Both versions check this repository for updates. RuneDesk 0.1 installs them by itself. The preview, from 0.2.0-preview.3 on, downloads a new version on Windows and with the AppImage, and asks for a restart. With the packages for Debian, Fedora and Arch and on macOS, it tells you when there is a new version, and you install it yourself.

Every new preview is signed. `checksums.txt.sig` is the signature of `checksums.txt`, and the preview checks both before it installs anything.

## Links

- Website: https://runedesk.app
- Bugs and wishes: https://github.com/runedesk/runedesk-releases/issues

This repository only holds the downloads, not the source.
