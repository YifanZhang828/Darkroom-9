# Darkroom 9 v3.32 for Leica M9, M9-P and M-E (Typ 220)

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)** · [v3.32 firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-Firmware.zip) · [All manuals](../Manuals/README.md) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-SHA256SUMS.txt)

All three models use the same firmware file. Y.Zhang tested v3.32 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater shows 3.320. After restarting, the firmware menu and photo metadata show 3.32. Avoid forcing an update with the same version number.

## Playback zoom

With a film selected, zooming in could show the unprocessed image until you zoomed out again. The camera now uses the processed preview for that frame. With Kodak Tri-X 400, for example, the picture stays black and white as you move around it.

While the card light is on, the smaller preview may look soft at high magnification. For fine detail, wait for the light to go out, switch to another photo and reopen the saved JPEG.

This fix applies to JPEG and DNG + JPEG playback across all 60 films. DNG-only playback and photos taken with film simulation off use the camera’s usual display. The saved files and film recipes are unchanged.

The updater shows 3.320. After restarting, the firmware menu and photo metadata show 3.32.

If your installed M9-3_320.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded. [All changes](../CHANGELOG.md)

## Compatibility and recovery

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. An M-E (Typ 220) owner reported successfully installing and using Darkroom 9. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported. [Leica’s 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup. Use the trusted Start.html to verify M9-3_320.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely. If your installed M9-3_320.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Finish the roll and turn film off. Set Leica lens detection to Off. In Lens EXIF turn off writing, clear the brand, aperture and all four characters, set 50 mm and press SET. Select English and shut down normally. Follow page 12 of the installation guide with [Leica’s official 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd). Recovery requires a camera that can start and run the updater.

<details>
<summary>Integrity checks · SHA-256</summary>

[Darkroom-9-v3.32-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.32/Darkroom-9-v3.32-SHA256SUMS.txt)

| v3.32 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.32-Firmware.zip | `fe9ff4591dbb7605bedf9ba7ac0adbc3f25aea05ff3bed48611010007afcb142` |
| M9-3_320.UPD | `f1503e273772f1d98ff1d985396ef472431f3e70ce2a92fd0c0dda0faef1b1e6` |
| Darkroom-9-v3.32-Manuals.zip | `5c84cf9d22bcaf93c2b8022c90f274ff61d3b57b673b5514a7f98a0ee9a1d0c5` |
| Ed25519 · raw public key | `28c0c8e45188f5ce34a236287315cfbeb42b923f080352dc7dc77400d18990ea` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

Earlier packages remain available for owners of those versions. Read the [full version history](../CHANGELOG.md).
