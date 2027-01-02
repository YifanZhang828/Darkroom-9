# Darkroom 9

**适用于徕卡 M9、M9-P 和 M-E（Typ 220）的第三方固件**  
作者 Y.Zhang

[English](README.md) · **简体中文** · [繁體中文](Languages/README.zh-TW.md) · [日本語](Languages/README.ja.md) · [Deutsch](Languages/README.de.md) · [Français](Languages/README.fr.md) · [Italiano](Languages/README.it.md) · [Español](Languages/README.es.md) · [Русский](Languages/README.ru.md) · [한국어](Languages/README.ko.md) · [Português (Brasil)](Languages/README.pt-BR.md)

**这就是目前全网最好、功能最全面的徕卡 M9、M9-P 和 M-E（Typ 220） 第三方固件。**

## v3.43 · 胶片影调更柔和

暗部保留更多纹理，中间调反差降低，亮部过渡更自然。鲜艳颜色适当收敛，保留每款胶片的色彩特点。 胶片模拟和胶片机模式的 60 款胶片全部重调。HDF 高光柔化减少了计算量，DNG 原始像素不变。

**Y.Zhang 已在徕卡 M9 上实机测试通过**


## [↓ 推荐下载最新正式版](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

真机使用建议下载最新正式版，并选择与固件版本一致的手册。 · [中文官网](https://yifanzhang828.github.io/Darkroom-9/zh-CN.html)

**[↓ 下载固件 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [文件校验](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [全套手册 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · 三个机身模式 · S / DR9　 C / M9　 自拍档 / M9-D

**三款机型使用同一个固件文件。** Y.Zhang 已在初代彩色徕卡 M9 上完成 v3.43 实机测试，全部通过。可从原厂 1.216 直接升级，也可使用徕卡官方 1.216 固件恢复。

升级提示显示 3.430。重启后，机身固件信息页和照片元数据显示 3.43。

### [使用手册 · 11 种语言](#使用手册)　·　[版本记录](#version-history)

## v3.43 · 三个机身模式

用电源拨杆切换模式。切换前松开快门，等写卡灯熄灭。

- **S  /  Darkroom 9** — 拨回 S，未拍完的胶卷从原张数继续。胶片模拟和胶片机模式下，四种白平衡都能叠加手动偏移，包括胶片固定白平衡。
- **C  /  M9** — 菜单采用徕卡 1.216 的配色和选框，正常回放。两种 M9 模式都停用胶片效果、额外白平衡偏移和上卷限制，不消耗卷内张数。
- **自拍档  /  M9-D** — 关闭自动回放和手动回放。按 PLAY 短暂显示「M9-D PLAY OFF」，随后返回 INFO。要看照片可拨到 C。
- **MENU  /  拍摄方式** — 在 MENU 选择单拍、连拍、2 秒或 12 秒自拍。S 档进入「拍摄」，两种 M9 模式在主菜单第 4 行设置。三个档位共用此设置，冷启动后默认为单拍。

三个模式都在 Darkroom 9 内运行，切换模式不会刷回原厂固件。


<details>
<summary>v3.32 新功能</summary>

之前刚拍完就放大，有时会看到未套用胶片效果的画面，缩回全图才恢复。现在放大和移动时都会沿用这张照片的胶片预览。比如用 Kodak Tri-X 400 拍的黑白照片，放大后依然是黑白。

<p align="center">
<img width="300" alt="v3.31 · M9 模拟器 · Kodak Tri-X 400" src="docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · M9 模拟器 · Kodak Tri-X 400" src="docs/playback-v3.32-tri-x.png"><br><em>M9 模拟器 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

写卡灯亮着时，放大的是小尺寸预览，细节可能偏软。要检查对焦，等写卡灯熄灭，切到另一张再切回来，重新放大已保存的 JPEG。

适用于全部 60 款胶片的 JPEG 和 DNG + JPEG 回放。只拍 DNG 或关闭胶片模拟时，仍按机身原有方式回放。胶片配方和照片成像不变。

</details>

<a name="v331-speed"></a>

| 处理项目 | 相比内部初版 Darkroom 提速 |
| --- | ---: |
| 胶片机模式 · 全部 38 款 | +26.4% |
| 胶片机模式 · 彩色 28 款 | +24.4% |
| 胶片机模式 · 黑白 10 款 | +33.3% |
| 仅压缩 DNG（8 位） | +71.0% |
| 仅未压缩 DNG（16 位） | +5.3% |
| 压缩 DNG · 连拍 5 张 | +67.7% |
| 未压缩 DNG · 连拍 5 张 | +4.8% |
| 压缩 DNG + JPEG | +12.7% |
| 未压缩 DNG + JPEG | +1.2% |
| 普通 JPEG | +1.0% |
| HDR JPEG（+1 EV） | +1.9% |

| 胶片机模式（按胶片） | 相比内部初版 Darkroom 提速 |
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

选用新胶片或装卷时，默认启用胶片 AWB（F-AWB）。按 SET，在右上角选择白平衡即可切换。关闭胶片后沿用机身原来的白平衡设置，默认为 AWB。

### 手动登记镜头

`MENU > 拍摄设置 > 镜头 EXIF`

可保存一组镜头信息，包括品牌、焦距、最大光圈和四位代号。每格可选 A–Z、0–9 或空格。JPEG 和 DNG 均支持写入，默认关闭。

打开“写入 EXIF”。上下键选择项目或字符，左右键或拨轮修改。按 SET 保存整组，按 MENU 取消。关闭写入后，已登记的信息仍会保留。

<p>
<img width="300" alt="镜头 EXIF · Leica EXIF" src="docs/menu-zh-CN-lens-auto.png">
<img width="300" alt="收藏胶片 · 全部胶片" src="docs/menu-zh-CN-all-films.png"><br>
<img width="300" alt="主菜单" src="docs/menu-zh-CN-root.png">
<img width="300" alt="Kodak Portra 400 胶片说明" src="docs/menu-zh-CN-portra.png"><br>
<img width="300" alt="装入 CineStill 800T 后的快捷菜单" src="docs/menu-zh-CN-wb-roll-grid.png">
<img width="300" alt="四种白平衡模式" src="docs/menu-zh-CN-wb-shot.png"><br>
<img width="300" alt="拍摄设置中的“镜头 EXIF”" src="docs/menu-zh-CN-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 和可编辑代号" src="docs/menu-zh-CN-lens-code.png">
</p>

“快速填入”提供六支 CONTAX G 镜头预设，焦距为 16、21、28、35、45 和 90 mm。选 45 mm 后可继续修改，按 SET 保存为 CONTAX G 45mm f/2。

打开压缩包里的 Check-Photo.html，可在本地对照 JPEG 和 DNG 原片的镜头信息。照片不会上传。

**INFO · Meter / EV**  
M 档的 Meter（测光）显示与机身建议曝光的差值，范围为 ±2 EV。红标偏左为欠曝，居中为符合测光建议，偏右为过曝。显示“--”表示暂无有效读数。A 档的刻度显示曝光补偿。

v3.43 · [安装使用手册 (PDF)](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) · [功能对照手册 (PDF)](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf)

## v3.43 · 徕卡 M9、M9-P 和 M-E（Typ 220），60 款胶片直出

Portra 400 柔和的肤色，Tri-X 400 浓重的黑与粗颗粒，还有 CineStill 800T 标志性的红色光晕。现在，按下快门，相机就能把这些效果直接写进 JPG。

**每款胶片都有独立配方。** 从暗部的颜色到高光的过渡，Darkroom 9 为 60 款胶片逐一调校了色彩、反差、白平衡和 HDR 增益。颗粒大小和强度分开调整。比如 Portra 400 用的是中等粒径、5 级强度，Tri-X 400 则用粗颗粒、9 级强度。

想保留路灯下原有的 3200 K 色调，可以为 CineStill 800T 或 Kodak VISION3 500T 5219 选择“胶片固定白平衡”。800T 会在灯光周围泛出红晕，5219 的轮廓更利落。默认的胶片 AWB 则会随现场光线调整。

**胶片机模式，装一卷拍到底。** 选好胶片，装上 24 张或 36 张的胶卷。整卷沿用同一套配方，只存 JPG。拍完不会自动回放，按 PLAY 也看不到照片。途中遇到适合拍宽幅的场景，随时切到 21:9。拍满后自动退卷，一次看完整卷。

**复古日期后背。** 把老式胶片机的日期印字带回相机。15 种格式、25 个城市的时区标记，日期之外还能印上时分。单张和整卷都能随时开关，切换时区标记不改变机身时间。

**菜单与操作。** 重新设计了菜单交互逻辑，更方便易用。

## 主要功能

- **60 款胶片模拟** — 涵盖经典彩色负片、反转片、电影胶片及黑白胶片。
- **胶片机模式** — 装入一卷 24 张或 36 张的胶片，拍摄期间禁止回放，拍满后再一起查看照片。
- **独立胶片配方** — 每款胶片拥有独立的色彩、反差、颗粒、白平衡及 HDR 参数。
- **胶片收藏** — 收藏四款常用胶片，通过 SET 快捷菜单切换。
- **HDR 直出** — 支持机内生成 HDR JPEG，在兼容的显示设备上呈现更丰富的高光层次。
- **光学效果** — 高光扩散、自然暗角及胶片光晕模拟。
- **CineStill 800T** — 模拟高亮光源周围标志性的红色光晕。
- **柯达 CCD 原生色彩** — 提供 CCD Original 与 CCD Monochrome 两种成像模式。
- **数字冲洗** — 支持减冲 −1、正常冲洗、迫冲 +1 及迫冲 +2。
- **黑白滤镜** — 模拟传统黑白摄影中不同颜色实体滤镜的影调表现。
- **五种画幅比例** — 支持 3:2、4:3、1:1、16:9 及 21:9 全景拍摄。
- **复古日期后背** — 模拟传统胶片相机的日期印字，支持多种日期格式、时间及时区标记。
- **全新操控界面** — 重新设计的 SET 快捷菜单及 INFO 拍摄信息页面。
- **胶片识别** — 回放照片时可以查看拍摄所使用的胶片。

## 机型兼容性

Y.Zhang 已在初代彩色徕卡 M9 上完成 v3.43 实机测试，全部通过。可从原厂 1.216 直接升级，也可使用徕卡官方 1.216 固件恢复。

| 相机型号 | 固件兼容性 | 实机测试 |
|---|---|---|
| Leica M9（初代彩色版） | 支持 | 作者已实机测试 v3.43，全部通过 |
| Leica M9-P | 支持 | 用户实测成功升级至 v3.30 |
| Leica M-E (Typ 220) | 支持 | 用户实测安装成功，正常使用 |
| Leica M Monochrom | 不支持 | — |
| Leica M-E (Typ 240) | 不支持 | — |

已有用户在 M9-P 实机上成功升级至 Darkroom 9 v3.30。另有用户反馈，已在 M-E（Typ 220）上成功安装并使用 Darkroom 9。M9-P 和 M-E（Typ 220）与 M9 的硬件几乎相同，使用完全相同的徕卡官方 1.216 固件文件。共用平台在模拟器中的升级、启动和恢复测试均已通过。刷写和恢复存在风险，请谨慎操作。以上判断不适用于 M-E（Typ 240）。不支持 M Monochrom。

[徕卡官方 1.216 版本说明 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

## 如何安装

1. 下载 [Darkroom 9 固件包](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)。
2. 解压下载的 ZIP 文件。
3. 阅读下方对应语言的安装与使用手册。
4. 将相机电池充满，按照手册中的步骤完成升级。

安装手册中同时提供了恢复徕卡原厂固件的方法。

解压后用可信的 Start.html 校验电脑上的 M9-3_430.UPD，再校验卡上的副本。任一校验失败都请停止。确认无误后安全弹出卡。 若已安装的 M9-3_430.UPD 与下方 SHA-256 一致，无需重复刷机。

### 恢复徕卡原厂 1.216

拍完胶卷并关闭胶片模拟。先关闭原厂镜头识别，再进入“镜头 EXIF”，关闭写入，清空品牌、最大光圈和四位代码，将焦距设为 50 mm，按 SET 保存。切换至英文并正常关机。

[徕卡官方 1.216 固件 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [安装使用手册 (PDF · 12)](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf)

**升级前请备份照片并充满电池。中断升级可能造成数据丢失或相机无法启动。**

<details>
<summary>文件校验 · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## 使用手册

### v3.43 · 11 种语言的手册

真机使用建议下载最新正式版，并选择与固件版本一致的手册。

| 语言 | 安装与使用手册 | 功能对照手册 |
|---|---|---|
| 简体中文 | [下载 PDF](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [下载 PDF](Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| English | [Installation and Use](Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Feature Comparison](Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 日本語 | [インストールと使い方](Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ 下载全部 22 本手册 · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## 版本记录

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 胶片影调更柔和

暗部保留更多纹理，中间调反差降低，亮部过渡更自然。鲜艳颜色适当收敛，保留每款胶片的色彩特点。 胶片模拟和胶片机模式的 60 款胶片全部重调。HDF 高光柔化减少了计算量，DNG 原始像素不变。

Y.Zhang 已在徕卡 M9 上实机测试通过

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · 日期后背

日期数字的光晕恢复为 Lite V1.10 的效果，保留长日期橙色横条修复。 在日期后背的格式列表末尾选择 '26 12 27，以大号数字显示两位年份、月份和日期，不印时间和时区。原有 15 种格式全部保留。

M9 模拟器验证通过

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 日期后背

胶片模拟和胶片机模式的 60 款胶片全部重调。HDF 高光柔化减少了计算量，DNG 原始像素不变。 收窄数字周围的光晕，保留笔画间的背景细节，修复长日期背后可能出现的橙色横条。

徕卡 M9 实机测试通过

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · 三个机身模式

用电源拨杆切换模式。切换前松开快门，等写卡灯熄灭。

- **S  /  Darkroom 9** — 拨回 S，未拍完的胶卷从原张数继续。胶片模拟和胶片机模式下，四种白平衡都能叠加手动偏移，包括胶片固定白平衡。
- **C  /  M9** — 菜单采用徕卡 1.216 的配色和选框，正常回放。两种 M9 模式都停用胶片效果、额外白平衡偏移和上卷限制，不消耗卷内张数。
- **自拍档  /  M9-D** — 关闭自动回放和手动回放。按 PLAY 短暂显示「M9-D PLAY OFF」，随后返回 INFO。要看照片可拨到 C。
- **MENU  /  拍摄方式** — 在 MENU 选择单拍、连拍、2 秒或 12 秒自拍。S 档进入「拍摄」，两种 M9 模式在主菜单第 4 行设置。三个档位共用此设置，冷启动后默认为单拍。

三个模式都在 Darkroom 9 内运行，切换模式不会刷回原厂固件。

作者已实机测试 v3.40，全部通过 · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

适用于徕卡 M9、M9-P 和 M-E（Typ 220） · 三款机型使用同一个固件文件。

- v3.32 修复了写卡期间放大回放时胶片效果消失的问题。
- 写卡灯亮着时，放大的是小尺寸预览，细节可能偏软。要检查对焦，等写卡灯熄灭，切到另一张再切回来，重新放大已保存的 JPEG。
- 适用于全部 60 款胶片的 JPEG 和 DNG + JPEG 回放。只拍 DNG 或关闭胶片模拟时，仍按机身原有方式回放。胶片配方和照片成像不变。

Y.Zhang 已在初代彩色徕卡 M9 上完成 v3.32 实机测试，全部通过。可从原厂 1.216 直接升级，也可使用徕卡官方 1.216 固件恢复。

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- 机身识别出镜头，或你在徕卡原厂菜单中指定了镜头型号后，“写入 EXIF”默认关闭。想改用已登记的资料，手动开启后按 SET。INFO 焦距旁的红色标记表示正在使用手动资料。
- 机身检测到镜头编码变化、镜头卸下或重新开机后，临时覆盖会取消。两支镜头编码相同时请检查开关。无编码或未识别的镜头保留原设置。曝光、镜头校正和徕卡 MakerNote 不变。
- SET 菜单左右键在同一行循环，拨轮仍按顺序切换九格。在“收藏胶片”中选“关闭”下方的“全部胶片”，或在“关闭”上按右键。移动已有收藏会互换位置，重选当前胶片会保留白平衡。
- 优化了压缩和未压缩 DNG 的保存、JPEG 颗粒和滤镜、800T 红晕及写卡流程。画质设置、SD 时钟和缓存容量不变。实际连拍和写卡速度仍取决于拍摄模式和存储卡。

Y.Zhang 已在初代彩色徕卡 M9 上完成 v3.31 实机测试，全部通过。可从原厂 1.216 直接升级，也可使用徕卡官方 1.216 固件恢复。

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**手动登记镜头** · 可保存一组镜头信息，包括品牌、焦距、最大光圈和四位代号。每格可选 A–Z、0–9 或空格。JPEG 和 DNG 均支持写入，默认关闭。 “快速填入”提供六支 CONTAX G 镜头预设，焦距为 16、21、28、35、45 和 90 mm。选 45 mm 后可继续修改，按 SET 保存为 CONTAX G 45mm f/2。

60 款胶片都能选用四种白平衡。换胶片或装入新卷时默认使用 F-AWB。按 SET，打开右上角的“白平衡”即可切换。退卷后恢复装卷前的设置。

- **胶片 AWB** — 取代 v3.22 的 T-AUTO。现在每张照片都根据 M9 的自动白平衡读数调整，不再依赖时钟、ISO 和快门速度。800T、5219 在阴天能减轻蓝偏，在暖光下会保留更多胶片原有色调。
- **原生 AWB** — 使用 M9 的自动白平衡，保留胶片的色彩、反差和颗粒。
- **氛围 AWB** — 多保留一些夕阳的暖意或室内灯光的颜色。
- **胶片固定白平衡** — 9 款钨丝灯胶片固定用 3200 K，其余 51 款用 D55。日光下使用 3200 K 可能明显偏蓝。

关闭胶片后沿用机身白平衡，默认自动。F-AWB 和 A-AWB 的色调融合用于 JPEG 和预览。固定模式还会改变 DNG 元数据中记录的拍摄白平衡。

菜单和 60 款胶片说明新增韩语和巴西葡萄牙语。官网、README 和 22 本带有对应语言菜单截图的手册现覆盖 11 种语言。

Y.Zhang 已在初代彩色徕卡 M9 上完成 v3.30 实机测试，全部通过。可从原厂 1.216 直接升级，也可使用徕卡官方 1.216 固件恢复。

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · 800T、5219 等 9 款钨丝灯胶片新增 T-AUTO，日间根据时间、快门和 ISO 自动切换至机内自动白平衡，夜间保留 3200 K。请先校准机身时间。

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · 菜单和全部 60 款胶片的说明随相机语言切换，胶片型号保留原文。

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · 徕卡 M9 首个公开版本，提供 60 款胶片模拟、24 或 36 张虚拟胶卷及机内 HDR JPEG 直出。

## 更新与反馈

Darkroom 9 会持续开发，不定期发布新版本。想增加哪款胶片，或是拍摄时觉得哪里还不够顺手？欢迎随时在 [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) 提出建议。

## 特别鸣谢

特别感谢 [LiJianle](https://github.com/LiJianle) 开发的 Leica M9 Pro Max v1.3，为 Darkroom 9 奠定了基础。

[完整致谢名单](Legal/CREDITS.md)

## 免责声明 · v3.43

本固件已在我个人使用的徕卡 M9 上经过多次实际拍摄、升级与恢复原厂固件测试，运行稳定。

由于每台相机的硬件状况及使用环境存在差异，我无法保证所有同型号相机均不会遇到问题。

使用者应自行承担刷机及使用风险。在适用法律允许的范围内，作者不承担因安装或使用本固件造成的设备损坏、数据丢失及其他损失。

Darkroom 9 为独立开发的第三方固件，与徕卡官方无隶属关系，也未经徕卡官方认证。

---

**Darkroom 9 · Y.Zhang**

本固件免费向公众提供，仅供个人非商业使用。

[使用条款](Legal/TERMS.md) · [许可声明](LICENSE) · [特别鸣谢](Legal/CREDITS.md) · [全部版本](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
