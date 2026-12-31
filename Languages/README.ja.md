# Darkroom 9

**ライカ M9 用カスタムファームウェア** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**ライカ M9 用カスタムファームウェアの最高峰。機能の豊富さも随一です。**

## [↓ 最新の正式版をダウンロード（推奨）](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

実機には最新の正式版と、同じバージョンのマニュアルをお使いください。 · [日本語サイト](https://yifanzhang828.github.io/Darkroom-9/ja.html)

**[↓ ファームウェアをダウンロード v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [ファイルの照合](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [全マニュアル (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

v3.30 ではレンズ情報の手動登録に対応し、全60種類のフィルムで4通りのホワイトバランスを選べるようになりました。韓国語とポルトガル語（ブラジル）が加わり、メニューは11言語に対応しています。

**開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.30 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。**

更新時は 3.300、本体のバージョン情報は 3.3 と表示されます。どちらも v3.30 を示します。再起動後、「撮影設定」に「レンズEXIF」があることを確認してください。

### [マニュアル](#マニュアル) · [更新履歴](#version-history)

## v3.30 の新機能

フィルムを選び直したり、新しいロールを装填したりすると、フィルム AWB（F-AWB）で始まります。SET 画面の右上から変更できます。フィルムをオフにするとカメラ本来の設定に戻ります。初期値は AWB です。

### レンズ情報の手動登録

`MENU > 撮影設定 > レンズEXIF`

メーカー、焦点距離、開放F値と4文字までのコード（A–Z、0–9、空白）をレンズ1本分保存できます。JPEG と DNG の両方に記録できます。初期設定はオフです。

「EXIF記録」をオンにします。上下キーで項目や文字の位置を選び、左右キーかダイヤルで変更します。SET で保存、MENU でキャンセルします。記録をオフにしても登録内容は残ります。

<p>
<img width="300" alt="メインメニュー" src="../docs/menu-ja-root.png">
<img width="300" alt="Kodak Portra 400 の説明" src="../docs/menu-ja-portra.png"><br>
<img width="300" alt="CineStill 800T 装填時の SET 画面" src="../docs/menu-ja-wb-roll-grid.png">
<img width="300" alt="ホワイトバランスの選択" src="../docs/menu-ja-wb-shot.png"><br>
<img width="300" alt="撮影設定の「レンズEXIF」" src="../docs/menu-ja-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 と編集できるコード" src="../docs/menu-ja-lens-code.png">
</p>

「プリセット」には CONTAX G の 16、21、28、35、45、90 mm を用意しました。45 mm を選ぶと CONTAX G 45mm f/2 と表示されます。内容を確認し、必要に応じて修正して SET で保存します。

コード付きレンズでも標準 EXIF には登録内容が優先されます。ライカの MakerNotes、レンズ補正、撮影時の絞り値には影響しません。レンズ交換時は記録をオフにするか登録内容を変更してください。

同梱の Check-Photo.html で元の JPEG と DNG のレンズ情報を比較できます。写真はパソコンの外部に送信されません。

**INFO · Meter / EV**  
Mでは「測光」に露出のずれを±2 EVの範囲で表示します。赤い印が左なら露出不足、中央なら測光値どおり、右なら露出過多です。「--」は測光値を取得できない状態です。Aでは露出補正量を表示します。

v3.30 · [インストールと使い方 (PDF)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) · [機能比較 (PDF)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf)

## v3.30 · ライカM9で楽しむ、60種類のフィルムシミュレーション

Portra 400の柔らかな肌色、Tri-X 400の深い黒と粗い粒子、CineStill 800Tの赤いハレーション。M9の撮って出しJPEGで楽しめます。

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

開発者の Y.Zhang が初代のカラー版 Leica M9 で v3.30 を実機テストし、全項目で動作を確認しました。純正 1.216 から直接更新でき、ライカ純正の 1.216 を使って元に戻せます。

| 機種 | v3.30 の対応状況 | 実機テスト |
|---|---|---|
| Leica M9（初代カラー版） | 対応 | 直接アップデートと復元を確認済み |
| Leica M9-P | 理論上は互換性あり | 実機での更新成功報告1件（バージョン不明） |
| Leica M-E (Typ 220) | 理論上は互換性あり | 未実施 |
| Leica M Monochrom | 非対応 | — |

M9-P のユーザーから、実機に Darkroom 9 をインストールできたとの報告が1件ありました。インストールしたバージョンは不明です。M9-P での v3.30 の全機能と純正 1.216 への復元は、実機では未確認です。M-E（Typ 220）の実機テスト報告はまだありません。

M9-P と M-E（Typ 220）は M9 とハードウェアがほぼ共通で、純正 1.216 のファイルも同一です。理論上は両機種で v3.30 の全機能が使え、1.216 に復元できると考えています。共通プラットフォームのシミュレーターでは更新、起動、復元のテストに合格しました。開発者の Y.Zhang はどちらも所有しておらず、自身では実機テストを行っていません。書き込みや復元に失敗するリスクがあります。M-E（Typ 240）はこの評価の対象外です。M Monochrom には対応していません。

[ライカ純正 1.216 の更新内容 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

機能比較を読み、ZIP を展開して写真をバックアップし、バッテリーを満充電にしてください。インストールと純正ファームウェアへの復元は手順書に従ってください。

展開後に信頼できる Start.html でパソコンとカードの M9-3_300.UPD を順に照合します。不一致なら中止します。一致を確認してカードを安全に取り出します。

### 純正 1.216 に戻す

復元前にロールを終了し、フィルムと「EXIF記録」をオフにします。メーカー、開放F値、コード4文字を空欄にし、焦点距離を 50 mm に戻して SET で保存します。言語を English に変更して電源を切ります。

[ライカ純正ファームウェア 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [インストールと使い方 (PDF · 12)](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf)

**更新前に写真をバックアップし、バッテリーを満充電にしてください。更新が中断すると、データが失われたりカメラが起動しなくなったりするおそれがあります。**

<details>
<summary>ファイルの照合 · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## マニュアル

### v3.30 · 11言語のマニュアル

実機には最新の正式版と、同じバージョンのマニュアルをお使いください。

| 言語 | インストールと使い方 | 機能比較 |
|---|---|---|
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ 全22冊をまとめてダウンロード · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## 更新履歴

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
