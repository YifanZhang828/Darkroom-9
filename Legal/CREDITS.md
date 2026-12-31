# Credits

**Darkroom 9 by Y.Zhang** · [Terms of use](../LICENSE)

Thanks to ROIKIMI (LiJianle) for Pro Max v1.3, the foundation of Darkroom 9.

Parts of the build tools, simulator and camera modifications are © 2026 ROIKIMI and retain their [MIT license](Third-Party-Licenses/LICENSE-M9.txt). This applies to the original files and the corresponding parts of mixed files. The reference revision is 4c8c9981db8438f02c850ddb28286f6564b707b6.

The lens identification table was cross-checked with the camera and adapted from the MIT-licensed leica-m9 lens work (RyanYuFish and ROIKIMI). The two image writers use a shared Darkroom 9 directory extension.

## Film references

- [Jan Lohse’s spectral_film_lut](https://github.com/JanLohse/spectral_film_lut) 0.20.1 informed the spectral and density models. [MIT notice](Third-Party-Licenses/LICENSE-spectral_film_lut.txt).
- [RapidRAW Monochrome Film Simulations Contributors](https://github.com/kskvarci/rapidraw-mono-film-sims) provided monochrome curve data. A subset is recorded in `silver.json`. [MIT notice](Third-Party-Licenses/LICENSE-RapidRAW-data.txt).
- [The Big Film Database](https://github.com/dxdatabase/Open-source-film-database), © 2018 Dxdatabase, supplied DX specifications. The selected and aggregated frame counts in `box-check.json` remain under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode).
- [spektrafilm](https://github.com/andreavolpato/spektrafilm), © 2026 Andrea Volpato, supplied an independent comparison. The derived statistics in `profile-audit.json` remain under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode). Its source curves were used for comparison only.
- Kodak, Fujifilm, HARMAN / ILFORD, Agfa and CineStill published reference sheets and specifications.
- [Colour](https://www.colour-science.org/), RAW to ACES reflectance spectra, CIE colors and measurements from Munsell and IES TM-30 in [LuxPy](https://github.com/ksmet1977/luxpy) helped with modeling and checks. See `samples.py` for the selection method. These libraries and source datasets must be obtained separately.

## Camera and illustrations

Leica Camera AG retains its rights in the original firmware, fonts and other camera resources. Product and film names identify the equipment and references. This is an independent project. The menu images show the 320 × 240 LCD of the simulated camera. No private photographs are included.

The indoor comparison starts with the [16-bit Leica M9 DNG, file 752](https://raw.pixls.us/getfile.php/752/nice/Leica%20-%20M9%20Digital%20Camera%20-%2016bit.DNG) from raw.pixls.us, dedicated to the public domain under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). It uses a reduced Bayer input, a modeled early sensor pipeline and the camera's processing and JPEG code in the simulator. The charts and isolated lamp targets are generated tests. A sample with a date stamp illustrates the camera's date back. The sample gallery is in the personal card kit.

Cover photographs from Wikimedia Commons are available under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The simulator processes a prepared color input. The printed images show the resulting JPEGs.

- [Hong Kong night street 2](https://commons.wikimedia.org/wiki/File:Hong_Kong_night_street_2.jpg), Wilfredo Rodríguez (Wilfredor). Both guide covers, processed with Gold 200 and CineStill 800T.

The development tests also use CC0 scenes from Wikimedia Commons and selected test images from scikit-image. The private validation notes identify the files and sources. The gallery includes the M9 indoor scene and synthetic charts. No external input files are needed to use it offline.

The v3.22 and v3.3 guides in eleven languages use [Liberation Sans, Noto Sans SC, Nanum Gothic, DejaVu Sans and DejaVu Sans Mono](Third-Party-Licenses/LICENSE-Guide-Fonts.txt).

The Korean menu glyphs in the v3.3 preview were rasterized from Noto Sans CJK KR. [Font license and notices](Third-Party-Licenses/LICENSE-Guide-Fonts.txt).

Darkroom 9 is free for personal, non-commercial use. See the [terms of use](TERMS.md) and [third-party notices](Third-Party-Licenses/). Third-party permissions apply to the components they cover.
