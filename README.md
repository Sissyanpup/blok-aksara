**English** · [Bahasa Indonesia](README.id.md)

![Blok Aksara: make a font, block by block](images/banner-en.png)

# Blok Aksara: Blocky Font Maker

**Blok Aksara is an offline font maker for Windows and Android.** Draw blocky, pixel-style, or modular letters on a grid, refine them with a vector pen, and export them as SVG or as an OTF font. It works for Latin, Sundanese, Arabic, and scripts you invent yourself.

<a href="BlokAksara-Windows.zip?raw=true"><img src="images/download-windows-en.png" width="300" alt="Download for Windows"></a> <a href="BlokAksara-Android.apk?raw=true"><img src="images/download-android-en.png" width="300" alt="Download for Android"></a>

> [!IMPORTANT]
> **What makes it different**
> - **Blocks and vectors on one canvas.** Build the letter from blocks, then smooth it with free lines, a two-handle pen, and free cuts.
> - **No account, no internet.** Your drawings stay on your own device.
> - **Not just Latin.** Letter lists for Sundanese, Arabic, and Tarya Awa are included, or start empty with a script you made up.
> - **SVG export for every script**, and four `.otf` fonts from one set of Latin drawings.

| Windows | Android |
|---|---|
| <img src="images/windows-en.png" width="560" alt="Blok Aksara on Windows, drawing the letter ga"> | <img src="images/android-en.png" width="200" alt="Blok Aksara on Android, drawing the letter da"> |

## Install

### Windows 10 and 11 (64-bit)

1. [Download the ZIP](BlokAksara-Windows.zip?raw=true), right-click it, and choose **Extract All**.
2. Open the `BlokAksara` folder and double-click **Open Blok Aksara.bat**. Your browser opens by itself.
3. Keep the black window open while you work. Close it to stop the app.

There is nothing else to install. If you see "Windows protected your PC", click **More info**, then **Run anyway**. It appears because the app has no digital signature.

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
- Live font preview for Latin documents, with pair-by-pair spacing corrections
- `.otf` export in four spacing styles: Regular, Tight, Optical, and Optical Grid

**Documents**
- Tracing guides behind the canvas, plus your own guide lines
- Rename, change script, or delete from the pencil icon. Deleted documents can be restored
- Interface in English and Indonesian

> [!NOTE]
> Font preview and `.otf` export work for **Latin documents only** for now. Other scripts can be exported as SVG or PDF and assembled in a font editor.

## Updates

### 1.2 · 31 December 2026 · latest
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

Version numbers follow the Android app. The Windows ZIP in this folder has the same features as 1.2.

## Updating without losing your drawings

- **Android:** install the new APK over the old one. **Don't uninstall first**, because that deletes your documents.
- **Windows:** extract the new ZIP into a new folder, then copy `blok-aksara\dokumen` from the old version into the new one.

To move drawings between a PC and a phone, choose **Export → Blok (.blok)** and open the file with **Import** on the other device.

## Questions

**What kind of fonts can I make?** Blocky display fonts, pixel-style fonts, modular and geometric lettering, logos, and alphabets for constructed languages or fictional worlds.

**Can I make a Sundanese or Arabic font?** You can draw every letter, with the letter list ready, and export SVG. Turning those into an installable font needs a separate font editor for now. Latin letters export straight to OTF.

**Is this related to Unicode blocks or lists of Indonesian scripts?** No. *Blok* means block and *aksara* means script or letters in Indonesian. Here it is the name of a font creator app.

## Credits

Made by **@bethapup**. The interface uses the [Archivo](https://github.com/Omnibus-Type/Archivo) typeface (SIL Open Font License). The Windows version includes [Node.js](https://nodejs.org). Their licenses are in `blok-aksara\licenses` inside the ZIP.
