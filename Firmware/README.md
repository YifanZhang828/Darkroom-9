# Darkroom 9 v3.41 for Leica M9, M9-P and M-E (Typ 220)

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)** · [v3.41 firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.41/Darkroom-9-v3.41-Firmware.zip) · [All manuals](../Manuals/README.md) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.41/Darkroom-9-v3.41-SHA256SUMS.txt)

All three models use the same firmware file. Y.Zhang tested v3.41 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater shows 3.410. After restarting, the firmware menu and photo metadata show 3.41. Avoid forcing an update with the same version number.

### v3.41 · Three shooting modes

The power switch selects the camera mode. Release the shutter button and wait for the card light to go out before switching.

- **S  /  Darkroom 9** — Return to S to resume your unfinished roll at the same frame. In film simulation and film camera modes, manual white balance shift now works with all four settings, including fixed film WB.
- **C  /  M9** — The menu uses Leica 1.216 styling and playback works normally. Both M9 modes bypass film effects, extra WB shift and roll limits. Neither advances your roll.
- **Timer  /  M9-D** — Automatic review and playback are off. PLAY briefly shows “M9-D PLAY OFF”, then returns to INFO. Switch to C to review photos.
- **MENU  /  Drive mode** — Choose single, continuous or a 2 s or 12 s timer in MENU. In S, open Shooting. In both M9 modes, use row 4. All three share the setting. A cold start selects single.

All modes run within Darkroom 9. Switching modes does not reinstall Leica firmware.

The updater shows 3.410. After restarting, the firmware menu and photo metadata show 3.41. Avoid forcing an update with the same version number.

## v3.41 · Date imprint

In Date back, choose '26 12 27 at the end of the format list for a larger two-digit year, month and day without time or zone. All 15 earlier formats remain available. A narrower glow leaves more detail between the digits. The fix also removes the orange band that could appear behind long dates.

**Tested on a Leica M9**


## Playback zoom

With a film selected, zooming in could show the unprocessed image until you zoomed out again. The camera now uses the processed preview for that frame. With Kodak Tri-X 400, for example, the picture stays black and white as you move around it.

While the card light is on, the smaller preview may look soft at high magnification. For fine detail, wait for the light to go out, switch to another photo and reopen the saved JPEG.

This fix applies to JPEG and DNG + JPEG playback across all 60 films. DNG-only playback and photos taken with film simulation off use the camera’s usual display. The saved files and film recipes are unchanged.

The updater shows 3.410. After restarting, the firmware menu and photo metadata show 3.41.

If your installed M9-3_410.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded. [All changes](../CHANGELOG.md)

## Compatibility and recovery

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. An M-E (Typ 220) owner reported successfully installing and using Darkroom 9. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported. [Leica’s 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup. Use the trusted Start.html to verify M9-3_410.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely. If your installed M9-3_410.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Finish the roll and turn film off. Set Leica lens detection to Off. In Lens EXIF turn off writing, clear the brand, aperture and all four characters, set 50 mm and press SET. Select English and shut down normally. Follow page 12 of the installation guide with [Leica’s official 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd). Recovery requires a camera that can start and run the updater.

<details>
<summary>Integrity checks · SHA-256</summary>

[Darkroom-9-v3.41-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.41/Darkroom-9-v3.41-SHA256SUMS.txt)

| v3.41 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.41-Firmware.zip | `2e76c00ec1906b66991912af8ca5366a9f96f08616972cca849c3d79d2060b0b` |
| M9-3_410.UPD | `358f39883aa359040d62942741db6cbdf1601a2a672ac8ffbf7bca25233f47c8` |
| Darkroom-9-v3.41-Manuals.zip | `9df01e23322bdebbf6279f0b4cbf08627be856a1dd91dad1f18605ed25b205de` |
| Ed25519 · raw public key | `0ec3408c23435e2ef40f23317c628a55c7711871dc5180ce6d4df9dcc105c613` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

Earlier packages remain available for owners of those versions. Read the [full version history](../CHANGELOG.md).
