# Darkroom 9 v3.43 for Leica M9, M9-P and M-E (Typ 220)

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)** · [v3.43 firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip) · [All manuals](../Manuals/README.md) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

All three models use the same firmware file. Y.Zhang tested v3.43 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater shows 3.430. After restarting, the firmware menu and photo metadata show 3.43. Avoid forcing an update with the same version number.

### v3.43 · Three shooting modes

The power switch selects the camera mode. Release the shutter button and wait for the card light to go out before switching.

- **S  /  Darkroom 9** — Return to S to resume your unfinished roll at the same frame. In film simulation and film camera modes, manual white balance shift now works with all four settings, including fixed film WB.
- **C  /  M9** — The menu uses Leica 1.216 styling and playback works normally. Both M9 modes bypass film effects, extra WB shift and roll limits. Neither advances your roll.
- **Timer  /  M9-D** — Automatic review and playback are off. PLAY briefly shows “M9-D PLAY OFF”, then returns to INFO. Switch to C to review photos.
- **MENU  /  Drive mode** — Choose single, continuous or a 2 s or 12 s timer in MENU. In S, open Shooting. In both M9 modes, use row 4. All three share the setting. A cold start selects single.

All modes run within Darkroom 9. Switching modes does not reinstall Leica firmware.

The updater shows 3.430. After restarting, the firmware menu and photo metadata show 3.43. Avoid forcing an update with the same version number.

## v3.43 · Softer film tones

Shadows retain more texture, midtone contrast is gentler and highlights roll off more gradually. Strong colours are more restrained. Each film keeps its own palette. All 60 looks change in both film simulation and film camera modes. HDF uses fewer calculations. DNG raw pixels are unchanged.

**Tested on a Leica M9 by Y.Zhang**


## Playback zoom

With a film selected, zooming in could show the unprocessed image until you zoomed out again. The camera now uses the processed preview for that frame. With Kodak Tri-X 400, for example, the picture stays black and white as you move around it.

While the card light is on, the smaller preview may look soft at high magnification. For fine detail, wait for the light to go out, switch to another photo and reopen the saved JPEG.

This fix applies to JPEG and DNG + JPEG playback across all 60 films. DNG-only playback and photos taken with film simulation off use the camera’s usual display. The saved files and film recipes are unchanged.

The updater shows 3.430. After restarting, the firmware menu and photo metadata show 3.43.

If your installed M9-3_430.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded. [All changes](../CHANGELOG.md)

## Compatibility and recovery

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. An M-E (Typ 220) owner reported successfully installing and using Darkroom 9. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported. [Leica’s 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup. Use the trusted Start.html to verify M9-3_430.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely. If your installed M9-3_430.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Finish the roll and turn film off. Set Leica lens detection to Off. In Lens EXIF turn off writing, clear the brand, aperture and all four characters, set 50 mm and press SET. Select English and shut down normally. Follow page 12 of the installation guide with [Leica’s official 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd). Recovery requires a camera that can start and run the updater.

<details>
<summary>Integrity checks · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

Earlier packages remain available for owners of those versions. Read the [full version history](../CHANGELOG.md).
