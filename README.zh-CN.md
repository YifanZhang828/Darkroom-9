# Darkroom 9

**为徕卡 M9 开发的第三方固件**  
作者 Y.Zhang

[English](README.md) · **简体中文** · [繁體中文](Languages/README.zh-TW.md) · [日本語](Languages/README.ja.md) · [Deutsch](Languages/README.de.md) · [Français](Languages/README.fr.md) · [Italiano](Languages/README.it.md) · [Español](Languages/README.es.md) · [Русский](Languages/README.ru.md) · [한국어](Languages/README.ko.md) · [Português (Brasil)](Languages/README.pt-BR.md)

**这就是目前全网最好、功能最全面的徕卡 M9 第三方固件。**

## [↓ 推荐下载最新正式版](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

真机使用建议下载最新正式版，并选择与固件版本一致的手册。

**[↓ 下载固件 v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

800T、5219 等 9 款钨丝灯胶片新增 T-AUTO，日间根据时间、快门和 ISO 自动切换至机内自动白平衡，夜间保留 3200 K。请先校准机身时间。

我在自己的初代彩色徕卡 M9 上从原厂 1.216 直接升级到 Darkroom 9 v3.22，再恢复到原厂 1.216。刷写、直升和恢复均顺利完成，本次真机测试未发现新 bug。

菜单和全部 60 款胶片的说明随相机语言切换，胶片型号保留原文。

### [使用手册 · 11 种语言](#使用手册)　·　[版本记录](#version-history)

## v3.3 新功能

v3.3 测试版新增韩语和巴西葡萄牙语，菜单现支持 11 种语言。选择胶片模拟或装入新胶卷时，默认使用胶片 AWB。按 SET，在右上角“白平衡”中可选胶片 AWB、原生 AWB、氛围 AWB 和胶片固定白平衡。关闭胶片后恢复机身白平衡，默认自动。

**以下截图和手册对应 v3.3 模拟器测试版，尚未经过真机测试。**

<p>
<img width="300" alt="主菜单" src="docs/menu-zh-CN-root.png">
<img width="300" alt="Kodak Portra 400 胶片说明" src="docs/menu-zh-CN-portra.png"><br>
<img width="300" alt="装入 CineStill 800T 后的快捷菜单" src="docs/menu-zh-CN-wb-roll-grid.png">
<img width="300" alt="四种白平衡模式" src="docs/menu-zh-CN-wb-shot.png">
</p>

v3.3 · [安装使用手册 (PDF)](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) · [功能对照手册 (PDF)](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) · [下载全部 22 本手册 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

## v3.22 · 徕卡 M9，60 款胶片直出

Portra 400 柔和的肤色，Tri-X 400 浓重的黑与粗颗粒，还有 CineStill 800T 标志性的红色光晕。现在，按下快门，M9 就能把这些效果直接写进 JPG。

**每款胶片都有独立配方。** 从暗部的颜色到高光的过渡，Darkroom 9 为 60 款胶片逐一调校了色彩、反差、白平衡和 HDR 增益。颗粒大小和强度分开调整。比如 Portra 400 用的是中等粒径、5 级强度，Tri-X 400 则用粗颗粒、9 级强度。

**同一盏灯，两种夜色。** CineStill 800T 和 Kodak VISION3 500T 夜间都采用 3200 K 白平衡。800T 在亮处泛起红晕，VISION3 则保留利落的灯光轮廓。两款的 HDR 增益也分别设为 +1.5 EV 和 +1.0 EV。

**胶片机模式，装一卷拍到底。** 选好胶片，装上 24 张或 36 张的胶卷。整卷沿用同一套配方，只存 JPG。拍完不会自动回放，按 PLAY 也看不到照片。途中遇到适合拍宽幅的场景，随时切到 21:9。拍满后自动退卷，一次看完整卷。

**复古日期后背。** 把老式胶片机的日期印字带回 M9。15 种格式、25 个城市的时区标记，日期之外还能印上时分。单张和整卷都能随时开关，切换时区标记不改变机身时间。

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

本固件专为搭载柯达 CCD 的初代彩色徕卡 M9 开发，支持从官方固件 1.216 升级。

| 相机型号 | 与 v3.22 的兼容性 | 实机测试 |
|---|---|---|
| Leica M9（初代彩色版） | 支持 | 已通过直升和恢复测试 |
| Leica M9-P | 理论兼容 | 尚未测试 |
| Leica M-E (Typ 220) | 理论兼容 | 尚未测试 |
| Leica M Monochrom | 不支持 | — |

M9-P 和 M-E（Typ 220）与初代彩色 M9 共用徕卡原厂 1.216 固件，因此理论上可以使用同一份 v3.22。两款机型的安装、拍摄和恢复原厂固件均未经过实机测试。目前仅正式支持初代彩色 M9。此判断不适用于 M-E（Typ 240）。

## 如何安装

1. 下载 [Darkroom 9 固件包](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)。
2. 解压下载的 ZIP 文件。
3. 阅读下方对应语言的安装与使用手册。
4. 将相机电池充满，按照手册中的步骤完成升级。

安装手册中同时提供了恢复徕卡原厂固件的方法。

## 使用手册

### v3.3 · 11 种语言的手册

以下截图和手册对应 v3.3 模拟器测试版，尚未经过真机测试。

| 语言 | 安装与使用手册 | 功能对照手册 |
|---|---|---|
| 简体中文 | [下载 PDF](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [下载 PDF](Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| English | [Installation and Use](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Feature Comparison](Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 日本語 | [インストールと使い方](Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [機能比較](Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Funktionsvergleich](Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Confronto delle funzioni](Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Comparativa de funciones](Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Сравнение функций](Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ 下载全部 22 本手册 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · 当前正式版

首次使用 Darkroom 9，建议先阅读《功能对照手册》，了解相比原厂固件 1.216 新增了哪些功能，再阅读《安装与使用手册》。

| 语言 | 安装与使用手册 | 功能对照手册 |
|---|---|---|
| 简体中文 | [下载 PDF](Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [下载 PDF](Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| English | [Installation and Use](Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Feature Comparison](Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 日本語 | [インストールと使い方](Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [機能比較](Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Funktionsvergleich](Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Confronto delle funzioni](Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Comparativa de funciones](Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Сравнение функций](Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · ↓ 一次下载全部 22 份 PDF 手册](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## 版本记录

### Darkroom 9 v3.3 · 模拟器测试版 · 尚未实机验证

60 款胶片都能选用四种白平衡。换胶片或装入新卷时默认使用 F-AWB。按 SET，打开右上角的“白平衡”即可切换。退卷后恢复装卷前的设置。

- **胶片 AWB** — 取代 v3.22 的 T-AUTO。现在每张照片都根据 M9 的自动白平衡读数调整，不再依赖时钟、ISO 和快门速度。800T、5219 在阴天能减轻蓝偏，在暖光下会保留更多胶片原有色调。
- **原生 AWB** — 使用 M9 的自动白平衡，保留胶片的色彩、反差和颗粒。
- **氛围 AWB** — 多保留一些夕阳的暖意或室内灯光的颜色。
- **胶片固定白平衡** — 9 款钨丝灯胶片固定用 3200 K，其余 51 款用 D55。日光下使用 3200 K 可能明显偏蓝。

关闭胶片后沿用机身白平衡，默认自动。F-AWB 和 A-AWB 的色调融合用于 JPEG 和预览。固定模式还会改变 DNG 元数据中记录的拍摄白平衡。

菜单和 60 款胶片说明新增韩语和巴西葡萄牙语。官网、README 和 22 本带有对应语言菜单截图的手册现覆盖 11 种语言。

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · 800T、5219 等 9 款钨丝灯胶片新增 T-AUTO，日间根据时间、快门和 ISO 自动切换至机内自动白平衡，夜间保留 3200 K。请先校准机身时间。

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · 菜单和全部 60 款胶片的说明随相机语言切换，胶片型号保留原文。

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · 徕卡 M9 首个公开版本，提供 60 款胶片模拟、24 或 36 张虚拟胶卷及机内 HDR JPEG 直出。

## 更新与反馈

Darkroom 9 会持续开发，不定期发布新版本。想增加哪款胶片，或是拍摄时觉得哪里还不够顺手？欢迎随时在 [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) 提出建议。

## 特别鸣谢

特别感谢 [LiJianle](https://github.com/LiJianle) 开发的 Leica M9 Pro Max v1.3，为 Darkroom 9 奠定了基础。



[完整致谢名单](Legal/CREDITS.md)

## 免责声明 · v3.22

本固件已在我个人使用的徕卡 M9 上经过多次实际拍摄、升级与恢复原厂固件测试，运行稳定。

由于每台相机的硬件状况及使用环境存在差异，我无法保证所有同型号相机均不会遇到问题。

使用者应自行承担刷机及使用风险。在适用法律允许的范围内，作者不承担因安装或使用本固件造成的设备损坏、数据丢失及其他损失。

Darkroom 9 为独立开发的第三方固件，与徕卡官方无隶属关系，也未经徕卡官方认证。

---

**Darkroom 9 · Y.Zhang**

本固件免费向公众提供，仅供个人非商业使用。

[使用条款](Legal/TERMS.md) · [许可声明](LICENSE) · [特别鸣谢](Legal/CREDITS.md) · [全部版本](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
