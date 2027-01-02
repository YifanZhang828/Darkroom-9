# Darkroom 9

**適用於 Leica M9、M9-P 和 M-E（Typ 220）的第三方韌體** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**這就是目前最出色、功能最完整的 Leica M9、M9-P 和 M-E（Typ 220） 第三方韌體。**

## v3.43 · 更柔和的底片影調

暗部保留更多紋理，中間調反差降低，亮部過渡更自然。鮮豔色彩略為收斂，保留各款底片的特色。 底片模擬及底片相機模式的 60 款底片全面調整。HDF 高光柔化減少運算量，DNG 原始像素不變。

**Y.Zhang 已在 Leica M9 實機測試通過**


## [↓ 建議下載最新正式版](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

實機請下載最新正式版，並選擇與韌體版本相符的手冊。 · [繁體中文網站](https://yifanzhang828.github.io/Darkroom-9/zh-TW.html)

**[↓ 下載韌體 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [檔案驗證](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [全套手冊 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · 三種機身模式 · S / DR9　 C / M9　 自拍檔 / M9-D

**三款機型使用同一個韌體檔。** Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.43 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

更新提示顯示 3.430。重新開機後，韌體資訊頁與照片的中繼資料會顯示 3.43。

### [使用手冊](#使用手冊) · [版本紀錄](#version-history)

## v3.43 · 三種機身模式

使用電源撥桿切換模式。切換前放開快門，等寫入指示燈熄滅。

- **S  /  Darkroom 9** — 撥回 S，未拍完的底片從原張數繼續。底片模擬和底片相機模式下，四種白平衡都能疊加手動偏移，包括底片固定白平衡。
- **C  /  M9** — 選單採用徠卡 1.216 的配色和選取框，可正常回放。兩種 M9 模式都停用底片效果、額外白平衡偏移和裝片限制，不計入底片張數。
- **自拍檔  /  M9-D** — 關閉自動和手動回放。按 PLAY 短暫顯示「M9-D PLAY OFF」，隨後返回 INFO。要看照片可撥到 C。
- **MENU  /  拍攝方式** — 在 MENU 選擇單拍、連拍、2 秒或 12 秒自拍。S 檔進入「拍攝」，兩種 M9 模式在主選單第 4 行設定。三檔共用此設定，冷啟動後預設為單拍。

三種模式均在 Darkroom 9 內運作，切換模式不會重裝原廠韌體。


<details>
<summary>v3.32 新功能</summary>

先前拍完立刻放大，有時會看到未套用底片效果的影像，縮回全圖才恢復。現在放大或移動畫面時，會沿用該張照片的底片預覽。以 Kodak Tri-X 400 為例，放大後依然是黑白影像。

<p align="center">
<img width="300" alt="v3.31 · M9 模擬器 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · M9 模擬器 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>M9 模擬器 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

寫入指示燈亮起時，放大的是小尺寸預覽，細節可能較模糊。若要確認對焦，請等指示燈熄滅，切到另一張再切回來，重新放大已儲存的 JPEG。

適用於全部 60 款底片的 JPEG 和 DNG + JPEG 播放。僅拍攝 DNG 或關閉底片模擬時，維持相機原有的播放方式。底片配方及儲存的影像不變。

</details>

<a name="v331-speed"></a>

| 處理項目 | 相較於 Darkroom 內部初版的速度提升 |
| --- | ---: |
| 底片機模式 · 全部 38 款 | +26.4% |
| 底片機模式 · 彩色 28 款 | +24.4% |
| 底片機模式 · 黑白 10 款 | +33.3% |
| 僅儲存壓縮 DNG（8 位元） | +71.0% |
| 僅儲存未壓縮 DNG（16 位元） | +5.3% |
| 壓縮 DNG · 連拍 5 張 | +67.7% |
| 未壓縮 DNG · 連拍 5 張 | +4.8% |
| 壓縮 DNG + JPEG | +12.7% |
| 未壓縮 DNG + JPEG | +1.2% |
| 一般 JPEG | +1.0% |
| HDR JPEG（+1 EV） | +1.9% |

| 底片機模式（依底片） | 相較於 Darkroom 內部初版的速度提升 |
| --- | ---: |
| CineStill 800T | +20.8% |
| Kodak VISION3 500T 5219 | +23.3% |
| Kodak VISION3 250D 5207 | +21.9% |
| Kodak Portra 400 | +22.9% |
| Kodak Gold 200 | +25.8% |
| Fujifilm Velvia 50 | +27.6% |
| Kodak Ektachrome E100 | +28.7% |
| Kodak Tri-X 400 | +35.9% |
| RICOH GR Moriyama | +36.6% |

選用新底片或裝卷時，預設使用膠片 AWB（F-AWB）。按 SET 後選取右上角的白平衡即可切換。關閉底片模擬後沿用機身原有的白平衡設定，預設為 AWB。

### 手動登錄鏡頭

`MENU > 拍攝設置 > 鏡頭 EXIF`

可儲存一組鏡頭資料，包含品牌、焦距、最大光圈和四位代號。每格可選 A–Z、0–9 或空格。JPEG 與 DNG 皆可寫入，預設關閉。

開啟「寫入 EXIF」。用上下鍵選擇項目或字元，再以左右鍵或轉盤修改。按 SET 儲存整組資料，按 MENU 取消。關閉寫入後，已登錄的資料仍會保留。

<p>
<img width="300" alt="鏡頭 EXIF · Leica EXIF" src="../docs/menu-zh-TW-lens-auto.png">
<img width="300" alt="收藏膠片 · 全部膠片" src="../docs/menu-zh-TW-all-films.png"><br>
<img width="300" alt="主選單" src="../docs/menu-zh-TW-root.png">
<img width="300" alt="Kodak Portra 400 底片說明" src="../docs/menu-zh-TW-portra.png"><br>
<img width="300" alt="裝入 CineStill 800T 後的快速選單" src="../docs/menu-zh-TW-wb-roll-grid.png">
<img width="300" alt="四種白平衡模式" src="../docs/menu-zh-TW-wb-shot.png"><br>
<img width="300" alt="拍攝設置中的「鏡頭 EXIF」" src="../docs/menu-zh-TW-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 與可編輯的代號" src="../docs/menu-zh-TW-lens-code.png">
</p>

「快速填入」提供六款 CONTAX G 預設，焦距為 16、21、28、35、45 和 90 mm。選擇 45 mm 後可繼續編輯，按 SET 儲存為 CONTAX G 45mm f/2。

開啟壓縮檔內的 Check-Photo.html，即可在本機比對 JPEG 和 DNG 原檔的鏡頭資料。相片不會上傳。

**INFO · Meter / EV**  
M 模式的 Meter（測光）顯示與機身建議曝光的差值，範圍為 ±2 EV。紅標偏左為曝光不足，居中符合測光建議，偏右為過曝。「--」表示暫無有效讀值。A 模式的刻度顯示曝光補償。

v3.43 · [安裝與使用手冊 (PDF)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) · [功能對照手冊 (PDF)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf)

## v3.43 · Leica M9、M9-P 和 M-E（Typ 220），60 款底片機內直出

Portra 400 柔和的膚色、Tri-X 400 濃黑的影調與粗顆粒，還有 CineStill 800T 招牌的紅色光暈。按下快門，相機直接將效果寫入 JPEG。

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

Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.43 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

| 相機型號 | 韌體相容性 | 實機測試 |
|---|---|---|
| Leica M9（初代彩色版） | 支援 | 作者已實機測試 v3.43，全部通過 |
| Leica M9-P | 支援 | 使用者已成功升級至 v3.30 |
| Leica M-E (Typ 220) | 支援 | 使用者已成功安裝並正常使用 |
| Leica M Monochrom | 不支援 | — |
| Leica M-E (Typ 240) | 不支援 | — |

已有使用者在 M9-P 實機上成功更新至 Darkroom 9 v3.30。另有使用者回報，已在 M-E（Typ 220）上成功安裝並使用 Darkroom 9。M9-P 和 M-E（Typ 220）的硬體與 M9 幾乎相同，使用完全相同的徠卡官方 1.216 韌體檔。共用平台已在模擬器中通過升級、開機及還原測試。更新與還原仍有風險，請謹慎操作。此評估不適用於 M-E（Typ 240）。不支援 M Monochrom。

[徠卡官方 1.216 版本說明 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

請先閱讀功能對照，再解壓縮韌體、備份照片並充飽電池。請依安裝手冊操作，手冊也說明如何還原原廠韌體。

解壓縮後，用可信的 Start.html 先驗證電腦上的 M9-3_430.UPD，再驗證記憶卡上的副本。若驗證失敗請停止。確認無誤後安全退出記憶卡。 若已安裝的 M9-3_430.UPD 與下方 SHA-256 相符，無須重新安裝。

### 還原徠卡原廠韌體 1.216

拍完底片並關閉底片模擬。先關閉原廠鏡頭辨識，再進入「鏡頭 EXIF」，關閉寫入，清除品牌、最大光圈與四位代碼，將焦距設為 50 mm，按 SET 儲存。切換為英文並正常關機。

[徠卡官方 1.216 韌體 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [安裝與使用手冊 (PDF · 12)](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf)

**更新前請備份相片並充飽電池。更新中斷可能造成資料遺失或相機無法開機。**

<details>
<summary>檔案驗證 · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## 使用手冊

### v3.43 · 11 種語言的手冊

實機請下載最新正式版，並選擇與韌體版本相符的手冊。

| 語言 | 安裝與使用 | 功能對照 |
|---|---|---|
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ 下載全部 22 本手冊 · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## 版本紀錄

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 更柔和的底片影調

暗部保留更多紋理，中間調反差降低，亮部過渡更自然。鮮豔色彩略為收斂，保留各款底片的特色。 底片模擬及底片相機模式的 60 款底片全面調整。HDF 高光柔化減少運算量，DNG 原始像素不變。

Y.Zhang 已在 Leica M9 實機測試通過

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · 日期機背

日期數字的光暈恢復為 Lite V1.10 的效果，保留長日期橘色橫條的修正。 在日期格式清單末端選擇 '26 12 27，以大字印上兩位數的年、月、日，省略時間與時區。保留原有的 15 種格式。

已通過 M9 模擬器驗證

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 日期機背

底片模擬及底片相機模式的 60 款底片全面調整。HDF 高光柔化減少運算量，DNG 原始像素不變。 縮小數字周圍的光暈，保留筆畫間的背景細節，修正長日期背後偶爾出現的橘色橫條。

徠卡 M9 實機測試通過

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · 三種機身模式

使用電源撥桿切換模式。切換前放開快門，等寫入指示燈熄滅。

- **S  /  Darkroom 9** — 撥回 S，未拍完的底片從原張數繼續。底片模擬和底片相機模式下，四種白平衡都能疊加手動偏移，包括底片固定白平衡。
- **C  /  M9** — 選單採用徠卡 1.216 的配色和選取框，可正常回放。兩種 M9 模式都停用底片效果、額外白平衡偏移和裝片限制，不計入底片張數。
- **自拍檔  /  M9-D** — 關閉自動和手動回放。按 PLAY 短暫顯示「M9-D PLAY OFF」，隨後返回 INFO。要看照片可撥到 C。
- **MENU  /  拍攝方式** — 在 MENU 選擇單拍、連拍、2 秒或 12 秒自拍。S 檔進入「拍攝」，兩種 M9 模式在主選單第 4 行設定。三檔共用此設定，冷啟動後預設為單拍。

三種模式均在 Darkroom 9 內運作，切換模式不會重裝原廠韌體。

作者已實機測試 v3.40，全部通過 · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

適用於 Leica M9、M9-P 和 M-E（Typ 220） · 三款機型使用同一個韌體檔。

- v3.32 修正了相機寫入記憶卡時，放大檢視照片會讓底片效果消失的問題。
- 寫入指示燈亮起時，放大的是小尺寸預覽，細節可能較模糊。若要確認對焦，請等指示燈熄滅，切到另一張再切回來，重新放大已儲存的 JPEG。
- 適用於全部 60 款底片的 JPEG 和 DNG + JPEG 播放。僅拍攝 DNG 或關閉底片模擬時，維持相機原有的播放方式。底片配方及儲存的影像不變。

Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.32 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- 機身辨識出鏡頭，或你在徠卡原廠選單指定鏡頭型號後，「寫入 EXIF」預設為關閉。如要改用已登錄的資料，請手動開啟並按 SET。INFO 焦距旁的紅色標記表示正在使用手動資料。
- 機身偵測到鏡頭編碼改變、卸下鏡頭或重新開機後，便會取消暫時覆寫。兩支鏡頭編碼相同時，請檢查開關。無編碼或未辨識的鏡頭保留原設定。曝光、鏡頭校正和徠卡 MakerNote 維持不變。
- SET 選單左右鍵在同一列循環，轉盤仍依序切換九格。在「收藏膠片」選擇「關閉」下方的「全部膠片」，或在「關閉」按右鍵。移動已收藏的底片會互換位置，重選當前底片會保留白平衡。
- 壓縮與未壓縮 DNG 的儲存、JPEG 顆粒和濾鏡、800T 紅暈及記憶卡寫入所需的運算量都減少了。畫質設定、SD 時脈與緩衝區容量不變。連拍與寫入速度仍視模式和記憶卡而定。

Y.Zhang 已在初代彩色徠卡 M9 上完成 v3.31 實機測試，所有項目均通過。可從原廠 1.216 直接升級，也可使用徠卡官方 1.216 韌體還原。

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
