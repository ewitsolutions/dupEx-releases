# dupEx — Duplicate Exterminator for Linux

Official downloads of **dupEx**, a duplicate file finder for Linux with a GTK 4 interface. Scanning is free and unlimited; a one-time license key unlocks deleting from within the program.

Product page, screenshots and licenses: https://ewitsolutions.com/apps/dupex-duplicate-exterminator/

## What it does

- **Certain, not "probably"**: files are compared by size and a 256-bit BLAKE3 hash, with optional byte-for-byte verification.
- **Choosing which copy goes**: selection rules by path, name, age or regular expression. Single files, or all duplicates in a folder with or without its subfolders, can be protected; protected files are never selected for deletion.
- **Work while it scans**: duplicates can be reviewed, selected and deleted while the scan is still running.
- **Clear at every step**: tooltips on the controls, a warning before a deletion or a move to the trash that would fail, and every action is logged.
- **Local disks and network shares**, including shares connected in the file manager — an `smb://` address can be typed in or dropped.
- 23 languages; light and dark themes.

## Download

The current version is the release marked **Latest** under [Releases](https://github.com/ewitsolutions/dupEx-releases/releases/latest). It lists the packages, the distributions each one fits and how to install it:

- **.deb**: Ubuntu 24.04+ and its flavours, Linux Mint 22+, Debian 13+, MX 25+, Zorin 18+, KDE neon
- **.rpm**: Fedora 40+, openSUSE Leap 16 / Tumbleweed
- **AppImage** and **tar.gz**: any distribution, including Arch Linux, CachyOS, Manjaro and Garuda
- **Flatpak bundle**: older distributions or a sandboxed install
- **Snap Store** (for those who prefer Snap): `sudo snap install dupex`

Questions and bug reports: [Issues](https://github.com/ewitsolutions/dupEx-releases/issues).
