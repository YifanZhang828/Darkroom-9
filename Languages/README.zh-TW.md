# Darkroom 9

**為 Leica M9 設計的第三方韌體** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**這就是目前最出色、功能最完整的 Leica M9 第三方韌體。**

## [↓ 建議下載最新正式版](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

實機請下載最新正式版，並選擇與韌體版本相符的手冊。 · [繁體中文網站](https://yifanzhang828.github.io/Darkroom-9/zh-TW.html)

**[↓ 下載韌體 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [檔案驗證](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [全套手冊 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

v3.30 新增手動登錄鏡頭 EXIF，60 款底片都能切換四種白平衡。選單新增韓文及巴西葡萄牙文，現支援 11 種語言。

**Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.30 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。**

更新提示顯示 3.300，機身韌體資訊顯示 3.3，兩者皆對應 v3.30。重新開機後，請在「拍攝設置」確認「鏡頭 EXIF」。

### [使用手冊](#使用手冊) · [版本紀錄](#version-history)

## v3.30 新功能

選用新底片或裝卷時，預設使用膠片 AWB（F-AWB）。按 SET 後選取右上角的白平衡即可切換。關閉底片模擬後沿用機身原有的白平衡設定，預設為 AWB。

### 手動登錄鏡頭

`MENU > 拍攝設置 > 鏡頭 EXIF`

可儲存一組鏡頭資料，包含品牌、焦距、最大光圈和四位代號。每格可選 A–Z、0–9 或空格。JPEG 與 DNG 皆可寫入，預設關閉。

開啟「寫入 EXIF」。用上下鍵選擇項目或字元，再以左右鍵或轉盤修改。按 SET 儲存整組資料，按 MENU 取消。關閉寫入後，已登錄的資料仍會保留。

<p>
<img width="300" alt="主選單" src="../docs/menu-zh-TW-root.png">
<img width="300" alt="Kodak Portra 400 底片說明" src="../docs/menu-zh-TW-portra.png"><br>
<img width="300" alt="裝入 CineStill 800T 後的快速選單" src="../docs/menu-zh-TW-wb-roll-grid.png">
<img width="300" alt="四種白平衡模式" src="../docs/menu-zh-TW-wb-shot.png"><br>
<img width="300" alt="拍攝設置中的「鏡頭 EXIF」" src="../docs/menu-zh-TW-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 與可編輯的代號" src="../docs/menu-zh-TW-lens-code.png">
</p>

「快速填入」提供六款 CONTAX G 預設，焦距為 16、21、28、35、45 和 90 mm。選擇 45 mm 後可繼續編輯，按 SET 儲存為 CONTAX G 45mm f/2。

即使裝上有編碼的鏡頭，標準 EXIF 仍優先寫入手動登錄資料。徠卡私有記錄、鏡頭校正及拍攝光圈不受影響。更換鏡頭時請關閉寫入或更新資料。

開啟壓縮檔內的 Check-Photo.html，即可在本機比對 JPEG 和 DNG 原檔的鏡頭資料。相片不會上傳。

**INFO · Meter / EV**  
M 模式的 Meter（測光）顯示與機身建議曝光的差值，範圍為 ±2 EV。紅標偏左為曝光不足，居中符合測光建議，偏右為過曝。「--」表示暫無有效讀值。A 模式的刻度顯示曝光補償。

v3.30 · [安裝與使用手冊 (PDF)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) · [功能對照手冊 (PDF)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf)

## v3.30 · Leica M9，60 款底片機內直出

Portra 400 柔和的膚色、Tri-X 400 濃黑的影調與粗顆粒，還有 CineStill 800T 招牌的紅色光暈。按下快門，M9 直接將效果寫入 JPEG。

**每款底片都有專屬配方。** 從暗部色彩到亮部層次，60 款底片逐一調校色彩、反差、白平衡與 HDR 增益，顆粒大小和強度也分開設定。

想保留路燈下原有的 3200 K 色調，可為 CineStill 800T 或 Kodak VISION3 500T 5219 選用「膠片固定白平衡」。800T 會在光源周圍暈出紅光，5219 的輪廓更清晰。預設的膠片 AWB 會隨現場光線調整。

**底片機模式。** 裝入一卷 24 或 36 張的底片，整卷沿用同一配方，只存 JPEG。拍攝期間暫停自動回放與 PLAY，隨時可切換 21:9 全景。拍滿後自動退片，再一次看完整卷。

**復古日期機背。** 經典底片機印字，提供 15 種格式與 25 個城市的時區標記，可加印時分。單張或整卷都能隨時開關，切換標記不影響機身時間。

**選單與操作。** 全面重新設計選單的操作邏輯，使用起來更直覺、更方便。

## 拍攝功能

- 60 款底片模擬，各有專屬色調、反差、白平衡與顆粒。可收藏四款，回放時可查看片名。
- 單張拍攝可隨時換片。裝卷後拍滿 24 或 36 張才開放回放。
- 機內直出 HDR JPEG，支援高光擴散、暗角與 800T 紅色光暈。
- CCD 原色與黑白模式、黑白濾鏡、減感與增感沖洗（−1 至 +2）。
- 五種畫幅、可選時區標記的日期機背，以及全新的 SET 與 INFO 畫面。

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## 相容性與安裝

Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.30 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

| 相機型號 | 與 v3.30 的相容性 | 實機測試 |
|---|---|---|
| Leica M9（初代彩色版） | 支援 | 已通過直接升級與還原測試 |
| Leica M9-P | 理論上相容 | 一位使用者回報實機更新成功（未註明版本） |
| Leica M-E (Typ 220) | 理論上相容 | 尚未測試 |
| Leica M Monochrom | 不支援 | — |

一位 M9-P 使用者回報已在實機上成功安裝 Darkroom 9，未註明安裝的版本。M9-P 上的 v3.30 完整功能及還原至原廠 1.216 仍待實機驗證。M-E（Typ 220）尚無實機測試回報。

M9-P 和 M-E（Typ 220）的硬體與 M9 幾乎相同，使用完全相同的徠卡官方 1.216 韌體檔。理論上兩款機型都能完整執行 v3.30 並還原至原廠 1.216。共用平台已在模擬器中通過升級、開機及還原測試。作者 Y.Zhang 沒有這兩款機身，未親自測試。更新與還原仍有風險。此評估不適用於 M-E（Typ 240）。不支援 M Monochrom。

[徠卡官方 1.216 版本說明 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

請先閱讀功能對照，再解壓縮韌體、備份照片並充飽電池。請依安裝手冊操作，手冊也說明如何還原原廠韌體。

解壓縮後，用可信的 Start.html 先驗證電腦上的 M9-3_300.UPD，再驗證記憶卡上的副本。若驗證失敗請停止。確認無誤後安全退出記憶卡。

### 還原徠卡原廠韌體 1.216

還原前先退卷並關閉底片模擬。關閉「寫入 EXIF」，清空品牌、最大光圈和四位代號，焦距調回 50 mm，按 SET 儲存。語言改為 English，正常關機。

[徠卡官方 1.216 韌體 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [安裝與使用手冊 (PDF · 12)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf)

**更新前請備份相片並充飽電池。更新中斷可能造成資料遺失或相機無法開機。**

<details>
<summary>檔案驗證 · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## 使用手冊

### v3.30 · 11 種語言的手冊

實機請下載最新正式版，並選擇與韌體版本相符的手冊。

| 語言 | 安裝與使用 | 功能對照 |
|---|---|---|
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ 下載全部 22 本手冊 · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## 版本紀錄

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**手動登錄鏡頭** · 可儲存一組鏡頭資料，包含品牌、焦距、最大光圈和四位代號。每格可選 A–Z、0–9 或空格。JPEG 與 DNG 皆可寫入，預設關閉。 「快速填入」提供六款 CONTAX G 預設，焦距為 16、21、28、35、45 和 90 mm。選擇 45 mm 後可繼續編輯，按 SET 儲存為 CONTAX G 45mm f/2。

60 款底片都可選用四種白平衡。切換底片或裝入新卷時預設為 F-AWB。按 SET，開啟右上角的「白平衡」即可切換。退卷後恢復裝卷前的設定。

- **膠片 AWB** — 取代 v3.22 的 T-AUTO。每次拍攝都依 M9 的自動白平衡讀值調整，無須依賴時鐘、ISO 或快門速度。800T、5219 在陰天可減輕偏藍的情形，在暖光下則多保留一些底片原有的色調。
- **原生 AWB** — 採用 M9 的自動白平衡，保留底片的色彩、反差與顆粒。
- **氛圍 AWB** — 多保留一些夕陽的暖意或室內燈光的顏色。
- **膠片固定白平衡** — 9 款燈光型底片固定使用 3200 K，其餘 51 款使用 D55。日光下使用 3200 K 可能會明顯偏藍。

關閉底片後沿用機身白平衡，預設為自動。F-AWB 與 A-AWB 的色調混合用於 JPEG 與預覽。固定模式也會改變 DNG 中繼資料所記錄的拍攝白平衡。

選單與 60 款底片說明新增韓文及巴西葡萄牙文。官網、README 與 22 本附有對應語言選單截圖的手冊現已涵蓋 11 種語言。

Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.30 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · 800T、5219 等 9 款鎢絲燈底片新增 T-AUTO，白天依時間、快門和 ISO 切換至自動白平衡，夜間保留 3200 K。請先校準相機時間。

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · 選單與全部 60 款底片的說明會隨相機語言切換，底片型號保留原文。

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · 徠卡 M9 首個公開版本，提供 60 款底片模擬、24 或 36 張虛擬底片及機內 HDR JPEG 直出。

## 更新與回饋

Darkroom 9 會持續開發，不定期推出新版本。想新增哪款底片，或是拍攝時覺得哪裡不夠順手？歡迎隨時到 [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) 分享建議。

---

感謝 [ROIKIMI (LiJianle)](../Legal/CREDITS.md) 提供 Pro Max v1.3，奠定了 Darkroom 9 的基礎。

我已在自己的 M9 測試安裝與還原，無法保證每台機身的結果相同。升級風險由使用者承擔。本專案獨立開發，未獲 Leica 官方認證。

**免費供個人非商業使用** · [使用條款](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
