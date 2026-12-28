# Texodus for Arch Linux

An unofficial **Arch Linux package** (`.pkg.tar.zst`) of **[Texodus](https://github.com/w512/Texodus) 5.2.0**, the modern, fast, small and beautiful Markdown viewer and editor by [w512](https://github.com/w512). Install it with `pacman` and Texodus appears in your application menu.

> **This is an unofficial fork for packaging.** Texodus itself is made by w512. This repository only contains this README. **The package itself is on the [Releases](https://github.com/aliplayz24-arch/texodus-arch/releases) page.** If you find a bug in the app, please report it [upstream](https://github.com/w512/Texodus/issues). If the problem is with the package or the install, report it here.

---

## What is Texodus?

Texodus is a Markdown viewer and editor. Texodus 5 is a native editor built with Rust and GPUI, so it does not run inside a web browser engine. It is released for macOS, Windows and Linux upstream, and this fork adds a package for Arch Linux.

### New in 5.2.0

* **Aligned split view.** Text has the same width in both panes. With the same font and font size, paragraphs, lists and code stay level with the editor.
* **Smooth synchronized scrolling.** The other pane follows your scrolling without jumps, also inside long paragraphs.
* **Line numbers in the preview.** They match the lines of your file, including blank ones. Turn them on in **Settings → Text & Layout → Line Numbers in Preview**.

For the full feature list and older release notes, see the [upstream project](https://github.com/w512/Texodus).

**Coming from Texodus 4.x?** Your Markdown files open directly. Preferences and open sessions from 4.x are kept separately, so you will need to set your preferences again.

---

## Download

The package is not stored in the repository's files. **Go to the [Releases](https://github.com/aliplayz24-arch/texodus-arch/releases) page** and download these files from the latest release:

| File | Description |
|---|---|
| `texodus-5.2.0-1-x86_64.pkg.tar.zst` | The package for 64-bit Intel/AMD Arch Linux |
| `SHA256SUMS.txt` | SHA-256 checksum for the package |

## Install

Run these in the folder where you saved both files.

1. Check that the download is intact. It should print `OK` for the package:

   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```

   If it prints `FAILED`, download the file again and do not install it.

2. Install the package:

   ```bash
   sudo pacman -U texodus-5.2.0-1-x86_64.pkg.tar.zst
   ```

   `pacman` installs any other packages that Texodus needs and shows them to you before it continues.

3. Start Texodus from your application menu, or run `texodus` in a terminal.

### Look inside before installing (optional)

```bash
pacman -Qip texodus-5.2.0-1-x86_64.pkg.tar.zst    # package information and dependencies
pacman -Qlp texodus-5.2.0-1-x86_64.pkg.tar.zst    # list of files it will install
```

## Update and uninstall

This package is not in a repository, so `pacman -Syu` will not update it. To update, download the newer `.pkg.tar.zst` from a later release and run `sudo pacman -U` on it again.

To remove Texodus:

```bash
sudo pacman -R texodus
```

Your Markdown documents are never touched by installing or removing the package.

---

## Known limitations

* The package is built for **x86_64 only**, the same as upstream's Linux builds.
* It is **not in the official Arch repositories or the AUR**, and it is **not signed**, so `pacman` cannot verify it against a key. Only trust packages you downloaded from this repository's release page.
* Features and behaviour come from upstream Texodus. This fork does not change the app.

## Reporting problems

* **Problems with the app itself** (editing, preview, crashes, features): please [open an issue upstream](https://github.com/w512/Texodus/issues).
* **Problems with this package** (install errors, missing files, wrong dependencies): please [open an issue here](https://github.com/aliplayz24-arch/texodus-arch/issues). Include your Arch version (`uname -a`), the output of `pacman -Qi texodus`, and the full `pacman` output if the install failed.

## License

Texodus is licensed under the **GNU General Public License v3.0**, and so is this fork. The full text is in the [upstream `LICENSE.txt`](https://github.com/w512/Texodus/blob/master/LICENSE.txt).

Texodus is created by [w512](https://github.com/w512). All credit for the application belongs to the upstream project and its contributors.
