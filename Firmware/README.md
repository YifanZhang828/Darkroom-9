# Darkroom 9 v3.30 for the Leica M9

**[Recommended download · Latest stable release](https://github.com/YifanZhang828/Darkroom-9/releases/latest)** · [v3.30 firmware ZIP](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip) · [All manuals](../Manuals/README.md) · [Checksums](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

Y.Zhang tested v3.30 on an original colour Leica M9. All tests passed. You can upgrade directly from Leica 1.216 and restore the camera using Leica’s official 1.216 file. The updater displays 3.300. The firmware menu shows 3.3. Both identify v3.30. After restarting, check that Lens EXIF appears under Shooting. If the UPD you already installed matches the SHA-256 below, you have the same firmware. Avoid forcing an update with the same version number.

## What changed

v3.30 adds manual lens EXIF, four white balance modes for all 60 films, and menus in Korean and Brazilian Portuguese. The camera now offers 11 languages. Select a film or load a roll to start with Film AWB (F-AWB). Press SET and open WB at the top right to change modes. With film off, the M9 returns to its own white balance setting, normally AWB.

`MENU > Shooting > Lens EXIF` · Save one lens with its brand, focal length, maximum aperture and up to four characters (A–Z, 0–9 or spaces). The camera writes these details to JPEG and DNG. Writing is off by default. Turn on Write EXIF. Use Up and Down to select a field or character, then Left, Right or the dial to edit. SET saves the whole entry. MENU cancels. Switching writing off keeps the saved lens. Manual values take priority in standard EXIF even with a coded lens. They leave Leica MakerNotes, lens correction and shooting aperture unchanged. Switch writing off or update the entry when you change lenses. Open Check-Photo.html from the ZIP to compare an original JPEG and DNG locally. No photos are uploaded.

## Compatibility and recovery

An M9-P owner reported a successful Darkroom 9 update without specifying the version. Full v3.30 functionality and restoration to Leica 1.216 remain unverified on the M9-P. We have no hardware test reports for the M-E (Typ 220).

The M9-P and M-E (Typ 220) share nearly all of the M9’s hardware and use the same Leica 1.216 firmware file. We expect v3.30 to work fully on both and to allow a return to 1.216. The shared platform passed upgrade, startup and restoration in the simulator. Y.Zhang owns neither model and has not tested either body in person. Installation and recovery on both models carry risk. This assessment excludes the M-E (Typ 240). M Monochrom is unsupported. [Leica’s 1.216 release notes](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Back up your photos and charge the battery fully. Interrupting installation can cause data loss or prevent startup. Use the trusted Start.html to verify M9-3_300.UPD after extraction and again on the card. If either check fails, stop. Eject the card safely.

Before restoring, finish the roll and turn film off. Disable Write EXIF, clear brand, aperture and all four characters, set 50 mm, press SET, select English and shut down normally. Follow page 12 of the installation guide with [Leica’s official 1.216 file](https://leica-camera.com/sites/default/files/m9-1_216.upd). Recovery requires a camera that can start and run the updater.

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

The v3.22 archive is retained for owners of that version. Read the [full version history](../CHANGELOG.md).
