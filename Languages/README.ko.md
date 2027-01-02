# Darkroom 9

**라이카 M9, M9-P, M-E (Typ 220)용 커스텀 펌웨어** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · **한국어** · [Português (Brasil)](README.pt-BR.md)

[한국어 웹사이트](https://yifanzhang828.github.io/Darkroom-9/ko.html) · [PDF](https://yifanzhang828.github.io/Darkroom-9/ko.html#manuals) · [버전별 변경 사항](#version-history)

## v3.43 · 더 부드러운 계조

어두운 부분의 질감을 살리고 중간 톤의 대비를 낮췄습니다. 밝은 부분이 부드럽게 이어지며 각 필름의 개성을 살리면서 강한 색을 조금 줄였습니다. 필름 시뮬레이션과 필름 카메라 모드의 60종을 모두 조정했습니다. HDF 연산량을 줄였으며 DNG 원시 픽셀은 그대로입니다.

**Y.Zhang이 Leica M9 실기 테스트 완료**


## [↓ 최신 정식 버전 다운로드 권장](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

실제 카메라에서는 최신 정식 펌웨어와 해당 버전의 설명서를 사용하세요.

**[↓ v3.43 펌웨어 다운로드](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [파일 검증](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [설명서 전체 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

개인의 비상업적 용도에 한해 무료입니다.

## 라이카 M9, M9-P, M-E (Typ 220)로 즐기는 60가지 필름 시뮬레이션

v3.43 · 세 가지 카메라 모드 · S / DR9　 C / M9　 셀프타이머 / M9-D

**세 기종 모두 같은 펌웨어 파일을 사용합니다.** 개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.43을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다.

업데이트 확인 화면에는 3.430이 표시됩니다. 재시작 후 펌웨어 메뉴와 사진 메타데이터에는 3.43가 표시됩니다.

## v3.43 · 세 가지 카메라 모드

전원 레버로 모드를 선택합니다. 셔터 버튼에서 손을 떼고 기록 표시등이 꺼진 뒤 전환하세요.

- **S  /  Darkroom 9** — S로 돌아오면 촬영 중이던 필름의 컷 수가 그대로 유지됩니다. 필름 시뮬레이션과 필름 카메라 모드에서 필름 고정값을 포함한 네 가지 화이트 밸런스 모두 수동 미세 조정이 가능합니다.
- **C  /  M9** — Leica 1.216 스타일의 메뉴와 일반 재생을 사용합니다. 두 M9 모드 모두 필름 효과, 추가 WB 보정과 필름 장전 제한을 해제하며 필름 컷 수가 줄지 않습니다.
- **셀프타이머  /  M9-D** — 자동 리뷰와 재생이 꺼집니다. PLAY를 누르면 잠시 ‘M9-D PLAY OFF’가 표시된 후 INFO로 돌아갑니다. 사진은 C에서 확인하세요.
- **MENU  /  촬영 방식** — MENU에서 단사, 연사, 2초 또는 12초 셀프타이머를 선택합니다. S에서는 촬영 메뉴, 두 M9 모드에서는 기본 메뉴 네 번째 줄에서 설정합니다. 설정은 공통이며 전원을 완전히 껐다 켜면 단사로 돌아갑니다.

세 모드는 모두 Darkroom 9에서 작동하며 전환해도 Leica 펌웨어를 다시 설치하지 않습니다.


<details>
<summary>v3.32의 새로운 기능</summary>

촬영 직후 사진을 확대하면 전체 화면으로 돌아갈 때까지 필름 효과가 사라지던 문제를 수정했습니다. 이제 해당 사진의 필름 효과가 적용된 미리보기를 사용합니다. Kodak Tri-X 400으로 찍은 사진은 확대 영역을 옮겨도 흑백으로 보입니다.

<p align="center">
<img width="300" alt="v3.31 · M9 시뮬레이터 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · M9 시뮬레이터 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>M9 시뮬레이터 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

쓰기 표시등이 켜져 있는 동안에는 작은 미리보기를 확대하므로 세부가 흐릿해 보일 수 있습니다. 초점을 확인하려면 표시등이 꺼진 뒤 다른 사진으로 이동했다가 저장된 JPEG로 돌아와 다시 확대하세요.

60종의 필름 모두에서 JPEG 및 DNG + JPEG 재생에 적용됩니다. DNG 단독 촬영이나 필름 효과를 끈 사진은 기존 방식으로 재생됩니다. 필름 설정과 저장되는 이미지는 달라지지 않습니다.

</details>

<a name="v331-speed"></a>

| 처리 항목 | Darkroom 최초 내부 버전 대비 처리 속도 향상률 |
| --- | ---: |
| 필름 모드 · 전체 필름 38종 | +26.4% |
| 필름 모드 · 컬러 필름 28종 | +24.4% |
| 필름 모드 · 흑백 필름 10종 | +33.3% |
| 압축 DNG만 저장(8비트) | +71.0% |
| 비압축 DNG만 저장(16비트) | +5.3% |
| 압축 DNG · 5장 연속 촬영 | +67.7% |
| 비압축 DNG · 5장 연속 촬영 | +4.8% |
| 압축 DNG + JPEG | +12.7% |
| 비압축 DNG + JPEG | +1.2% |
| 일반 JPEG | +1.0% |
| HDR JPEG(+1 EV) | +1.9% |

| 필름 모드(필름별) | Darkroom 최초 내부 버전 대비 처리 속도 향상률 |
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

새 필름을 선택하거나 롤을 장전하면 필름 AWB(F-AWB)로 시작합니다. SET 화면 오른쪽 위에서 화이트 밸런스를 바꿀 수 있습니다. 필름을 끄면 카메라의 기존 설정으로 돌아가며 기본값은 AWB입니다.

### 렌즈 정보 수동 등록

`MENU > 촬영 > 렌즈 EXIF`

렌즈 한 개의 제조사, 초점 거리, 최대 조리개와 네 자리 코드(A–Z, 0–9 또는 공백)를 저장합니다. JPEG와 DNG에 기록하며 기본값은 꺼짐입니다.

‘EXIF 기록’을 켭니다. 위아래 버튼으로 항목이나 글자 칸을 고르고 좌우 버튼이나 다이얼로 값을 바꿉니다. SET으로 저장하고 MENU로 취소합니다. 기록을 꺼도 등록 내용은 유지됩니다.

<p>
<img width="300" alt="렌즈 EXIF · Leica EXIF" src="../docs/menu-ko-lens-auto.png">
<img width="300" alt="즐겨찾기 · 전체 필름" src="../docs/menu-ko-all-films.png"><br>
<img width="300" alt="메인 메뉴" src="../docs/menu-ko-root.png">
<img width="300" alt="Kodak Portra 400 필름 설명" src="../docs/menu-ko-portra.png"><br>
<img width="300" alt="CineStill 800T 장전 후 SET 화면" src="../docs/menu-ko-wb-roll-grid.png">
<img width="300" alt="화이트 밸런스 4가지" src="../docs/menu-ko-wb-shot.png"><br>
<img width="300" alt="촬영 메뉴의 렌즈 EXIF" src="../docs/menu-ko-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2와 편집할 수 있는 코드" src="../docs/menu-ko-lens-code.png">
</p>

‘빠른 입력’에는 CONTAX G 16, 21, 28, 35, 45, 90 mm 6종이 있습니다. 45 mm를 고른 다음 필요에 따라 수정하고 SET을 누르면 CONTAX G 45mm f/2로 저장됩니다.

압축을 푼 폴더에서 Check-Photo.html을 열어 원본 JPEG와 DNG를 비교하세요. 사진은 컴퓨터에서만 읽고 업로드하지 않습니다.

**INFO · Meter / EV**  
M 모드의 측광 눈금은 노출 차이를 ±2 EV까지 표시합니다. 빨간 표시가 왼쪽이면 노출 부족, 중앙이면 측광값과 일치, 오른쪽이면 노출 과다입니다. ‘--’는 유효한 값이 없다는 뜻입니다. A 모드에서는 노출 보정값을 표시합니다.

v3.43 · [설치 및 사용 설명서 (PDF)](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) · [기능 비교 설명서 (PDF)](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf)

### v3.43 · 현재 정식 버전

Portra 400의 부드러운 피부 톤, Tri-X 400의 깊은 검정과 거친 입자, CineStill 800T 특유의 붉은 빛 번짐까지. Darkroom 9으로 촬영하면 카메라가 이 색감과 질감을 JPEG에 바로 담습니다.

**필름마다 다른 레시피를 만들었습니다.** 그림자의 색부터 밝은 부분이 부드럽게 넘어가는 방식까지 60종의 색상, 대비, 화이트 밸런스와 HDR 게인을 개별 조정했습니다. 입자 크기와 강도도 따로 맞췄습니다.

가로등 아래에서 원래의 3200 K 색감을 살리려면 CineStill 800T 또는 Kodak VISION3 500T 5219에서 ‘필름 고정 WB’를 선택하세요. 800T는 붉은 빛 번짐이 있고 5219는 윤곽이 선명합니다. 필름 AWB는 빛에 따라 달라집니다.

**필름 모드.** 24장 또는 36장을 선택해 한 롤을 장전합니다. 같은 레시피로 JPEG를 촬영하고 마지막 장을 찍은 뒤 사진을 한꺼번에 확인합니다. 촬영 도중에도 21:9 파노라마로 바꿀 수 있습니다. 마지막 컷을 찍으면 롤이 자동으로 끝납니다.

**날짜 기록.** 날짜와 시간을 사진에 넣을 수 있습니다. 15가지 표시 형식과 25개 도시 및 서머타임 표기를 지원합니다. 롤을 촬영하는 중에도 켜고 끌 수 있으며, 표기를 바꿔도 카메라 시계는 그대로입니다.

**새로 구성한 메뉴.** SET에서 자주 쓰는 설정을 한눈에 보고, MENU에서 촬영과 파일, 화면 설정을 항목별로 조정할 수 있습니다.

## 주요 기능

- **60가지 필름 시뮬레이션** — 컬러 네거티브, 슬라이드, 영화용 필름과 흑백 필름을 고를 수 있습니다.
- **필름 모드** — 24장 또는 36장을 다 촬영한 뒤 사진을 확인합니다.
- **필름별 설정** — 색감, 대비, 입자, 화이트 밸런스, HDR 게인을 필름에 맞게 적용합니다.
- **즐겨찾기** — 자주 쓰는 필름 4종을 등록합니다.
- **HDR JPEG** — 카메라가 직접 처리하며 호환 디스플레이에서 더 풍부한 밝기 표현을 볼 수 있습니다.
- **렌즈 효과** — 하이라이트 확산, 비네팅, 필름별 할레이션을 적용합니다.
- **CineStill 800T** — 밝은 광원 주변의 붉은 할레이션을 재현합니다.
- **Kodak CCD** — 원래의 컬러와 전용 흑백 모드를 제공합니다.
- **필름 현상** — 감감 및 증감 현상을 −1부터 +2까지 조정할 수 있습니다.
- **흑백 필터** — 컬러 필터에 따라 흑백 사진의 명암이 바뀝니다.
- **5가지 화면 비율** — 3:2, 4:3, 1:1, 16:9 및 파노라마 21:9.
- **날짜 기록** — 날짜와 시간 형식, 시간대 표기를 선택할 수 있습니다.
- **조작과 표시** — 빠른 설정과 촬영 정보를 한눈에 확인합니다.
- **필름 정보** — 사진을 재생할 때 촬영에 사용한 필름 이름을 볼 수 있습니다.

## 호환 기종

개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.43을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다.

| 기종 | 펌웨어 호환성 | 실기 테스트 |
|---|---|---|
| 초대 컬러 라이카 M9 | 지원 | 개발자가 v3.43 실기 테스트 완료 |
| Leica M9-P | 지원 | 사용자가 v3.30 업데이트 성공 확인 |
| Leica M-E (Typ 220) | 지원 | 사용자가 설치 및 정상 작동 확인 |
| Leica M Monochrom | 지원하지 않음 | — |
| Leica M-E (Typ 240) | 지원하지 않음 | — |

M9-P 사용자가 실제 카메라에서 Darkroom 9 v3.30 업데이트에 성공했다고 알려 주셨습니다. M-E(Typ 220)에 Darkroom 9 펌웨어를 설치해 사용했다는 후기도 있습니다. M9-P와 M-E(Typ 220)는 M9과 하드웨어가 거의 같고 동일한 Leica 공식 펌웨어 파일 1.216을 사용합니다. 공통 플랫폼 시뮬레이터에서 업데이트, 부팅 및 복원 시험을 모두 통과했습니다. 실제 설치와 복원에는 실패 위험이 있습니다. M-E(Typ 240)는 이 평가에서 제외되며 M Monochrom은 지원하지 않습니다.

[Leica 1.216 공식 안내 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

## 설치 방법

1. 아래의 [펌웨어 패키지](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)를 다운로드합니다.
2. 컴퓨터에서 ZIP 파일의 압축을 풉니다.
3. 아래에서 원하는 언어의 설치 및 사용 설명서를 읽어 주세요.
4. 사진을 백업하고 배터리를 완전히 충전한 뒤 업데이트하세요.

순정 라이카 펌웨어로 복원하는 방법도 설치 설명서에 있습니다.

압축을 푼 뒤 신뢰할 수 있는 Start.html에서 컴퓨터와 카드의 M9-3_430.UPD를 차례로 확인합니다. 검증 실패 시 중지하세요. 확인 후 카드를 안전하게 꺼냅니다. 이미 설치한 M9-3_430.UPD의 SHA-256 값이 아래와 같으면 다시 설치할 필요가 없습니다.

### Leica 1.216으로 복원

필름을 다 찍고 시뮬레이션과 Leica 렌즈 인식을 끕니다. ‘렌즈 EXIF’에서 기록을 끄고 브랜드, 최대 조리개, 코드 네 글자를 지웁니다. 50 mm로 맞춰 SET으로 저장한 뒤 영어를 선택하고 전원을 끕니다.

[Leica 정품 펌웨어 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [설치 및 사용 설명서 (PDF · 12)](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf)

**사진을 백업하고 배터리를 완전히 충전하세요. 업데이트가 중단되면 데이터가 손실되거나 카메라가 켜지지 않을 수 있습니다.**

<details>
<summary>파일 검증 · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## 설명서

### v3.43 · 11개 언어 설명서

실제 카메라에서는 최신 정식 펌웨어와 해당 버전의 설명서를 사용하세요.

| 언어 | 설치 및 사용 | 기능 비교 |
|---|---|---|
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ 설명서 22권 모두 다운로드 · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## 버전별 변경 사항

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 더 부드러운 계조

어두운 부분의 질감을 살리고 중간 톤의 대비를 낮췄습니다. 밝은 부분이 부드럽게 이어지며 각 필름의 개성을 살리면서 강한 색을 조금 줄였습니다. 필름 시뮬레이션과 필름 카메라 모드의 60종을 모두 조정했습니다. HDF 연산량을 줄였으며 DNG 원시 픽셀은 그대로입니다.

Y.Zhang이 Leica M9 실기 테스트 완료

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · 날짜 인쇄

날짜 숫자의 빛 번짐을 Lite V1.10과 동일하게 조정했습니다. 긴 날짜 뒤에 주황색 띠가 나타나던 문제도 수정된 상태로 유지됩니다. 날짜 형식 목록 끝에서 '26 12 27을 선택하면 연·월·일을 두 자리씩 크게 표시합니다. 시간과 시간대는 표시하지 않습니다. 기존 15가지 형식도 그대로 사용할 수 있습니다.

M9 시뮬레이터에서 확인

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · 날짜 인쇄

필름 시뮬레이션과 필름 카메라 모드의 60종을 모두 조정했습니다. HDF 연산량을 줄였으며 DNG 원시 픽셀은 그대로입니다. 숫자 주변의 빛 번짐을 줄이고 긴 날짜 뒤에 주황색 띠가 나타나던 문제를 해결했습니다.

Leica M9 실기 테스트 통과

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · 세 가지 카메라 모드

전원 레버로 모드를 선택합니다. 셔터 버튼에서 손을 떼고 기록 표시등이 꺼진 뒤 전환하세요.

- **S  /  Darkroom 9** — S로 돌아오면 촬영 중이던 필름의 컷 수가 그대로 유지됩니다. 필름 시뮬레이션과 필름 카메라 모드에서 필름 고정값을 포함한 네 가지 화이트 밸런스 모두 수동 미세 조정이 가능합니다.
- **C  /  M9** — Leica 1.216 스타일의 메뉴와 일반 재생을 사용합니다. 두 M9 모드 모두 필름 효과, 추가 WB 보정과 필름 장전 제한을 해제하며 필름 컷 수가 줄지 않습니다.
- **셀프타이머  /  M9-D** — 자동 리뷰와 재생이 꺼집니다. PLAY를 누르면 잠시 ‘M9-D PLAY OFF’가 표시된 후 INFO로 돌아갑니다. 사진은 C에서 확인하세요.
- **MENU  /  촬영 방식** — MENU에서 단사, 연사, 2초 또는 12초 셀프타이머를 선택합니다. S에서는 촬영 메뉴, 두 M9 모드에서는 기본 메뉴 네 번째 줄에서 설정합니다. 설정은 공통이며 전원을 완전히 껐다 켜면 단사로 돌아갑니다.

세 모드는 모두 Darkroom 9에서 작동하며 전환해도 Leica 펌웨어를 다시 설치하지 않습니다.

개발자가 v3.40 실기 테스트 완료 · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

라이카 M9, M9-P, M-E (Typ 220)용 · 세 기종 모두 같은 펌웨어 파일을 사용합니다.

- v3.32에서는 카메라가 사진을 카드에 저장하는 동안 확대하거나 화면을 이동해도 필름 효과가 유지됩니다.
- 쓰기 표시등이 켜져 있는 동안에는 작은 미리보기를 확대하므로 세부가 흐릿해 보일 수 있습니다. 초점을 확인하려면 표시등이 꺼진 뒤 다른 사진으로 이동했다가 저장된 JPEG로 돌아와 다시 확대하세요.
- 60종의 필름 모두에서 JPEG 및 DNG + JPEG 재생에 적용됩니다. DNG 단독 촬영이나 필름 효과를 끈 사진은 기존 방식으로 재생됩니다. 필름 설정과 저장되는 이미지는 달라지지 않습니다.

개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.32을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- M9이 렌즈를 인식하거나 Leica 메뉴에서 모델을 지정하면 ‘EXIF 기록’이 기본으로 꺼집니다. 등록한 정보를 쓰려면 이 옵션을 켜고 SET을 누르세요. INFO 화면의 초점 거리 옆에 빨간 표시가 나타납니다.
- 렌즈 코드 변경이나 분리를 감지하거나 전원을 다시 켜면 수동 지정이 풀립니다. 코드가 같은 렌즈로 바꾼 경우 설정을 확인하세요. 인식되지 않는 렌즈는 이전 설정을 유지합니다. 렌즈 보정, 노출, Leica MakerNote는 그대로입니다.
- SET의 좌우 키는 같은 줄 안에서 순환하며 다이얼은 아홉 칸을 차례로 이동합니다. 즐겨찾기의 ‘끄기’ 아래에서 ‘전체 필름’을 선택하거나 ‘끄기’에서 오른쪽을 누르세요. 등록된 필름을 옮기면 두 위치가 바뀝니다. 같은 필름을 다시 골라도 WB가 유지됩니다.
- 압축 및 비압축 DNG 저장, JPEG 입자와 필터, 800T 할레이션, 카드 기록 과정을 최적화했습니다. 화질 설정, SD 클록, 버퍼 크기는 그대로입니다. 연사 속도는 카드와 촬영 모드에 따라 달라집니다.

개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.31을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다.

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**렌즈 정보 수동 등록** · 렌즈 한 개의 제조사, 초점 거리, 최대 조리개와 네 자리 코드(A–Z, 0–9 또는 공백)를 저장합니다. JPEG와 DNG에 기록하며 기본값은 꺼짐입니다. ‘빠른 입력’에는 CONTAX G 16, 21, 28, 35, 45, 90 mm 6종이 있습니다. 45 mm를 고른 다음 필요에 따라 수정하고 SET을 누르면 CONTAX G 45mm f/2로 저장됩니다.

필름 60종 모두 화이트 밸런스 모드 네 가지를 지원합니다. 필름을 바꾸거나 새 롤을 장전하면 F-AWB로 시작합니다. SET 화면 오른쪽 위의 화이트 밸런스에서 모드를 바꿀 수 있습니다. 롤을 빼면 이전 설정으로 돌아갑니다.

- **필름 AWB** — v3.22의 T-AUTO를 대체합니다. 시간, ISO, 셔터 속도 대신 매 컷마다 M9이 측정한 화이트 밸런스를 반영합니다. 800T와 5219는 흐린 날 푸른 기를 줄이고 따뜻한 조명 아래에서는 필름 고유의 색감을 더 살립니다.
- **기본 AWB** — M9의 자동 화이트 밸런스를 적용하면서 필름의 색감과 대비, 입자감은 유지합니다.
- **분위기 AWB** — 노을이나 실내 조명의 색감을 더 살립니다.
- **필름 고정 WB** — 텅스텐 필름 9종은 3200 K, 나머지 51종은 D55로 고정합니다. 낮에 3200 K로 촬영하면 푸른 기가 강해질 수 있습니다.

필름을 끄면 M9의 기존 설정으로 돌아갑니다. 기본값은 AWB입니다. F-AWB와 A-AWB의 색조 보정은 JPEG와 미리보기에 적용됩니다. 고정 모드는 DNG 메타데이터에 기록되는 촬영 시 화이트 밸런스도 바꿉니다.

메뉴와 필름 60종 설명에 한국어와 브라질 포르투갈어를 추가했습니다. 웹사이트, README, 해당 언어로 된 화면 예시를 담은 설명서 22권을 11개 언어로 제공합니다.

개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.30을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · T-AUTO는 800T와 5219 등 텅스텐 필름 9종에 적용됩니다. 촬영 조건이 주간에 해당하면 카메라의 자동 화이트 밸런스를 사용하고, 야간에는 3200 K를 유지합니다. 카메라 시계를 현지 시간으로 맞춰 주세요.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · 카메라에서 선택한 언어로 메뉴와 60종의 필름 설명을 표시합니다. 필름 제품명은 원래 표기를 유지합니다.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · 라이카 M9용 첫 공개 버전입니다. 60가지 필름 시뮬레이션과 24장 또는 36장짜리 가상 필름 롤, 카메라 내 HDR JPEG 처리를 지원합니다.

## 자주 묻는 질문

**어떤 기종에서 사용할 수 있나요?**

개발자 Y.Zhang이 초대 컬러 Leica M9에서 v3.43을 실기 테스트했으며 모든 항목을 통과했습니다. Leica 정품 1.216에서 바로 업데이트할 수 있고 공식 1.216 파일로 복원할 수 있습니다. M9-P 사용자가 실제 카메라에서 Darkroom 9 v3.30 업데이트에 성공했다고 알려 주셨습니다. M-E(Typ 220)에 Darkroom 9 펌웨어를 설치해 사용했다는 후기도 있습니다. M9-P와 M-E(Typ 220)는 M9과 하드웨어가 거의 같고 동일한 Leica 공식 펌웨어 파일 1.216을 사용합니다. 공통 플랫폼 시뮬레이터에서 업데이트, 부팅 및 복원 시험을 모두 통과했습니다. 실제 설치와 복원에는 실패 위험이 있습니다. M-E(Typ 240)는 이 평가에서 제외되며 M Monochrom은 지원하지 않습니다.

**무료로 사용할 수 있나요?**

개인의 비상업적 용도에 한해 무료입니다. Y.Zhang이 라이카와 별개로 개발했습니다.

**어떤 ZIP 파일을 받으면 되나요?**

펌웨어 파일 [Darkroom-9-v3.43-Firmware.zip](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)의 압축을 풀고 Start.html을 여세요. 업데이트 전에 순정 펌웨어 복원 절차가 포함된 설치 설명서를 읽어 주세요.

**촬영할 때마다 필름을 바꿀 수 있나요?**

한 장 촬영 모드에서는 가능합니다. 롤을 장전한 경우에는 마지막 장까지 촬영하거나 롤을 종료한 뒤 바꾸세요.

## 업데이트 및 의견

Darkroom 9은 계속 개발 중입니다. 추가로 원하는 필름이나 촬영 중 불편했던 점이 있다면 [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues)에 남겨 주세요.

## 감사의 글

Darkroom 9의 기반이 된 Leica M9 Pro Max v1.3을 개발한 [LiJianle](https://github.com/LiJianle)님께 감사드립니다.

[전체 제작 참여자 및 감사의 글](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md)

## 주의 사항

제가 보유한 라이카 M9에서 v3.43의 작동을 직접 확인했습니다. 다른 모든 기기에서 똑같이 작동한다고 보장할 수는 없습니다.

설치 중 데이터가 손실되거나 카메라가 켜지지 않을 수 있습니다. 설치와 사용은 본인의 책임이며, 법이 허용하는 한도에서 개발자는 기기 손상이나 데이터 손실에 책임을 지지 않습니다.

Darkroom 9은 독립 프로젝트이며 Leica Camera AG와 제휴 관계가 없고 공식 인증을 받지 않았습니다.

---

**Darkroom 9 · Y.Zhang**

개인의 비상업적 용도에 한해 무료입니다.

[이용 약관](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/TERMS.md) · [라이선스](https://github.com/YifanZhang828/Darkroom-9/blob/main/LICENSE) · [제작 참여자](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md) · [모든 릴리스](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
