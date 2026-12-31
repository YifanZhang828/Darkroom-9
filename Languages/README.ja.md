# Darkroom 9

**ライカ M9 用カスタムファームウェア** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**ライカ M9 用カスタムファームウェアの最高峰。機能の豊富さも随一です。**

## [↓ 最新の正式版をダウンロード（推奨）](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

実機には最新の正式版と、同じバージョンのマニュアルをお使いください。

**[↓ ファームウェアをダウンロード v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

800Tや5219など9種類のタングステンフィルムにT-AUTOを追加。日中は撮影条件に応じて自動ホワイトバランスに切り替え、夜間は3200 Kを維持します。カメラの時計を現地時刻に合わせてください。

初代ライカ M9（カラー機）の実機で、純正ファームウェア 1.216 から Darkroom 9 v3.22 に直接更新し、純正 1.216 に戻しました。書き込み、更新、復元はすべて正常に完了し、今回のテストで新たな不具合は見つかりませんでした。

カメラの言語設定に合わせて、メニューと全60種類のフィルムの特徴を表示します。フィルム名は英字表記のままです。

### [マニュアル](#マニュアル) · [更新履歴](#version-history)

## v3.3 の新機能

v3.3 試験版では韓国語とポルトガル語（ブラジル）が加わり、メニューが11言語に対応しました。フィルムの選択時と装填時は「フィルム AWB」が初期設定です。SET 画面の右上から「フィルム AWB」「標準 AWB」「雰囲気優先 AWB」「フィルム固定 WB」を選べます。フィルムをオフにすると本体の設定に戻ります。初期設定はオートです。

**以下は実機での検証前の v3.3 シミュレーター試験版の画面とマニュアルです。**

<p>
<img width="300" alt="メインメニュー" src="../docs/menu-ja-root.png">
<img width="300" alt="Kodak Portra 400 の説明" src="../docs/menu-ja-portra.png"><br>
<img width="300" alt="CineStill 800T 装填時の SET 画面" src="../docs/menu-ja-wb-roll-grid.png">
<img width="300" alt="ホワイトバランスの選択" src="../docs/menu-ja-wb-shot.png">
</p>

v3.3 · [インストールと使い方 (PDF)](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) · [機能比較 (PDF)](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) · [全22冊をまとめてダウンロード (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

## v3.22 · ライカM9で楽しむ、60種類のフィルムシミュレーション

Portra 400の柔らかな肌色、Tri-X 400の深い黒と粗い粒子、CineStill 800Tの赤いハレーション。M9の撮って出しJPEGで楽しめます。

**60種類それぞれに専用の設定。** シャドウの色味からハイライトの階調まで、色、コントラスト、ホワイトバランス、HDRゲインを銘柄ごとに調整。粒子の大きさと強さも個別に設定しました。

CineStill 800TとKodak VISION3 500Tは夜間どちらも3200 K。街灯の周りに赤い光がにじむ800Tに対し、VISION3は輪郭をくっきりと描きます。HDRゲインは順に+1.5 EV、+1.0 EVです。

**フィルムモード。** 24枚撮りか36枚撮りを選ぶと、一本を通して同じ設定でJPEGを記録。撮影中は自動再生もPLAYもオフ。途中で21:9のパノラマにも切り替えられます。最後の一枚を撮ると自動で巻き戻し、全カットを再生できます。

**デートバック。** 懐かしい日付の写し込みを15種類の書式と25都市の時差表記で。時刻も分単位で追加でき、一本の途中でもオン・オフは自由。表示を変えても本体の時計は変わりません。

**メニュー操作。** 操作の流れを一から見直し、より直感的で使いやすいメニューにしました。

[開発者の記事をnoteで読む ― Leica M9に60種類のフィルムシミュレーションを。](https://note.com/novel_clover9351/n/ne63b966fbb41)

## 主な機能

- 色調、コントラスト、ホワイトバランス、粒状感の異なる60種類。お気に入りは4つまで登録でき、再生時にフィルム名を確認できます。
- 1枚ごとに切り替えるか、24枚または36枚を撮り終えるまで再生を封じて撮影できます。
- カメラ内での HDR JPEG 生成、ハイライトの拡散、周辺減光、800T 特有の赤いハレーション。
- CCD 本来の色とモノクロ、白黒用フィルター、減感・増感現像（−1〜+2）。
- 5種類の縦横比、タイムゾーン表記を選べるデートバック、新しい SET・INFO 画面。

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## 対応機種とインストール

| 機種 | v3.22 の対応状況 | 実機テスト |
|---|---|---|
| Leica M9（初代カラー版） | 対応 | 直接アップデートと復元を確認済み |
| Leica M9-P | 理論上は互換性あり | 未実施 |
| Leica M-E (Typ 220) | 理論上は互換性あり | 未実施 |
| Leica M Monochrom | 非対応 | — |

M9-P と M-E（Typ 220）は初代カラー版 M9 と同じライカ純正ファームウェア 1.216 を使用しているため、v3.22 をそのまま使える可能性があります。両機種とも、インストール、撮影、純正ファームウェアへの復元は実機で確認していません。現在の対応機種は初代カラー版 M9 のみです。M-E（Typ 240）はこの評価の対象外です。

機能比較を読み、ZIP を展開して写真をバックアップし、バッテリーを満充電にしてください。インストールと純正ファームウェアへの復元は手順書に従ってください。

## マニュアル

### v3.3 · 11言語のマニュアル

以下は実機での検証前の v3.3 シミュレーター試験版の画面とマニュアルです。

| 言語 | インストールと使い方 | 機能比較 |
|---|---|---|
| 日本語 | [インストールと使い方](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| English | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ 全22冊をまとめてダウンロード (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · 現行の正式版

| 言語 | インストールと使い方 | 機能比較 |
|---|---|---|
| 日本語 | [インストールと使い方](../Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · ↓ 全22冊をダウンロード (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## 更新履歴

### Darkroom 9 v3.3 · シミュレーター試験版 · 実機では未検証

全60銘柄で4種類のホワイトバランスを選べます。フィルムを変更したときや新しいロールを装填したときは F-AWB で始まります。SET 画面右上の WB で切り替えます。ロールを取り出すと元の設定に戻ります。

- **フィルム AWB** — v3.22 の T-AUTO に代わり、時刻や ISO、シャッター速度に頼らず、撮影ごとに M9 の自動測定値を使います。800T や 5219 では曇天の青かぶりを抑え、暖色の照明下ではフィルム本来の色味をより多く残します。
- **標準 AWB** — M9 のオート WB を使い、フィルムの発色やコントラスト、粒状感はそのまま生かします。
- **雰囲気優先 AWB** — 夕焼けや室内照明の色をより多く残します。
- **フィルム固定 WB** — タングステンタイプの9銘柄は 3200 K、ほかの51銘柄は D55 に固定します。日中に 3200 K を使うと強く青みがかることがあります。

フィルムをオフにすると本体の設定に戻ります。初期設定はオートです。F-AWB と A-AWB の色の調整は JPEG とプレビューに適用されます。固定 WB は DNG に記録される撮影時の WB も変えます。

メニューと全60銘柄の説明に韓国語とポルトガル語（ブラジル）を追加しました。ウェブサイト、README、各言語の画面例を収録した計22冊のマニュアルを11言語で用意しました。

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · 800Tや5219など9種類のタングステンフィルムにT-AUTOを追加。日中は撮影条件に応じて自動ホワイトバランスに切り替え、夜間は3200 Kを維持します。カメラの時計を現地時刻に合わせてください。

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · カメラの言語設定に合わせて、メニューと全60種類のフィルムの特徴を表示します。フィルム名は英字表記のままです。

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · ライカM9向けの初回公開版。60種類のフィルムシミュレーション、24枚撮りと36枚撮りの仮想フィルム、カメラ内でのHDR JPEG生成に対応。

## アップデートとご意見

Darkroom 9 は今後も開発を続け、不定期にアップデートを公開します。追加してほしいフィルムや操作性の改善案があれば、いつでも [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) にお寄せください。

---

謝辞 [ROIKIMI (LiJianle)](../Legal/CREDITS.md) の Pro Max v1.3 が開発の土台になりました。

私の M9 では導入と復元を確認しましたが、すべての個体での動作は保証できません。更新は自己責任でお願いします。ライカ公認の製品ではありません。

**個人の非営利利用は無料です** · [利用条件](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
