# dupEx — Duplicate Exterminator for Linux

Official downloads of **dupEx**, a duplicate file finder for Linux with a GTK 4 interface. Scanning is free and unlimited; a one-time license key unlocks deleting from within the program.

Product page, screenshots and licenses: https://ewitsolutions.com/apps/dupex-duplicate-exterminator/

## What it does

- **Certain, not "probably"**: files are compared by size and a 256-bit BLAKE3 hash, with optional byte-for-byte verification.
- **Choosing which copy goes**: selection rules by path, name, age or regular expression. Single files, or all duplicates in a folder with or without its subfolders, can be protected; protected files are never selected for deletion.
- **Work while it scans**: duplicates can be reviewed, selected and deleted while the scan is still running.
- **Clear at every step**: tooltips on the controls, a warning before a deletion or a move to the trash that would fail, and every action is logged.
- **Local disks and network shares**, including shares connected in the file manager — an `smb://` address can be typed in for shares connected through gvfs (GNOME Files, Nemo, Thunar, Caja); shares opened in Dolphin are added with the **Folder** button.
- 23 languages; light and dark themes.

## Download

The current version is the release marked **Latest** under [Releases](https://github.com/ewitsolutions/dupEx-releases/releases/latest). It lists every file with a direct link and the distributions each one fits:

- **.deb**: Ubuntu 24.04+ and its flavours, Linux Mint 22+, Debian 13+, MX 25+, Zorin 18+, KDE neon
- **.rpm**: Fedora 40+, openSUSE Leap 16 / Tumbleweed
- **AppImage** and **tar.gz**: any distribution, including Arch Linux, CachyOS, Manjaro and Garuda
- **Flatpak bundle**: older distributions or a sandboxed install
- **Snap Store** (for those who prefer Snap): `sudo snap install dupex`

### Requirements

- One file per format — every download runs on any 64-bit PC and automatically uses the fastest instructions the CPU supports (SSE4.1 / AVX2).
- **deb, rpm, AppImage and tar.gz** need GTK 4.12 and glibc 2.39: Ubuntu 24.04+ and its flavours, Linux Mint 22+, Debian 13+, MX 25+, Zorin 18+, KDE neon, Fedora 40+, openSUSE Leap 16 / Tumbleweed, Arch / CachyOS / Manjaro / Garuda.
- **Flatpak and Snap** ship their own GTK and glibc, which is why they also run on older releases (for example Ubuntu 20.04 or Linux Mint 20). On Linux Mint the Snap is not an option — Mint blocks snapd by default.

## Installing

- **deb**
  ```
  sudo apt install ./dupex_<version>_amd64.deb
  ```

- **rpm**
  ```
  sudo dnf install ./dupex-<version>.x86_64.rpm
  ```

  on openSUSE import the signing key once first — `dupex-release-key.asc` is attached to every release, next to the packages:

  ```
  sudo rpm --import dupex-release-key.asc
  sudo zypper install ./dupex-<version>.x86_64.rpm
  ```

- **AppImage** — make it executable and run it

  ```
  chmod +x ./dupex-<version>-x86_64.AppImage
  ./dupex-<version>-x86_64.AppImage
  ```

- **tar.gz** — unpack and run the installer, which also resolves missing dependencies

  ```
  tar xzf ./dupex-<version>-linux-x86_64.tar.gz
  cd dupex-<version>-linux-x86_64
  ./install.sh
  ```

- **Flatpak** — needs the Flathub remote in the same scope, otherwise the runtime is missing:

  ```
  flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
  flatpak install --user ./dupex-<version>.flatpak
  ```

- **Snap** — from the Snap Store, then connect the three permissions by hand (external drives and shares below /mnt and /media, storage type detection):

  ```
  sudo snap install dupex
  sudo snap connect dupex:removable-media
  sudo snap connect dupex:mount-observe
  sudo snap connect dupex:hardware-observe
  ```

Everything beyond this — what each Snap permission does, a system-wide Flatpak, the file-manager menu, troubleshooting and removal — is in **`INSTALL.md`**, attached to every release. Arch, CachyOS, Manjaro and Garuda have no native package; take the AppImage or the tar.gz.

Each release also carries `SHA256SUMS` and signatures; how to check them is on the release page.

Questions and bug reports: [Issues](https://github.com/ewitsolutions/dupEx-releases/issues).
