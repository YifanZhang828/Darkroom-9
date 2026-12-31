# Darkroom 9 · Version history

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)**

[English](https://yifanzhang828.github.io/Darkroom-9/#versions) · [简体中文](https://yifanzhang828.github.io/Darkroom-9/zh-CN.html#versions) · [繁體中文](https://yifanzhang828.github.io/Darkroom-9/zh-TW.html#versions) · [日本語](https://yifanzhang828.github.io/Darkroom-9/ja.html#versions) · [Deutsch](https://yifanzhang828.github.io/Darkroom-9/de.html#versions) · [Français](https://yifanzhang828.github.io/Darkroom-9/fr.html#versions) · [Italiano](https://yifanzhang828.github.io/Darkroom-9/it.html#versions) · [Español](https://yifanzhang828.github.io/Darkroom-9/es.html#versions) · [Русский](https://yifanzhang828.github.io/Darkroom-9/ru.html#versions) · [한국어](https://yifanzhang828.github.io/Darkroom-9/ko.html#versions) · [Português (Brasil)](https://yifanzhang828.github.io/Darkroom-9/pt-BR.html#versions)

## [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30) · 31 December 2026

Y.Zhang tested v3.30 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater displays 3.300. The firmware menu shows 3.3. Both identify v3.30. After restarting, check that Lens EXIF appears under Shooting.

### Manual lens EXIF for JPEG and DNG

MENU → Shooting → Lens EXIF. Save one lens with its brand, focal length, maximum aperture and up to four characters (A–Z, 0–9 or spaces). The camera writes these details to JPEG and DNG. Writing is off by default. Turn on Write EXIF. Use Up and Down to select a field or character, then Left, Right or the dial to edit. SET saves the whole entry. MENU cancels. Switching writing off keeps the saved lens.

Quick fill offers six editable CONTAX G presets at 16, 21, 28, 35, 45 and 90 mm. Choose the 45 mm preset and press SET to record CONTAX G 45mm f/2. Quick fill changes the editor only. Turn on Write EXIF separately. Manual values take priority in standard EXIF even with a coded lens. They leave Leica MakerNotes, lens correction and shooting aperture unchanged. Switch writing off or update the entry when you change lenses. A red marker on INFO identifies an active entry. Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded.

### White balance and languages

All 60 films now offer four white balance modes. Change films or load a new roll to start in F-AWB. Press SET and open WB at the top right. Leaving the roll restores the previous setting.

- **Film AWB** — Replaces the clock, ISO and shutter rules of v3.22 T-AUTO with the M9’s reading for each shot. This limits the blue cast of 800T and 5219 in cool daylight and keeps more of their original tint under warm lamps.
- **Native AWB** — Uses the M9’s AWB while retaining the film’s colour, contrast and grain.
- **Ambience AWB** — Keeps more of the colour of sunset or indoor lighting.
- **Fixed film WB** — Locks nine tungsten films to 3200 K and the other 51 to D55. In daylight, 3200 K can give a strong blue cast.

With film off, the camera uses its original setting, normally AWB. F-AWB and A-AWB blend colour for JPEGs and previews. Fixed film WB also changes the as-shot white balance recorded in DNG metadata.

Added Korean and Brazilian Portuguese to the menus and all 60 film descriptions. The site, READMEs and 22 illustrated manuals now cover 11 languages.

### Camera compatibility and recovery

An M9-P owner reported a successful Darkroom 9 update without specifying the version. Full v3.30 functionality and restoration to Leica 1.216 remain unverified on the M9-P. We have no hardware test reports for the M-E (Typ 220).

The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. We expect v3.30 to work fully on both and to allow a return to 1.216. The shared platform passed upgrade, startup and restoration in the simulator. Y.Zhang owns neither model and has not tested either body in person. Installation and recovery on both models carry risk. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported.

Before restoring, finish the roll and turn film off. Disable Write EXIF, clear brand, aperture and all four characters, set 50 mm, press SET, select English and shut down normally. Use only [Leica’s official M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) to return to 1.216. Read [Leica’s shared 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf). Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup.

[Recommended firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip) · [All 22 manuals](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

## [Darkroom 9 v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22)

T-AUTO uses camera AWB in likely daylight for nine tungsten films, including 800T and 5219. At night it keeps 3200 K. Set the camera clock to local time.

## [Darkroom 9 v3.21](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21)

Menus and descriptions for all 60 films now follow the camera language. Film names retain their original spelling.

## [Darkroom 9 v3.2](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2)

First public release for the Leica M9. Includes 60 film simulations, virtual rolls of 24 or 36 frames and in-camera HDR JPEG.
