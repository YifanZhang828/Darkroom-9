# Darkroom 9 — Leica M9 Custom Firmware

**60 Film Simulations · Film Camera Mode · HDR JPEG · Kodak CCD**  
Developed by Y.Zhang

**English** · [简体中文](README.zh-CN.md) · [繁體中文](Languages/README.zh-TW.md) · [日本語](Languages/README.ja.md) · [Deutsch](Languages/README.de.md) · [Français](Languages/README.fr.md) · [Italiano](Languages/README.it.md) · [Español](Languages/README.es.md) · [Русский](Languages/README.ru.md) · [한국어](Languages/README.ko.md) · [Português (Brasil)](Languages/README.pt-BR.md)

**The best and most comprehensive third-party firmware for the Leica M9.**

Darkroom 9 is a free custom firmware for the Leica M9, featuring 60 individually tuned film simulations, virtual film rolls, HDR JPEG, a vintage date back and completely redesigned menus. All image processing takes place directly in the camera.

**Free for personal, non-commercial use.**

## [↓ Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

For a camera, use the latest stable firmware and the manual that matches its version. · [Project website](https://yifanzhang828.github.io/Darkroom-9/)

**[↓ Download Firmware v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [Integrity checks](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [All manuals (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

v3.30 adds manual lens EXIF, four white balance modes for all 60 films, and menus in Korean and Brazilian Portuguese. The camera now offers 11 languages.

**Y.Zhang tested v3.30 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file.**

The updater displays 3.300. The firmware menu shows 3.3. Both identify v3.30. After restarting, check that Lens EXIF appears under Shooting.

### [User Manuals · 11 Languages](#manuals)　·　[Version history](#version-history)

## What’s new in v3.30

Select a film or load a roll to start with Film AWB (F-AWB). Press SET and open WB at the top right to change modes. With film off, the M9 returns to its own white balance setting, normally AWB.

### Manual lens registration

`MENU > Shooting > Lens EXIF`

Save one lens with its brand, focal length, maximum aperture and up to four characters (A–Z, 0–9 or spaces). The camera writes these details to JPEG and DNG. Writing is off by default.

Turn on Write EXIF. Use Up and Down to select a field or character, then Left, Right or the dial to edit. SET saves the whole entry. MENU cancels. Switching writing off keeps the saved lens.

<p>
<img width="300" alt="Main menu" src="docs/menu-en-root.png">
<img width="300" alt="Kodak Portra 400" src="docs/menu-en-portra.png"><br>
<img width="300" alt="SET with CineStill 800T" src="docs/menu-en-wb-roll-grid.png">
<img width="300" alt="White balance modes" src="docs/menu-en-wb-shot.png"><br>
<img width="300" alt="Lens EXIF in the Shooting menu" src="docs/menu-en-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 with an editable code" src="docs/menu-en-lens-code.png">
</p>

Quick fill offers six editable CONTAX G presets at 16, 21, 28, 35, 45 and 90 mm. Choose the 45 mm preset and press SET to record CONTAX G 45mm f/2.

Manual values take priority in standard EXIF even with a coded lens. They leave Leica MakerNotes, lens correction and shooting aperture unchanged. Switch writing off or update the entry when you change lenses.

Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded.

**INFO · Meter / EV**  
In M, Meter shows the exposure difference from −2 to +2 EV. Left means underexposure, centre matches the meter, right means overexposure. A dash pair means no valid reading. In A the scale shows exposure compensation.

v3.30 · [Installation and use (PDF)](Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) · [Feature comparison (PDF)](Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf)

## v3.30 · 60 film simulations, straight out of the Leica M9

The soft skin tones of Portra 400. The deep blacks and coarse grain of Tri-X 400. The unmistakable red halo of CineStill 800T. Darkroom 9 brings all three to the M9’s JPEGs, right out of the camera.

**Each film has its own recipe.** Colour, contrast, white balance and HDR gain are tuned for each of the 60 profiles, from the colour in the shadows to the way highlights roll off. Grain size and intensity are calibrated separately.

For the original 3200 K look under streetlights, choose Fixed film WB with CineStill 800T or Kodak VISION3 500T 5219. The red halo in 800T contrasts with the sharper edges in 5219. Film AWB adapts to the light instead.

**Film roll mode.** Load 24 or 36 exposures. One recipe stays with the whole roll, with JPEG capture and no playback until the roll ends. Switch to 21:9 for a panorama mid-roll. After the last frame, the M9 unloads the roll automatically and you can see the full set.

**Vintage date back.** Stamp the date and optional time in 15 formats with a choice of 25 city labels. Switch it on or off for any shot, even mid-roll. Changing the label leaves the clock alone.

**Redesigned menus.** Menu navigation has been redesigned from the ground up to make the M9 easier to use.

## Features

- **60 film simulations** — Colour negatives, slide films, cinema stocks and black-and-white classics.
- **Film roll mode** — Shoot 24 or 36 exposures before reviewing your photographs.
- **Film-specific rendering** — Individual colour profiles, contrast, grain, white balance and HDR settings.
- **Film favourites** — Keep four of your favourite films within easy reach.
- **HDR JPEG** — Extended highlight range on compatible displays, processed entirely in camera.
- **Optical effects** — Highlight diffusion, vignetting and film-specific halation.
- **CineStill 800T** — Characteristic red halation around bright light sources.
- **Kodak CCD** — Original colour and dedicated monochrome modes.
- **Film development** — Digital pull and push processing from −1 to +2.
- **Black-and-white filters** — Explore the tonal effects of traditional photographic colour filters.
- **Five aspect ratios** — 3:2, 4:3, 1:1, 16:9 and 21:9 panoramic photography.
- **Vintage date back** — Customisable date formats, time and time zone labels.
- **Redesigned controls** — Quick settings and shooting information at a glance.
- **Film identification** — See which film simulation was used when reviewing your photographs.

## Compatibility

Y.Zhang tested v3.30 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file.

| Camera | Compatibility with v3.30 | Tested on camera |
|---|---|---|
| Leica M9 (original colour model) | Supported | Yes, including direct upgrade and restoration |
| Leica M9-P | Compatible in theory | One user reported a successful update (version unspecified) |
| Leica M-E (Typ 220) | Compatible in theory | No |
| Leica M Monochrom | Not supported | — |

An M9-P owner reported a successful Darkroom 9 update without specifying the version. Full v3.30 functionality and restoration to Leica 1.216 remain unverified on the M9-P. We have no hardware test reports for the M-E (Typ 220).

The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. We expect v3.30 to work fully on both and to allow a return to 1.216. The shared platform passed upgrade, startup and restoration in the simulator. Y.Zhang owns neither model and has not tested either body in person. Installation and recovery on both models carry risk. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported.

[Leica’s 1.216 release notes (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

## Installation

1. Download the [firmware package](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip).
2. Extract the ZIP file.
3. Read the installation guide in your preferred language below.
4. Fully charge your camera battery before updating.

The installation guide also explains how to restore the original Leica firmware.

Use the trusted Start.html to verify M9-3_300.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely.

### Return to Leica 1.216

Before restoring, finish the roll and turn film off. Disable Write EXIF, clear brand, aperture and all four characters, set 50 mm, press SET, select English and shut down normally.

[Official Leica 1.216 file · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installation and use (PDF · 12)](Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf)

**Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup.**

<details>
<summary>Integrity checks · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Manuals

### v3.30 · Manuals in 11 languages

For a camera, use the latest stable firmware and the manual that matches its version.

| Language | Installation & Use | Feature Comparison |
|---|---|---|
| English | [Download PDF](Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [Download PDF](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [Download PDF](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [Download PDF](Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [Download PDF](Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [Download PDF](Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [Download PDF](Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| Deutsch | [Download PDF](Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Download PDF](Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| Français | [Download PDF](Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Download PDF](Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| Italiano | [Download PDF](Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Download PDF](Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Español | [Download PDF](Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Download PDF](Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| Русский | [Download PDF](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Download PDF](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ Download all 22 manuals · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## Version history

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Manual lens registration** · Save one lens with its brand, focal length, maximum aperture and up to four characters (A–Z, 0–9 or spaces). The camera writes these details to JPEG and DNG. Writing is off by default. Quick fill offers six editable CONTAX G presets at 16, 21, 28, 35, 45 and 90 mm. Choose the 45 mm preset and press SET to record CONTAX G 45mm f/2.

All 60 films now offer four white balance modes. Change films or load a new roll to start in F-AWB. Press SET and open WB at the top right. Leaving the roll restores the previous setting.

- **Film AWB** — Replaces the clock, ISO and shutter rules of v3.22 T-AUTO with the M9’s reading for each shot. This limits the blue cast of 800T and 5219 in cool daylight and keeps more of their original tint under warm lamps.
- **Native AWB** — Uses the M9’s AWB while retaining the film’s colour, contrast and grain.
- **Ambience AWB** — Keeps more of the colour of sunset or indoor lighting.
- **Fixed film WB** — Locks nine tungsten films to 3200 K and the other 51 to D55. In daylight, 3200 K can give a strong blue cast.

With film off, the camera uses its original setting, normally AWB. F-AWB and A-AWB blend colour for JPEGs and previews. Fixed film WB also changes the as-shot white balance recorded in DNG metadata.

Added Korean and Brazilian Portuguese to the menus and all 60 film descriptions. The site, READMEs and 22 illustrated manuals now cover 11 languages.

Y.Zhang tested v3.30 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · T-AUTO uses camera AWB in likely daylight for nine tungsten films, including 800T and 5219. At night it keeps 3200 K. Set the camera clock to local time.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Menus and descriptions for all 60 films now follow the camera language. Film names retain their original spelling.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · First public release for the Leica M9. Includes 60 film simulations, virtual rolls of 24 or 36 frames and in-camera HDR JPEG.

## Updates and feedback

Darkroom 9 is in active development. Updates come out as they’re ready. Have a film stock in mind or an idea that would make shooting easier? Share it anytime on [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

## Acknowledgements

Special thanks to [LiJianle](https://github.com/LiJianle) for Leica M9 Pro Max v1.3, which laid the foundation for Darkroom 9.

[Full credits and acknowledgements](Legal/CREDITS.md)

## Disclaimer · v3.30

I have extensively tested Darkroom 9 on my own Leica M9, including restoring the original Leica firmware. It has worked reliably on my camera, but I cannot guarantee the same experience on every M9.

Installation is at your own risk. To the extent permitted by law, I accept no responsibility for damage or data loss resulting from installation or use.

Darkroom 9 is an independent project and is not affiliated with or endorsed by Leica Camera AG.

---

**Darkroom 9 by Y.Zhang**

Free for personal, non-commercial use.

[Terms of Use](Legal/TERMS.md) · [Licence](LICENSE) · [Credits](Legal/CREDITS.md) · [All Releases](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
