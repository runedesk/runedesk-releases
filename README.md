# RuneDesk — Releases

Download builds of **RuneDesk**, a desktop app for SSH, RDP, SFTP and port forwards, for Windows and Linux. There is one for macOS as well, but nobody has tried it on a Mac yet.

## Download

The current version is on the [**Releases page**](https://github.com/runedesk/runedesk-releases/releases/latest). Choose a file that starts with `runedesk-app`:

| Platform | File |
|---|---|
| Windows 10+ (x64), installer | `runedesk-app-v<version>-x86_64-pc-windows-msvc-setup.exe` |
| Windows 10+ (x64), portable | `runedesk-app-v<version>-x86_64-pc-windows-msvc.zip` |
| Debian 12+, Ubuntu 22.04+ | `runedesk-app-<version>-amd64.deb` |
| Fedora 36+ | `runedesk-app-<version>-x86_64.rpm` |
| Arch, CachyOS | `runedesk-app-<version>-x86_64.pkg.tar.zst` |
| Other Linux systems | `runedesk-app-<version>-x86_64.AppImage` |
| macOS 11+, Apple and Intel chips, experimental | `runedesk-app-<version>-macos-universal.zip` |

A release also holds files for apps that are already installed. `runedesk-preview` is for the previews of 0.2, and `RuneDesk-0.1.24` is for the old app. You do not need them.

## Updates

RuneDesk looks here for new versions. On Windows and with the AppImage, it downloads a new version by itself and asks for a restart. With the packages for Debian, Fedora and Arch and on macOS, it tells you when there is a new version, and you install it yourself.

Every version is signed. `checksums.txt.sig` is the signature of `checksums.txt`, and RuneDesk checks both before it installs anything.

## RuneDesk 0.1

Version 0.2 is a new app, written in Rust. RuneDesk 0.1 was made with Electron, and its last version is [0.1.24](https://github.com/runedesk/runedesk-releases/releases/tag/v0.1.24). Both can be installed at the same time, and 0.2 offers to import your sessions from 0.1.

## Links

- Website: https://runedesk.app
- Bugs and wishes: https://github.com/runedesk/runedesk-releases/issues

This repository only holds the downloads, not the source.
