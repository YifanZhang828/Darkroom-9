# Darkroom 9 — Leica M9 Custom Firmware

**60 Film Simulations · Film Camera Mode · HDR JPEG · Kodak CCD**  
Developed by Y.Zhang

**English** · [简体中文](README.zh-CN.md) · [繁體中文](Languages/README.zh-TW.md) · [日本語](Languages/README.ja.md) · [Deutsch](Languages/README.de.md) · [Français](Languages/README.fr.md) · [Italiano](Languages/README.it.md) · [Español](Languages/README.es.md) · [Русский](Languages/README.ru.md) · [한국어](Languages/README.ko.md) · [Português (Brasil)](Languages/README.pt-BR.md)

**The best and most comprehensive third-party firmware for the Leica M9.**

Darkroom 9 is a free custom firmware for the Leica M9, featuring 60 individually tuned film simulations, virtual film rolls, HDR JPEG, a vintage date back and completely redesigned menus. All image processing takes place directly in the camera.

**Free for personal, non-commercial use.**

## [↓ Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

For a camera, use the latest stable firmware and the manual that matches its version.

**[↓ Download Firmware v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

T-AUTO uses camera AWB in likely daylight for nine tungsten films, including 800T and 5219. At night it keeps 3200 K. Set the camera clock to local time.

On my original colour Leica M9, I installed Darkroom 9 v3.22 directly from Leica firmware 1.216 and then restored 1.216. Both updates completed without issues. I found no new bugs during these tests.

Menus and descriptions for all 60 films now follow the camera language. Film names retain their original spelling.

### [User Manuals · 11 Languages](#manuals)　·　[Version history](#version-history)

## What’s new in v3.3

The v3.3 simulator build adds Korean and Brazilian Portuguese, bringing the menu to 11 languages. A new film or roll starts with Film AWB. Open SET and select WB at the top right to choose Film AWB, Native AWB, Ambience AWB or Fixed film WB. With film off, the M9 returns to its own white balance setting, normally AWB.

**These screens and manuals are for the v3.3 simulator build. It has not been tested on a physical camera.**

<p>
<img width="300" alt="Main menu" src="docs/menu-en-root.png">
<img width="300" alt="Kodak Portra 400" src="docs/menu-en-portra.png"><br>
<img width="300" alt="SET with CineStill 800T" src="docs/menu-en-wb-roll-grid.png">
<img width="300" alt="White balance modes" src="docs/menu-en-wb-shot.png">
</p>

v3.3 · [Installation and use (PDF)](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) · [Feature comparison (PDF)](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) · [Download all 22 manuals (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

## v3.22 · 60 film simulations, straight out of the Leica M9

The soft skin tones of Portra 400. The deep blacks and coarse grain of Tri-X 400. The unmistakable red halo of CineStill 800T. Darkroom 9 brings all three to the M9’s JPEGs, right out of the camera.

**Each film has its own recipe.** Colour, contrast, white balance and HDR gain are tuned for each of the 60 profiles, from the colour in the shadows to the way highlights roll off. Grain size and intensity are calibrated separately.

**One streetlight, two very different negatives.** CineStill 800T and Kodak VISION3 500T both retain 3200 K at night. With 800T, a red halo spills beyond the lamp. VISION3 keeps the outline crisp. Their HDR gains differ too, at +1.5 EV and +1.0 EV respectively.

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

Designed for the **original Leica M9 (colour)** running official firmware 1.216.

| Camera | Compatibility with v3.22 | Tested on camera |
|---|---|---|
| Leica M9 (original colour model) | Supported | Yes, including direct upgrade and restoration |
| Leica M9-P | Compatible in theory | No |
| Leica M-E (Typ 220) | Compatible in theory | No |
| Leica M Monochrom | Not supported | — |

The M9-P and M-E (Typ 220) use the same Leica 1.216 firmware file as the original colour M9, so Darkroom 9 v3.22 may work on both without modification. **Neither model has been tested on hardware.** Installation, shooting and restoration to 1.216 remain unverified on both. Only the original colour M9 is currently supported. This assessment excludes the M-E (Typ 240).

## Installation

1. Download the [firmware package](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip).
2. Extract the ZIP file.
3. Read the installation guide in your preferred language below.
4. Fully charge your camera battery before updating.

The installation guide also explains how to restore the original Leica firmware.

## Manuals

### v3.3 · Manuals in 11 languages

These screens and manuals are for the v3.3 simulator build. It has not been tested on a physical camera.

| Language | Installation & Use | Feature Comparison |
|---|---|---|
| English | [Download PDF](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Download PDF](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 简体中文 | [Download PDF](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [Download PDF](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [Download PDF](Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [Download PDF](Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [Download PDF](Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [Download PDF](Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| Deutsch | [Download PDF](Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Download PDF](Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Français | [Download PDF](Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Download PDF](Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| Italiano | [Download PDF](Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Download PDF](Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Download PDF](Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Download PDF](Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Download PDF](Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Download PDF](Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ Download all 22 manuals (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · Current release

Choose your language below. If you are new to Darkroom 9, start with the feature comparison to discover what has changed since Leica firmware 1.216.

| Language | Installation & Use | Feature Comparison |
|---|---|---|
| English | [Download PDF](Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Download PDF](Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 简体中文 | [Download PDF](Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [Download PDF](Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [Download PDF](Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [Download PDF](Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [Download PDF](Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [Download PDF](Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| Deutsch | [Download PDF](Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Download PDF](Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Français | [Download PDF](Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Download PDF](Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| Italiano | [Download PDF](Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Download PDF](Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Download PDF](Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Download PDF](Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Download PDF](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Download PDF](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · ↓ Download all 22 manuals in one ZIP](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## Version history

### Darkroom 9 v3.3 · Simulator preview · No camera test yet

All 60 films now offer four white balance modes. Change films or load a new roll to start in F-AWB. Press SET and open WB at the top right. Leaving the roll restores the previous setting.

- **Film AWB** — Replaces the clock, ISO and shutter rules of v3.22 T-AUTO with the M9’s reading for each shot. This limits the blue cast of 800T and 5219 in cool daylight and keeps more of their original tint under warm lamps.
- **Native AWB** — Uses the M9’s AWB while retaining the film’s colour, contrast and grain.
- **Ambience AWB** — Keeps more of the colour of sunset or indoor lighting.
- **Fixed film WB** — Locks nine tungsten films to 3200 K and the other 51 to D55. In daylight, 3200 K can give a strong blue cast.

With film off, the camera uses its original setting, normally AWB. F-AWB and A-AWB blend colour for JPEGs and previews. Fixed film WB also changes the as-shot white balance recorded in DNG metadata.

Added Korean and Brazilian Portuguese to the menus and all 60 film descriptions. The site, READMEs and 22 illustrated manuals now cover 11 languages.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · T-AUTO uses camera AWB in likely daylight for nine tungsten films, including 800T and 5219. At night it keeps 3200 K. Set the camera clock to local time.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Menus and descriptions for all 60 films now follow the camera language. Film names retain their original spelling.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · First public release for the Leica M9. Includes 60 film simulations, virtual rolls of 24 or 36 frames and in-camera HDR JPEG.

## Updates and feedback

Darkroom 9 is in active development. Updates come out as they’re ready. Have a film stock in mind or an idea that would make shooting easier? Share it anytime on [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

## Acknowledgements

Special thanks to [LiJianle](https://github.com/LiJianle) for Leica M9 Pro Max v1.3, which laid the foundation for Darkroom 9.


[Full credits and acknowledgements](Legal/CREDITS.md)

## Disclaimer · v3.22

I have extensively tested Darkroom 9 on my own Leica M9, including restoring the original Leica firmware. It has worked reliably on my camera, but I cannot guarantee the same experience on every M9.

Installation is at your own risk. To the extent permitted by law, I accept no responsibility for damage or data loss resulting from installation or use.

Darkroom 9 is an independent project and is not affiliated with or endorsed by Leica Camera AG.

---

**Darkroom 9 by Y.Zhang**

Free for personal, non-commercial use.

[Terms of Use](Legal/TERMS.md) · [Licence](LICENSE) · [Credits](Legal/CREDITS.md) · [All Releases](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
