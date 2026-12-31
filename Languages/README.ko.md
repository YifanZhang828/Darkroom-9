# Darkroom 9

**라이카 M9용 커스텀 펌웨어** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · **한국어** · [Português (Brasil)](README.pt-BR.md)

[한국어 웹사이트](https://yifanzhang828.github.io/Darkroom-9/ko.html) · [PDF](https://yifanzhang828.github.io/Darkroom-9/ko.html#manuals) · [버전별 변경 사항](#version-history)

## [↓ 최신 정식 버전 다운로드 권장](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

실제 카메라에서는 최신 정식 펌웨어와 해당 버전의 설명서를 사용하세요.

**[↓ v3.22 펌웨어 다운로드](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

개인의 비상업적 용도에 한해 무료입니다.

## 라이카 M9으로 담는 60가지 필름 색감

**v3.22** · T-AUTO는 800T와 5219 등 텅스텐 필름 9종에 적용됩니다. 촬영 조건이 주간에 해당하면 카메라의 자동 화이트 밸런스를 사용하고, 야간에는 3200 K를 유지합니다. 카메라 시계를 현지 시간으로 맞춰 주세요.

제가 사용하는 초대 컬러 라이카 M9에서 순정 1.216을 Darkroom 9 v3.22로 바로 업데이트한 뒤 다시 1.216으로 복원했습니다. 두 과정 모두 문제없이 끝났으며, 이번 테스트에서 새로운 오류는 발견하지 못했습니다.

## v3.3의 새로운 기능

v3.3 테스트 버전에 한국어와 브라질 포르투갈어가 추가되어 메뉴에서 11개 언어를 선택할 수 있습니다. 필름을 바꾸거나 새 롤을 장전하면 필름 AWB로 시작합니다. SET 화면 오른쪽 위에서 필름 AWB, 기본 AWB, 분위기 AWB, 필름 고정 WB 중 하나를 선택할 수 있습니다. 필름을 끄면 M9의 화이트 밸런스 설정으로 돌아갑니다. 기본값은 자동입니다.

**아래 화면과 설명서는 v3.3 시뮬레이터 테스트 버전용입니다. 실제 카메라에서는 아직 검증하지 않았습니다.**

<p>
<img width="300" alt="메인 메뉴" src="../docs/menu-ko-root.png">
<img width="300" alt="Kodak Portra 400 필름 설명" src="../docs/menu-ko-portra.png"><br>
<img width="300" alt="CineStill 800T 장전 후 SET 화면" src="../docs/menu-ko-wb-roll-grid.png">
<img width="300" alt="화이트 밸런스 4가지" src="../docs/menu-ko-wb-shot.png">
</p>

v3.3 · [설치 및 사용 설명서 (PDF)](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) · [기능 비교 설명서 (PDF)](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) · [설명서 22권 모두 다운로드 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · 현재 정식 버전

Portra 400의 부드러운 피부 톤, Tri-X 400의 깊은 검정과 거친 입자, CineStill 800T 특유의 붉은 빛 번짐까지. Darkroom 9으로 촬영하면 M9이 이 색감과 질감을 JPEG에 바로 담습니다.

**필름마다 다른 레시피를 만들었습니다.** 그림자의 색부터 밝은 부분이 부드럽게 넘어가는 방식까지 60종의 색상, 대비, 화이트 밸런스와 HDR 게인을 개별 조정했습니다. 입자 크기와 강도도 따로 맞췄습니다.

**같은 가로등 아래서도 결과가 달라집니다.** CineStill 800T와 Kodak VISION3 500T는 모두 야간에 3200 K를 유지합니다. 800T에서는 가로등 주변에 붉은 빛이 번지고 VISION3에서는 윤곽이 또렷합니다. HDR 게인도 각각 +1.5 EV와 +1.0 EV입니다.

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

라이카 순정 펌웨어 1.216을 사용하는 **초대 컬러 라이카 M9**을 대상으로 개발했습니다.

| 기종 | v3.22 호환성 | 실기 테스트 |
|---|---|---|
| 초대 컬러 라이카 M9 | 지원 | 직접 업데이트 및 복원 확인 |
| Leica M9-P | 이론상 호환 가능 | 미실시 |
| Leica M-E (Typ 220) | 이론상 호환 가능 | 미실시 |
| Leica M Monochrom | 지원하지 않음 | — |

M9-P와 M-E (Typ 220)는 초대 컬러 M9와 같은 라이카 순정 펌웨어 1.216 파일을 사용합니다. 따라서 v3.22가 별도 수정 없이 작동할 가능성이 있습니다. 두 기종에서 설치, 촬영 및 복원을 직접 확인하기 전까지는 지원 대상에 포함하지 않습니다. M-E (Typ 240)는 별도 기종입니다.

## 설치 방법

1. 아래의 [펌웨어 패키지](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)를 다운로드합니다.
2. 컴퓨터에서 ZIP 파일의 압축을 풉니다.
3. 아래에서 원하는 언어의 설치 및 사용 설명서를 읽어 주세요.
4. 사진을 백업하고 배터리를 완전히 충전한 뒤 업데이트하세요.

순정 라이카 펌웨어로 복원하는 방법도 설치 설명서에 있습니다.

## 설명서

### v3.3 · 11개 언어 설명서

아래 화면과 설명서는 v3.3 시뮬레이터 테스트 버전용입니다. 실제 카메라에서는 아직 검증하지 않았습니다.

| 언어 | 설치 및 사용 | 기능 비교 |
|---|---|---|
| English | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ 설명서 22권 모두 다운로드 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · 현재 정식 버전

카메라에서 메뉴를 한글로 보려면 v3.3이 필요합니다. v3.22 사용자는 영문 화면을 기준으로 아래 설명서를 따라갈 수 있습니다. 처음 사용하신다면 기능 비교표에서 순정 라이카 펌웨어 1.216과의 차이를 먼저 확인하세요. 아래 설명서는 현재 공개된 v3.22용입니다.

| 언어 | 설치 및 사용 | 기능 비교 |
|---|---|---|
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · 전체 설명서 22개 다운로드 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## 버전별 변경 사항

### Darkroom 9 v3.3 · 시뮬레이터 시험판 · 실물 카메라에서는 아직 미검증

필름 60종 모두 화이트 밸런스 모드 네 가지를 지원합니다. 필름을 바꾸거나 새 롤을 장전하면 F-AWB로 시작합니다. SET 화면 오른쪽 위의 화이트 밸런스에서 모드를 바꿀 수 있습니다. 롤을 빼면 이전 설정으로 돌아갑니다.

- **필름 AWB** — v3.22의 T-AUTO를 대체합니다. 시간, ISO, 셔터 속도 대신 매 컷마다 M9이 측정한 화이트 밸런스를 반영합니다. 800T와 5219는 흐린 날 푸른 기를 줄이고 따뜻한 조명 아래에서는 필름 고유의 색감을 더 살립니다.
- **기본 AWB** — M9의 자동 화이트 밸런스를 적용하면서 필름의 색감과 대비, 입자감은 유지합니다.
- **분위기 AWB** — 노을이나 실내 조명의 색감을 더 살립니다.
- **필름 고정 WB** — 텅스텐 필름 9종은 3200 K, 나머지 51종은 D55로 고정합니다. 낮에 3200 K로 촬영하면 푸른 기가 강해질 수 있습니다.

필름을 끄면 M9의 기존 설정으로 돌아갑니다. 기본값은 AWB입니다. F-AWB와 A-AWB의 색조 보정은 JPEG와 미리보기에 적용됩니다. 고정 모드는 DNG 메타데이터에 기록되는 촬영 시 화이트 밸런스도 바꿉니다.

메뉴와 필름 60종 설명에 한국어와 브라질 포르투갈어를 추가했습니다. 웹사이트, README, 해당 언어로 된 화면 예시를 담은 설명서 22권을 11개 언어로 제공합니다.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · T-AUTO는 800T와 5219 등 텅스텐 필름 9종에 적용됩니다. 촬영 조건이 주간에 해당하면 카메라의 자동 화이트 밸런스를 사용하고, 야간에는 3200 K를 유지합니다. 카메라 시계를 현지 시간으로 맞춰 주세요.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · 카메라에서 선택한 언어로 메뉴와 60종의 필름 설명을 표시합니다. 필름 제품명은 원래 표기를 유지합니다.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · 라이카 M9용 첫 공개 버전입니다. 60가지 필름 시뮬레이션과 24장 또는 36장짜리 가상 필름 롤, 카메라 내 HDR JPEG 처리를 지원합니다.

## 자주 묻는 질문

**어떤 기종에서 사용할 수 있나요?**

순정 1.216을 사용하는 초대 컬러 M9만 지원합니다. M9-P와 M-E (Typ 220)는 이론상 호환 가능하지만 실기 테스트를 거치지 않았습니다. M Monochrom은 지원하지 않습니다.

**무료로 사용할 수 있나요?**

개인의 비상업적 용도에 한해 무료입니다. Y.Zhang이 라이카와 별개로 개발했습니다.

**어떤 ZIP 파일을 받으면 되나요?**

펌웨어 파일 [Darkroom-9-v3.22-Firmware.zip](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)의 압축을 풀고 Start.html을 여세요. 업데이트 전에 순정 펌웨어 복원 절차가 포함된 설치 설명서를 읽어 주세요.

**촬영할 때마다 필름을 바꿀 수 있나요?**

한 장 촬영 모드에서는 가능합니다. 롤을 장전한 경우에는 마지막 장까지 촬영하거나 롤을 종료한 뒤 바꾸세요.

## 업데이트 및 의견

Darkroom 9은 계속 개발 중입니다. 추가로 원하는 필름이나 촬영 중 불편했던 점이 있다면 [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues)에 남겨 주세요.

## 감사의 글

Darkroom 9의 기반이 된 Leica M9 Pro Max v1.3을 개발한 [LiJianle](https://github.com/LiJianle)님께 감사드립니다.

[전체 제작 참여자 및 감사의 글](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md)

## 주의 사항

제가 보유한 라이카 M9에서 v3.22 설치와 순정 펌웨어 복원을 직접 테스트했습니다. 다른 모든 기기에서 똑같이 작동한다고 보장할 수는 없습니다.

설치 중 데이터가 손실되거나 카메라가 켜지지 않을 수 있습니다. 설치와 사용은 본인의 책임이며, 법이 허용하는 한도에서 개발자는 기기 손상이나 데이터 손실에 책임을 지지 않습니다.

Darkroom 9은 독립 프로젝트이며 Leica Camera AG와 제휴 관계가 없고 공식 인증을 받지 않았습니다.

---

**Darkroom 9 · Y.Zhang**

개인의 비상업적 용도에 한해 무료입니다.

[이용 약관](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/TERMS.md) · [라이선스](https://github.com/YifanZhang828/Darkroom-9/blob/main/LICENSE) · [제작 참여자](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md) · [모든 릴리스](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
