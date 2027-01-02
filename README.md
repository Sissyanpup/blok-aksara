**English** · [Bahasa Indonesia](README.id.md)

![Blok Aksara: make a font, block by block](images/banner-en.png)

# Blok Aksara: Blocky Font Maker

**Blok Aksara is an offline font maker for Windows, Linux, and Android.** Draw blocky, pixel-style, or modular letters on a grid, refine them with a vector pen, and export them as SVG or as an OTF font. It works for Latin, Sundanese, Javanese, Balinese, Lampung, Arabic, Thai, and scripts you invent yourself.

<a href="BlokAksara-Windows.zip?raw=true"><img src="images/download-windows-en.png" width="300" alt="Download for Windows"></a> <a href="#linux-64-bit"><img src="images/download-linux-en.png" width="300" alt="Download for Linux"></a> <a href="BlokAksara-Android.apk?raw=true"><img src="images/download-android-en.png" width="300" alt="Download for Android"></a>

> [!IMPORTANT]
> **What makes it different**
> - **Blocks and vectors on one canvas.** Build the letter from blocks, then smooth it with free lines, a two-handle pen, and free cuts.
> - **No account, no internet.** Your drawings stay on your own device.
> - **Not just Latin.** Letter lists for Sundanese, Javanese, Balinese, Lampung, Arabic, Thai, and Tarya Awa are included, or start empty with a script you made up.
> - **Four `.otf` fonts in one ZIP** from one set of drawings, for Latin and six other scripts. Marks attach, conjuncts stack, and Arabic letters join by themselves.

| Windows | Android |
|---|---|
| <img src="images/windows-en.png" width="560" alt="Blok Aksara on Windows, drawing the letter ga"> | <img src="images/android-en.png" width="200" alt="Blok Aksara on Android, drawing the letter da"> |

## Install

### Windows 10 and 11 (64-bit)

1. [Download the ZIP](BlokAksara-Windows.zip?raw=true), right-click it, and choose **Extract All**.
2. Open the `BlokAksara` folder and double-click **Open Blok Aksara.bat**. Your browser opens by itself.
3. Keep the black window open while you work. Close it to stop the app.

There is nothing else to install. If you see "Windows protected your PC", click **More info**, then **Run anyway**. It appears because the app has no digital signature.

### Linux (64-bit)

| Your system | Download | Install |
|---|---|---|
| Debian, Ubuntu, Mint | [BlokAksara-Debian.deb](BlokAksara-Debian.deb?raw=true) | `sudo apt install ./BlokAksara-Debian.deb` |
| Arch, Manjaro, EndeavourOS | [BlokAksara-Arch.pkg.tar.zst](BlokAksara-Arch.pkg.tar.zst?raw=true) | `sudo pacman -U BlokAksara-Arch.pkg.tar.zst` |
| Fedora | [BlokAksara-Fedora.rpm](BlokAksara-Fedora.rpm?raw=true) | `sudo dnf install ./BlokAksara-Fedora.rpm` |
| openSUSE | [BlokAksara-Fedora.rpm](BlokAksara-Fedora.rpm?raw=true) | `sudo zypper install ./BlokAksara-Fedora.rpm` |
| Other distributions | [BlokAksara-Linux.tar.xz](BlokAksara-Linux.tar.xz?raw=true) | Nothing to install. Extract it, then run `./open-blok-aksara.sh` in the `BlokAksara` folder |

1. Download the file for your system and open a terminal in the folder where you saved it.
2. Run the command from the table.
3. Open **Blok Aksara** from your app menu, or type `blok-aksara` in a terminal. Your browser opens by itself.
4. Keep the terminal window open while you work. Close it to stop the app.

The packages have no digital signature. On openSUSE, choose to ignore the warning if `zypper` asks. On Fedora, add `--nogpgcheck` to the command if `dnf` refuses.

Needs an x86_64 computer with glibc 2.28 or newer. ARM devices such as Raspberry Pi, and Alpine Linux, are not supported yet.

### Android 8 and up

1. [Download the APK](BlokAksara-Android.apk?raw=true) on your phone and open it.
2. Allow installs from this source if Android asks.

If the app says that Android System WebView is too old, update it from the Play Store.

## Features

**Drawing**
- Full, slanted, curved, concave, and dot blocks, with a different shape for each corner if you want
- Split blocks: up to four shapes inside one cell
- Cut out: use a shape to cut a hole instead of filling
- Gaps between strokes, straight, diagonal, or cut freely at any angle
- Canvas up to 1,024 cells (for example 32 × 32), square or rectangular

**Vectors**
- Free lines with thickness set as a percentage of a cell
- A pen with two handles per point
- Convert blocks to lines, then move, scale, rotate, or skew them
- Points snap to the grid by default, and can be freed when you need it

**Fonts and files**
- Export to SVG, PDF, ZIP, or `.blok`. SVG and PDF files made by the app can be imported again as editable drawings
- Import SVG from other programs, converted approximately into blocks
- Live font preview with pair-by-pair spacing corrections, and buttons to insert letters your keyboard doesn't have
- `.otf` export in four spacing styles, together in one ZIP: Regular, Tight, Optical, and Optical Grid
- Ready for Latin, Sundanese, Javanese, Balinese, Lampung, Arabic, and Thai

**Documents**
- Tracing guides behind the canvas, plus your own guide lines
- Rename, change script, or delete from the pencil icon. Deleted documents can be restored
- Interface in English and Indonesian

> [!NOTE]
> - **Lampung is not in Unicode yet.** Its fonts use private codes, so Lampung text is only readable with a font made in this app. There is no tracing guide for it either.
> - Tarya Awa and empty documents don't have font preview or `.otf` export. They can be exported as SVG or PDF and assembled in a font editor.

## Updates

### 1.3 · 2 January 2027 · latest
- **New letter lists:** Javanese, Balinese, Lampung, and Thai.
- **Font preview and `.otf` export for Sundanese, Javanese, Balinese, Lampung, Arabic, and Thai**, with all four styles in one ZIP. Marks, conjuncts, and joined Arabic letters are handled for you.
- **Insert letters:** buttons in the preview for typing without a special keyboard.
- Built-in tracing guides for Javanese, Balinese, Sundanese, and Thai.

### Linux · 1 January 2027
- **First packages for Linux:** Debian and Ubuntu, Arch, Fedora and openSUSE, plus a portable version. Same features as 1.2.

### 1.2 · 31 December 2026
- **Change a document's script**, for example from Latin to Sundanese. No drawing is lost: letters without a match move to their own group.
- **Delete documents and restore them later.** On Android this replaces permanent deletion.
- Name, script, and delete now share one window behind the pencil icon.

### 1.1 · 31 December 2026
- New layout for desktop and phone screens
- Pen with two handles per point
- Free cuts, lines measured in percent, and points that can leave the grid
- Rename documents inside the app

### 1.0 · 30–31 December 2026
- First release for Windows, then for Android
- Block editor, split blocks, gaps, cut out, transform, tracing guides, import and export, and font families for Latin

Version numbers follow the Android app. The Windows ZIP and the Linux packages in this folder have the same features as 1.3.

## Updating without losing your drawings

- **Android:** install the new APK over the old one. **Don't uninstall first**, because that deletes your documents.
- **Windows:** extract the new ZIP into a new folder, then copy `blok-aksara\dokumen` from the old version into the new one.
- **Linux, installed package:** install the new package over the old one. Your drawings are in `~/.local/share/blok-aksara/dokumen` and stay there, even if you remove the app.
- **Linux, portable version:** extract the new archive into a new folder, then copy `blok-aksara/dokumen` from the old version into the new one.

To move drawings between a PC and a phone, choose **Export → Blok (.blok)** and open the file with **Import** on the other device.

## Questions

**What kind of fonts can I make?** Blocky display fonts, pixel-style fonts, modular and geometric lettering, logos, and alphabets for constructed languages or fictional worlds.

**Can I make a Javanese, Balinese, Sundanese, or Arabic font?** Yes. Draw the letters, open **Font preview**, then choose **Download font family (ZIP)**. You get four installable `.otf` files. Thai and Lampung work the same way.

**Is this related to Unicode blocks or lists of Indonesian scripts?** No. *Blok* means block and *aksara* means script or letters in Indonesian. Here it is the name of a font creator app.

## Credits

Made by **@bethapup**. The interface uses the [Archivo](https://github.com/Omnibus-Type/Archivo) typeface, and the tracing guides use [Noto Sans](https://github.com/notofonts) Javanese, Balinese, Sundanese, and Thai (all SIL Open Font License). The Windows and Linux versions include [Node.js](https://nodejs.org), and the portable Linux version also includes libatomic from Debian. Their licenses are in the `blok-aksara/licenses` folder of each download (`/opt/blok-aksara/blok-aksara/licenses` once installed on Linux).
