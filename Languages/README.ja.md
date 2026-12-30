# Darkroom 9

**ライカ M9 用カスタムファームウェア** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md)

**ライカ M9 用カスタムファームウェアの最高峰。機能の豊富さも随一です。**

## [↓ ファームウェアをダウンロード v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

800Tや5219など9種類のタングステンフィルムにT-AUTOを追加。日中は撮影条件に応じて自動ホワイトバランスに切り替え、夜間は3200 Kを維持します。カメラの時計を現地時刻に合わせてください。

初代ライカ M9（カラー機）の実機で、純正ファームウェア 1.216 から Darkroom 9 v3.22 に直接更新し、純正 1.216 に戻しました。書き込み、更新、復元はすべて正常に完了し、今回のテストで新たな不具合は見つかりませんでした。

カメラの言語設定に合わせて、メニューと全60種類のフィルムの特徴を表示します。フィルム名は英字表記のままです。

### [マニュアル](#マニュアル) · [リリースノート](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22)

## ライカM9で楽しむ、60種類のフィルムシミュレーション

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

[v3.22 · ↓ 全18冊をダウンロード (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

## アップデートとご意見

Darkroom 9 は今後も開発を続け、不定期にアップデートを公開します。追加してほしいフィルムや操作性の改善案があれば、いつでも [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) にお寄せください。

---

謝辞 [ROIKIMI (LiJianle)](../Legal/CREDITS.md) の Pro Max v1.3 が開発の土台になりました。

私の M9 では導入と復元を確認しましたが、すべての個体での動作は保証できません。更新は自己責任でお願いします。ライカ公認の製品ではありません。

**個人の非営利利用は無料です** · [利用条件](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
