# Darkroom 9

**為 Leica M9 設計的第三方韌體** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**這就是目前最出色、功能最完整的 Leica M9 第三方韌體。**

## [↓ 建議下載最新正式版](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

實機請下載最新正式版，並選擇與韌體版本相符的手冊。

**[↓ 下載韌體 v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

800T、5219 等 9 款鎢絲燈底片新增 T-AUTO，白天依時間、快門和 ISO 切換至自動白平衡，夜間保留 3200 K。請先校準相機時間。

我在自己的初代彩色徠卡 M9 上從原廠韌體 1.216 直接升級至 Darkroom 9 v3.22，再還原至原廠 1.216。韌體寫入、直接升級及還原均順利完成，這次實機測試未發現新的問題。

選單與全部 60 款底片的說明會隨相機語言切換，底片型號保留原文。

### [使用手冊](#使用手冊) · [版本紀錄](#version-history)

## v3.3 新功能

v3.3 測試版新增韓文與巴西葡萄牙文，選單現支援 11 種語言。選擇底片模擬或裝入新卷時，預設使用膠片 AWB。按 SET，從右上角的「白平衡」選擇膠片 AWB、原生 AWB、氛圍 AWB 或膠片固定白平衡。關閉底片後恢復機身設定，預設為自動。

**以下畫面與手冊適用於 v3.3 模擬器測試版，尚未經過實機測試。**

<p>
<img width="300" alt="主選單" src="../docs/menu-zh-TW-root.png">
<img width="300" alt="Kodak Portra 400 底片說明" src="../docs/menu-zh-TW-portra.png"><br>
<img width="300" alt="裝入 CineStill 800T 後的快速選單" src="../docs/menu-zh-TW-wb-roll-grid.png">
<img width="300" alt="四種白平衡模式" src="../docs/menu-zh-TW-wb-shot.png">
</p>

v3.3 · [安裝與使用手冊 (PDF)](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) · [功能對照手冊 (PDF)](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) · [下載全部 22 本手冊 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

## v3.22 · Leica M9，60 款底片機內直出

Portra 400 柔和的膚色、Tri-X 400 濃黑的影調與粗顆粒，還有 CineStill 800T 招牌的紅色光暈。按下快門，M9 直接將效果寫入 JPEG。

**每款底片都有專屬配方。** 從暗部色彩到亮部層次，60 款底片逐一調校色彩、反差、白平衡與 HDR 增益，顆粒大小和強度也分開設定。

**同一盞街燈，兩種夜色。** CineStill 800T 與 Kodak VISION3 500T 夜間都採用 3200 K 白平衡。800T 在燈光周圍泛起紅暈，VISION3 則保留清晰輪廓。HDR 增益分別為 +1.5 EV 和 +1.0 EV。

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

| 相機型號 | 與 v3.22 的相容性 | 實機測試 |
|---|---|---|
| Leica M9（初代彩色版） | 支援 | 已通過直接升級與還原測試 |
| Leica M9-P | 理論上相容 | 尚未測試 |
| Leica M-E (Typ 220) | 理論上相容 | 尚未測試 |
| Leica M Monochrom | 不支援 | — |

M9-P 和 M-E（Typ 220）與初代彩色 M9 共用徠卡原廠 1.216 韌體，因此理論上可使用同一份 v3.22。兩款機型的安裝、拍攝及還原原廠韌體均未經實機測試。目前僅正式支援初代彩色 M9。此判斷不適用於 M-E（Typ 240）。

請先閱讀功能對照，再解壓縮韌體、備份照片並充飽電池。請依安裝手冊操作，手冊也說明如何還原原廠韌體。

## 使用手冊

### v3.3 · 11 種語言的手冊

以下畫面與手冊適用於 v3.3 模擬器測試版，尚未經過實機測試。

| 語言 | 安裝與使用 | 功能對照 |
|---|---|---|
| 繁體中文 | [安裝與使用手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| English | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 日本語 | [インストールと使い方](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ 下載全部 22 本手冊 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · 目前正式版

| 語言 | 安裝與使用 | 功能對照 |
|---|---|---|
| 繁體中文 | [安裝與使用手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 日本語 | [インストールと使い方](../Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · ↓ 下載全部 22 份手冊 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## 版本紀錄

### Darkroom 9 v3.3 · 模擬器測試版 · 尚未實機驗證

60 款底片都可選用四種白平衡。切換底片或裝入新卷時預設為 F-AWB。按 SET，開啟右上角的「白平衡」即可切換。退卷後恢復裝卷前的設定。

- **膠片 AWB** — 取代 v3.22 的 T-AUTO。每次拍攝都依 M9 的自動白平衡讀值調整，無須依賴時鐘、ISO 或快門速度。800T、5219 在陰天可減輕偏藍的情形，在暖光下則多保留一些底片原有的色調。
- **原生 AWB** — 採用 M9 的自動白平衡，保留底片的色彩、反差與顆粒。
- **氛圍 AWB** — 多保留一些夕陽的暖意或室內燈光的顏色。
- **膠片固定白平衡** — 9 款燈光型底片固定使用 3200 K，其餘 51 款使用 D55。日光下使用 3200 K 可能會明顯偏藍。

關閉底片後沿用機身白平衡，預設為自動。F-AWB 與 A-AWB 的色調混合用於 JPEG 與預覽。固定模式也會改變 DNG 中繼資料所記錄的拍攝白平衡。

選單與 60 款底片說明新增韓文及巴西葡萄牙文。官網、README 與 22 本附有對應語言選單截圖的手冊現已涵蓋 11 種語言。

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
