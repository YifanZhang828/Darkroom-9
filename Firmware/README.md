# Darkroom 9 v3.31 for the Leica M9

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)** · [v3.31 firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-Firmware.zip) · [All manuals](../Manuals/README.md) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-SHA256SUMS.txt)

Y.Zhang tested v3.31 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater displays 3.311. The firmware menu shows 3.31. Both identify v3.31. After restarting, check that Lens EXIF appears under Shooting. Avoid forcing an update with the same version number.

## What changed

v3.31 uses the lens identified by the M9 first. It also makes the SET grid and favourites easier to navigate and reduces processing work when saving photos.

- If the M9 recognises a lens or you select a model in Leica’s menu, Write EXIF defaults to Off. To use your saved entry instead, turn it on and press SET. A red mark beside the focal length on INFO confirms the override.
- A different lens ID, a detected removal or a restart clears the override. Check it if two lenses share a code. Uncoded and unknown lenses keep their saved setting. Lens corrections, exposure and Leica MakerNotes stay unchanged.
- Left and Right wrap within each SET row. The dial still visits all nine positions. In Favourites, choose All films below Off or press Right on Off. Moving a favourite swaps its slot with the destination. Reselecting the same film keeps your WB.
- Saving compressed and uncompressed DNGs, JPEG grain, filtering, 800T halation and card writes take fewer processing steps. Image settings, the SD clock and buffer size are unchanged. Burst timing still depends on the card and shooting mode.

Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded. [All changes](../CHANGELOG.md)

## Compatibility and recovery

An M9-P owner confirmed a successful update to Darkroom 9 v3.30. An M-E (Typ 220) owner reported on Xiaohongshu that they successfully installed and used Darkroom 9. The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. The shared platform passed upgrade, startup and restoration in the simulator. Installation and recovery carry risks. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported. [Leica’s 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup. Use the trusted Start.html to verify M9-3_311.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely. If your installed M9-3_311.UPD already matches the SHA-256 below, you can keep it. No reinstallation is needed.

Finish the roll and turn film off. Set Leica lens detection to Off. In Lens EXIF turn off writing, clear the brand, aperture and all four characters, set 50 mm and press SET. Select English and shut down normally. Follow page 12 of the installation guide with [Leica’s official 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd). Recovery requires a camera that can start and run the updater.

<details>
<summary>Integrity checks · SHA-256</summary>

[Darkroom-9-v3.31-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.31/Darkroom-9-v3.31-SHA256SUMS.txt)

| v3.31 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.31-Firmware.zip | `751a690eded09a505a28961f3a045a8559309d33b5a3040ed98213b4bcf70155` |
| M9-3_311.UPD | `bd414216d4a8e3ecd470574b0a72c9352ec22b066b02885ee17b870ab7fab109` |
| Darkroom-9-v3.31-Manuals.zip | `73348932c60095e60f32d03cf14381f1c2f83b40ac67f6788e05dbc3dd8b88c7` |
| Ed25519 · raw public key | `3f157abe0687840216be3b2433baa86f01bc349fd208dfd090396dbb988555f3` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

Earlier packages remain available for owners of those versions. Read the [full version history](../CHANGELOG.md).
