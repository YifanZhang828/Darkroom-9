# Darkroom 9

**ライカ M9・M9-P・M-E（Typ 220）用カスタムファームウェア** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**ライカ M9・M9-P・M-E（Typ 220） 用カスタムファームウェアの最高峰。機能の豊富さも随一です。**

## v3.43 · より柔らかな階調

暗部の質感を残し、中間調のコントラストを抑えました。ハイライトはより滑らかに、鮮やかな色は少し控えめに仕上げ、各フィルムの個性を残しました。 フィルムシミュレーションとフィルムカメラモードの全60種類を調整しました。HDF の演算量を削減し、DNG の RAW 画素値は変更していません。

**Y.Zhang が Leica M9 の実機で動作確認済み**


## [↓ 最新の正式版をダウンロード（推奨）](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

実機には最新の正式版と、同じバージョンのマニュアルをお使いください。 · [日本語サイト](https://yifanzhang828.github.io/Darkroom-9/ja.html)

**[↓ ファームウェアをダウンロード v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [ファイルの照合](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [全マニュアル (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · 3つのカメラモード · S / DR9　 C / M9　 セルフタイマー / M9-D

**3機種とも同じファームウェアファイルを使用します。** 開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.43 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

更新時の確認画面には 3.430 と表示されます。再起動後のファームウェア情報と写真のメタデータには 3.43 と表示されます。

### [マニュアル](#マニュアル) · [更新履歴](#version-history)

## v3.43 · 3つのカメラモード

電源レバーで切り替えます。シャッターから指を離し、書き込みランプが消えてから操作してください。

- **S  /  Darkroom 9** — S に戻すと撮影途中のフィルムを同じ枚数から再開できます。フィルムシミュレーションとフィルムカメラモードでは、フィルム固定を含む4種類のホワイトバランスすべてで微調整ができます。
- **C  /  M9** — メニューの配色と選択枠はライカ 1.216 風で、通常どおり再生できます。両方の M9 モードでフィルム効果、追加の WB 微調整、装填の制限が無効になり、残り枚数も減りません。
- **セルフタイマー  /  M9-D** — 自動レビューと再生を停止します。PLAY を押すと「M9-D PLAY OFF」と短く表示して INFO に戻ります。再生は C で行えます。
- **MENU  /  撮影方法** — MENU で単写、連写、セルフタイマー（2秒・12秒）を選びます。S では撮影メニュー、両 M9 モードではメインメニューの4行目です。設定は共通で、電源を入れ直すと単写に戻ります。

すべて Darkroom 9 内のモードです。切り替えても純正ファームウェアは再インストールされません。


<details>
<summary>v3.32 の新機能</summary>

撮影直後に拡大すると、全体表示に戻すまでフィルムの効果が消えることがありました。拡大中も表示位置を動かすときも、そのコマの仕上がりを反映したプレビューを使います。Kodak Tri-X 400 で撮った写真は、拡大してもモノクロのままです。

<p align="center">
<img width="300" alt="v3.31 · M9 シミュレーター · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · M9 シミュレーター · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>M9 シミュレーター · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

書き込みランプの点灯中は小さなプレビューを拡大するため、細部がぼやけて見えることがあります。ピントを確認するときは、ランプが消えてから別のコマに送り、元のコマに戻って保存済みの JPEG を拡大してください。

全60種類のフィルムで、JPEG と DNG + JPEG の再生に対応します。DNG のみで撮影した場合やフィルムをオフにした場合の再生方法、フィルムの設定、保存される画像は従来どおりです。

</details>

<a name="v331-speed"></a>

| 処理内容 | Darkroom の最初の内部テスト版からの高速化率 |
| --- | ---: |
| フィルムモード · 全38種 | +26.4% |
| フィルムモード · カラー28種 | +24.4% |
| フィルムモード · モノクロ10種 | +33.3% |
| 圧縮DNGのみ（8ビット） | +71.0% |
| 非圧縮DNGのみ（16ビット） | +5.3% |
| 圧縮DNG · 5コマ連写 | +67.7% |
| 非圧縮DNG · 5コマ連写 | +4.8% |
| 圧縮DNG + JPEG | +12.7% |
| 非圧縮DNG + JPEG | +1.2% |
| 通常のJPEG | +1.0% |
| HDR JPEG（+1 EV） | +1.9% |

| フィルムシミュレーション（フィルムモード） | Darkroom の最初の内部テスト版からの高速化率 |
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

フィルムを選び直したり、新しいロールを装填したりすると、フィルム AWB（F-AWB）で始まります。SET 画面の右上から変更できます。フィルムをオフにするとカメラ本来の設定に戻ります。初期値は AWB です。

### レンズ情報の手動登録

`MENU > 撮影設定 > レンズEXIF`

メーカー、焦点距離、開放F値と4文字までのコード（A–Z、0–9、空白）をレンズ1本分保存できます。JPEG と DNG の両方に記録できます。初期設定はオフです。

「EXIF記録」をオンにします。上下キーで項目や文字の位置を選び、左右キーかダイヤルで変更します。SET で保存、MENU でキャンセルします。記録をオフにしても登録内容は残ります。

<p>
<img width="300" alt="レンズEXIF · Leica EXIF" src="../docs/menu-ja-lens-auto.png">
<img width="300" alt="お気に入り · 全フィルム" src="../docs/menu-ja-all-films.png"><br>
<img width="300" alt="メインメニュー" src="../docs/menu-ja-root.png">
<img width="300" alt="Kodak Portra 400 の説明" src="../docs/menu-ja-portra.png"><br>
<img width="300" alt="CineStill 800T 装填時の SET 画面" src="../docs/menu-ja-wb-roll-grid.png">
<img width="300" alt="ホワイトバランスの選択" src="../docs/menu-ja-wb-shot.png"><br>
<img width="300" alt="撮影設定の「レンズEXIF」" src="../docs/menu-ja-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 と編集できるコード" src="../docs/menu-ja-lens-code.png">
</p>

「プリセット」には CONTAX G の 16、21、28、35、45、90 mm を用意しました。45 mm を選ぶと CONTAX G 45mm f/2 と表示されます。内容を確認し、必要に応じて修正して SET で保存します。

同梱の Check-Photo.html で元の JPEG と DNG のレンズ情報を比較できます。写真はパソコンの外部に送信されません。

**INFO · Meter / EV**  
Mでは「測光」に露出のずれを±2 EVの範囲で表示します。赤い印が左なら露出不足、中央なら測光値どおり、右なら露出過多です。「--」は測光値を取得できない状態です。Aでは露出補正量を表示します。

v3.43 · [インストールと使い方 (PDF)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) · [機能比較 (PDF)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf)

## v3.43 · ライカ M9・M9-P・M-E（Typ 220）で楽しむ60種類のフィルムシミュレーション

Portra 400の柔らかな肌色、Tri-X 400の深い黒と粗い粒子、CineStill 800Tの赤いハレーション。カメラの撮って出しJPEGで楽しめます。

**60種類それぞれに専用の設定。** シャドウの色味からハイライトの階調まで、色、コントラスト、ホワイトバランス、HDRゲインを銘柄ごとに調整。粒子の大きさと強さも個別に設定しました。

街灯の下で従来の 3200 K の色合いを楽しむには、CineStill 800T や Kodak VISION3 500T 5219 で「フィルム固定 WB」を選びます。800T は光源の周囲に赤いにじみが出て、5219 は輪郭がくっきり残ります。フィルム AWB は光に合わせて調整します。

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

開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.43 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

| 機種 | ファームウェアの対応状況 | 実機テスト |
|---|---|---|
| Leica M9（初代カラー版） | 対応 | 開発者が v3.43 を実機で確認 |
| Leica M9-P | 対応 | ユーザーが v3.30 への更新に成功 |
| Leica M-E (Typ 220) | 対応 | ユーザーがインストールと動作を確認 |
| Leica M Monochrom | 非対応 | — |
| Leica M-E (Typ 240) | 非対応 | — |

M9-P のユーザーから、実機で Darkroom 9 v3.30 への更新に成功したとの報告がありました。M-E（Typ 220）でも、Darkroom 9 をインストールして実際に使えたとの報告がありました。M9-P と M-E（Typ 220）は M9 とハードウェアがほぼ共通で、純正 1.216 のファイルも同一です。共通プラットフォームのシミュレーターでは更新、起動、復元のテストに合格しました。書き込みや復元に失敗するリスクがあります。M-E（Typ 240）はこの評価の対象外です。M Monochrom には対応していません。

[ライカ純正 1.216 の更新内容 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

機能比較を読み、ZIP を展開して写真をバックアップし、バッテリーを満充電にしてください。インストールと純正ファームウェアへの復元は手順書に従ってください。

展開後に信頼できる Start.html でパソコンとカードの M9-3_430.UPD を順に照合します。不一致なら中止します。一致を確認してカードを安全に取り出します。 インストール済みの M9-3_430.UPD が下記の SHA-256 と一致する場合、再インストールは不要です。

### 純正 1.216 に戻す

フィルムを撮り切り、シミュレーションと純正のレンズ検出をオフにします。「レンズEXIF」で記録をオフにし、メーカー、開放 F 値、コード 4 文字を消去します。50 mm に設定し SET で保存後、表示を英語にして電源を切ります。

[ライカ純正ファームウェア 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [インストールと使い方 (PDF · 12)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf)

**更新前に写真をバックアップし、バッテリーを満充電にしてください。更新が中断すると、データが失われたりカメラが起動しなくなったりするおそれがあります。**

<details>
<summary>ファイルの照合 · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## マニュアル

### v3.43 · 11言語のマニュアル

実機には最新の正式版と、同じバージョンのマニュアルをお使いください。

| 言語 | インストールと使い方 | 機能比較 |
|---|---|---|
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ 全22冊をまとめてダウンロード · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## 更新履歴

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · より柔らかな階調

暗部の質感を残し、中間調のコントラストを抑えました。ハイライトはより滑らかに、鮮やかな色は少し控えめに仕上げ、各フィルムの個性を残しました。 フィルムシミュレーションとフィルムカメラモードの全60種類を調整しました。HDF の演算量を削減し、DNG の RAW 画素値は変更していません。

Y.Zhang が Leica M9 の実機で動作確認済み

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · 日付の写し込み

日付の光り方を Lite V1.10 に合わせました。長い日時の背後にオレンジ色の帯が出る問題は引き続き修正済みです。 日付形式の末尾で '26 12 27 を選ぶと、年・月・日を各2桁の大きな数字で写し込みます。時刻とタイムゾーンは入りません。従来の15種類も選べます。

M9 シミュレーターで動作確認済み

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 日付の写し込み

フィルムシミュレーションとフィルムカメラモードの全60種類を調整しました。HDF の演算量を削減し、DNG の RAW 画素値は変更していません。 数字の周りのにじみを抑え、桁数が多いときに背景にオレンジ色の帯が出る不具合を修正しました。

Leica M9 実機で動作確認済み

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · 3つのカメラモード

電源レバーで切り替えます。シャッターから指を離し、書き込みランプが消えてから操作してください。

- **S  /  Darkroom 9** — S に戻すと撮影途中のフィルムを同じ枚数から再開できます。フィルムシミュレーションとフィルムカメラモードでは、フィルム固定を含む4種類のホワイトバランスすべてで微調整ができます。
- **C  /  M9** — メニューの配色と選択枠はライカ 1.216 風で、通常どおり再生できます。両方の M9 モードでフィルム効果、追加の WB 微調整、装填の制限が無効になり、残り枚数も減りません。
- **セルフタイマー  /  M9-D** — 自動レビューと再生を停止します。PLAY を押すと「M9-D PLAY OFF」と短く表示して INFO に戻ります。再生は C で行えます。
- **MENU  /  撮影方法** — MENU で単写、連写、セルフタイマー（2秒・12秒）を選びます。S では撮影メニュー、両 M9 モードではメインメニューの4行目です。設定は共通で、電源を入れ直すと単写に戻ります。

すべて Darkroom 9 内のモードです。切り替えても純正ファームウェアは再インストールされません。

開発者が v3.40 を実機で確認 · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

ライカ M9・M9-P・M-E（Typ 220）用 · 3機種とも同じファームウェアファイルを使用します。

- v3.32では、カードへの書き込み中に再生画面を拡大すると、フィルムの効果が消えることがある不具合を修正しました。
- 書き込みランプの点灯中は小さなプレビューを拡大するため、細部がぼやけて見えることがあります。ピントを確認するときは、ランプが消えてから別のコマに送り、元のコマに戻って保存済みの JPEG を拡大してください。
- 全60種類のフィルムで、JPEG と DNG + JPEG の再生に対応します。DNG のみで撮影した場合やフィルムをオフにした場合の再生方法、フィルムの設定、保存される画像は従来どおりです。

開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.32 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- M9 がレンズを認識するか、純正メニューでレンズを指定すると、「EXIF記録」はオフになります。登録した情報を使うにはオンにして SET で確定します。INFO の焦点距離の横に赤い印が付きます。
- レンズのコード変更や取り外しを検知したとき、または再起動時に手動指定が解除されます。同じコードのレンズに交換したときは設定をご確認ください。未認識のレンズでは保存済みの設定が有効です。レンズ補正、露出、MakerNote は変わりません。
- SET の左右キーは同じ行の両端で循環し、ダイヤルは従来どおり 9 項目を順に移動します。「お気に入り」のオフの下にある「全フィルム」を選ぶか、オフで右を押します。登録済みのフィルムを移動すると位置が入れ替わります。同じフィルムを選び直しても WB は変わりません。
- 圧縮・非圧縮 DNG の保存、JPEG の粒状感やフィルター、800T のハレーション、カード書き込みの処理を効率化しました。画質設定、SD のクロック、バッファー容量は従来どおりです。連写速度はカードと撮影モードによって変わります。

開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.31 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**レンズ情報の手動登録** · メーカー、焦点距離、開放F値と4文字までのコード（A–Z、0–9、空白）をレンズ1本分保存できます。JPEG と DNG の両方に記録できます。初期設定はオフです。 「プリセット」には CONTAX G の 16、21、28、35、45、90 mm を用意しました。45 mm を選ぶと CONTAX G 45mm f/2 と表示されます。内容を確認し、必要に応じて修正して SET で保存します。

全60銘柄で4種類のホワイトバランスを選べます。フィルムを変更したときや新しいロールを装填したときは F-AWB で始まります。SET 画面右上の WB で切り替えます。ロールを取り出すと元の設定に戻ります。

- **フィルム AWB** — v3.22 の T-AUTO に代わり、時刻や ISO、シャッター速度に頼らず、撮影ごとに M9 の自動測定値を使います。800T や 5219 では曇天の青かぶりを抑え、暖色の照明下ではフィルム本来の色味をより多く残します。
- **標準 AWB** — M9 のオート WB を使い、フィルムの発色やコントラスト、粒状感はそのまま生かします。
- **雰囲気優先 AWB** — 夕焼けや室内照明の色をより多く残します。
- **フィルム固定 WB** — タングステンタイプの9銘柄は 3200 K、ほかの51銘柄は D55 に固定します。日中に 3200 K を使うと強く青みがかることがあります。

フィルムをオフにすると本体の設定に戻ります。初期設定はオートです。F-AWB と A-AWB の色の調整は JPEG とプレビューに適用されます。固定 WB は DNG に記録される撮影時の WB も変えます。

メニューと全60銘柄の説明に韓国語とポルトガル語（ブラジル）を追加しました。ウェブサイト、README、各言語の画面例を収録した計22冊のマニュアルを11言語で用意しました。

開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.30 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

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
