# Darkroom 9 · Version history

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)**

[English](https://yifanzhang828.github.io/Darkroom-9/#versions) · [简体中文](https://yifanzhang828.github.io/Darkroom-9/zh-CN.html#versions) · [繁體中文](https://yifanzhang828.github.io/Darkroom-9/zh-TW.html#versions) · [日本語](https://yifanzhang828.github.io/Darkroom-9/ja.html#versions) · [Deutsch](https://yifanzhang828.github.io/Darkroom-9/de.html#versions) · [Français](https://yifanzhang828.github.io/Darkroom-9/fr.html#versions) · [Italiano](https://yifanzhang828.github.io/Darkroom-9/it.html#versions) · [Español](https://yifanzhang828.github.io/Darkroom-9/es.html#versions) · [Русский](https://yifanzhang828.github.io/Darkroom-9/ru.html#versions) · [한국어](https://yifanzhang828.github.io/Darkroom-9/ko.html#versions) · [Português (Brasil)](https://yifanzhang828.github.io/Darkroom-9/pt-BR.html#versions)

## [v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Softer film tones · v3.42 → v3.43

Shadows retain more texture, midtone contrast is gentler and highlights roll off more gradually. Strong colours are more restrained. Each film keeps its own palette. All 60 looks change in both film simulation and film camera modes. HDF uses fewer calculations. DNG raw pixels are unchanged.

**Tested on a Leica M9 by Y.Zhang**

Automatic HDR headroom now follows the new film curves. The date imprint and controls are unchanged.

自动 HDR 高光余量随新曲线重新调整。日期后背效果和操作保持不变。

M9-3_430.UPD

v3.43 · 胶片影调更柔和

暗部保留更多纹理，中间调反差降低，亮部过渡更自然。鲜艳颜色适当收敛，保留每款胶片的色彩特点。 胶片模拟和胶片机模式的 60 款胶片全部重调。HDF 高光柔化减少了计算量，DNG 原始像素不变。

**Y.Zhang 已在徕卡 M9 上实机测试通过**

## [v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Date imprint

The date imprint now uses the glow of Lite V1.10. Long timestamps retain the orange band fix. In Date back, choose '26 12 27 at the end of the format list for a larger two-digit year, month and day without time or zone. All 15 earlier formats remain available.

**Tested in the M9 simulator**

M9-3_420.UPD

v3.42 · 日期后背

日期数字的光晕恢复为 Lite V1.10 的效果，保留长日期橙色横条修复。 在日期后背的格式列表末尾选择 '26 12 27，以大号数字显示两位年份、月份和日期，不印时间和时区。原有 15 种格式全部保留。

**M9 模拟器验证通过**

## [v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.41) · Date imprint

In Date back, choose '26 12 27 at the end of the format list for a larger two-digit year, month and day without time or zone. All 15 earlier formats remain available. A narrower glow leaves more detail between the digits. The fix also removes the orange band that could appear behind long dates.

**Tested on a Leica M9**

M9-3_410.UPD

v3.41 · 日期后背

在日期后背的格式列表末尾选择 '26 12 27，以大号数字显示两位年份、月份和日期，不印时间和时区。原有 15 种格式全部保留。 收窄数字周围的光晕，保留笔画间的背景细节，修复长日期背后可能出现的橙色横条。

**徕卡 M9 实机测试通过**

## [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40)

### v3.40 · Three shooting modes

The power switch selects the camera mode. Release the shutter button and wait for the card light to go out before switching.

- **S  /  Darkroom 9** — Return to S to resume your unfinished roll at the same frame. In film simulation and film camera modes, manual white balance shift now works with all four settings, including fixed film WB.
- **C  /  M9** — The menu uses Leica 1.216 styling and playback works normally. Both M9 modes bypass film effects, extra WB shift and roll limits. Neither advances your roll.
- **Timer  /  M9-D** — Automatic review and playback are off. PLAY briefly shows “M9-D PLAY OFF”, then returns to INFO. Switch to C to review photos.
- **MENU  /  Drive mode** — Choose single, continuous or a 2 s or 12 s timer in MENU. In S, open Shooting. In both M9 modes, use row 4. All three share the setting. A cold start selects single.

All modes run within Darkroom 9. Switching modes does not reinstall Leica firmware.

Y.Zhang tested v3.40 on an original colour Leica M9. All checks passed. Update prompt 3.400, installed version 3.40.

## [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32) · 1 January 2027

### For Leica M9, M9-P and M-E (Typ 220)

All three models use the same firmware file. The v3.32 documentation now covers all three models. The signed `M9-3_320.UPD` is unchanged. If you already have v3.32 installed, you can keep it.

An M9-P owner confirmed the v3.30 update. An M-E (Typ 220) owner confirmed installation and use. M Monochrom and M-E (Typ 240) are unsupported.

### Film simulation during playback

- With a film selected, zooming in could show the unprocessed image until you zoomed out again. The camera now uses the processed preview for that frame. With Kodak Tri-X 400, for example, the picture stays black and white as you move around it.
- While the card light is on, the smaller preview may look soft at high magnification. For fine detail, wait for the light to go out, switch to another photo and reopen the saved JPEG.
- This fix applies to JPEG and DNG + JPEG playback across all 60 films. DNG-only playback and photos taken with film simulation off use the camera’s usual display. The saved files and film recipes are unchanged.

### Installation

Y.Zhang tested v3.32 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file.

Install `M9-3_320.UPD` from the [firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-Firmware.zip). Check it on your computer and again on the SD card using `Start.html`. The updater shows 3.320. After restarting, the firmware menu and photo metadata show 3.32. If your installed M9-3_320.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

[All 22 illustrated guides](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-Manuals.zip) · [SHA-256 checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-SHA256SUMS.txt) · [Leica 1.216](https://leica-camera.com/sites/default/files/m9-1_216.upd)

## [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31) · 31 December 2026

Y.Zhang tested v3.31 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater displays 3.311. The firmware menu shows 3.31. Both identify v3.31. After restarting, check that Lens EXIF appears under Shooting.

### Lens EXIF in JPEG and DNG

- A recognised six-bit lens code or a valid lens selected in the Leica menu takes priority. A saved custom lens no longer replaces the camera’s identification automatically. Uncoded and unrecognised lenses keep their saved profile and preference.
- To override the current lens, open **MENU → Shooting → Lens EXIF → Write EXIF**, switch it on and press **SET**. MENU cancels. A red mark beside the focal length on INFO indicates the custom entry. This is a focal length in mm.
- Restarting the camera, detecting removal or seeing a different lens ID resets the override. If two lenses have the same code and the camera misses the removal, check the setting.
- Each exposure retains its lens details while the files are queued. The JPEG and DNG of a pair use the same entry. Exposure, optical corrections and Leica MakerNotes are unchanged. The editor now reports a failed save in the selected language.

### SET, favourites and white balance

- Left and Right wrap within a row, Up and Down stay in the column and the dial cycles through all nine fields.
- Open **Favorites → All films**, or press Right on Off. The list follows the active film and category. MENU goes back one screen. Confirm a single film to return to SET.
- Moving an existing favourite swaps the two slots. All four slots remain available.
- Selecting the current film again keeps your WB. A different film or a new roll starts in F-AWB. The WB heading displays the applied mode. Long film names have more room beside the remaining frame count.

### Saving files

- Compressed DNG uses a more efficient sample conversion. Uncompressed DNG skips that conversion. Both paths use the revised card-write routine.
- JPEG grain, filtering and CineStill 800T halation take fewer processing steps. The film recipes, available settings, image resolution, buffer size, SD clock and write completion checks are unchanged. Burst cadence and time to clear the buffer depend on the card and shooting mode.
- All 60 films, four WB modes, 11 menu languages, virtual rolls, HDR, HDF, date imprint and aspect ratios remain available.

### Installation and recovery

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. An M-E (Typ 220) owner reported successfully installing and using Darkroom 9. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported.

Use [the matching firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-Firmware.zip), [checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-SHA256SUMS.txt) and [illustrated guides](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-Manuals.zip). The update file is `M9-3_311.UPD`. If the file already installed has SHA-256 `bd414216d4a8e3ecd470574b0a72c9352ec22b066b02885ee17b870ab7fab109`, no further installation is needed.

Finish the roll and turn film off. Set Leica lens detection to Off. In Lens EXIF turn off writing, clear the brand, aperture and all four characters, set 50 mm and press SET. Select English and shut down normally. Use [Leica’s original 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd) and verify it before installing. Recovery requires a camera that can still start and read an update card. Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup.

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

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. See the [current compatibility table](README.md#compatibility) for the M-E (Typ 220) owner report. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported.

Before restoring, finish the roll and turn film off. Disable Write EXIF, clear brand, aperture and all four characters, set 50 mm, press SET, select English and shut down normally. Use only [Leica’s official M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) to return to 1.216. Read [Leica’s shared 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf). Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup.

[Recommended firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip) · [All 22 manuals](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

## [Darkroom 9 v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22)

T-AUTO uses camera AWB in likely daylight for nine tungsten films, including 800T and 5219. At night it keeps 3200 K. Set the camera clock to local time.

## [Darkroom 9 v3.21](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21)

Menus and descriptions for all 60 films now follow the camera language. Film names retain their original spelling.

## [Darkroom 9 v3.2](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2)

First public release for the Leica M9. Includes 60 film simulations, virtual rolls of 24 or 36 frames and in-camera HDR JPEG.
