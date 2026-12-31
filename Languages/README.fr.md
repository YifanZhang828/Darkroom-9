# Darkroom 9

**Firmware personnalisé pour le Leica M9** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Le meilleur firmware alternatif pour le Leica M9 et le plus complet à ce jour.**

## [↓ Téléchargement recommandé · Dernière version stable](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Pour votre boîtier, choisissez la dernière version stable et le manuel correspondant.

**[↓ Télécharger le firmware v3.22](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.22/Darkroom-9-v3.22-Firmware.zip)**

![v3.22 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.22/Darkroom-9-v3.22-Firmware.zip?label=v3.22%20downloads)

Pour neuf films tungstène, dont les 800T et 5219, T-AUTO active la balance des blancs automatique en journée selon les conditions de prise de vue et conserve 3 200 K la nuit. Réglez l’horloge sur l’heure locale.

Sur mon Leica M9 couleur d’origine, je suis passé directement du micrologiciel Leica 1.216 à Darkroom 9 v3.22, puis j’ai réinstallé la version 1.216. Les deux opérations se sont déroulées sans problème. Je n’ai relevé aucun nouveau bug lors de ces essais.

Les menus et les descriptions des 60 films suivent la langue de l’appareil. Les noms des films restent inchangés.

### [Guides](#guides) · [Historique des versions](#version-history)

## Nouveautés de la v3.3

Avec le coréen et le portugais du Brésil, les menus de la version de test sont disponibles en 11 langues. Chaque changement de film ou chargement de pellicule active AWB film. En haut à droite du menu SET, choisissez AWB film, AWB natif, AWB ambiance ou BdB fixe du film. Sans film, le M9 reprend son réglage, automatique par défaut.

**Ces captures et manuels correspondent à la v3.3 sur simulateur. Les essais sur boîtier restent à faire.**

<p>
<img width="300" alt="Menu principal" src="../docs/menu-fr-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-fr-portra.png"><br>
<img width="300" alt="Menu SET avec CineStill 800T" src="../docs/menu-fr-wb-roll-grid.png">
<img width="300" alt="Balance des blancs" src="../docs/menu-fr-wb-shot.png">
</p>

v3.3 · [Installation et utilisation (PDF)](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) · [Comparatif des fonctions (PDF)](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) · [Télécharger les 22 manuels (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

## v3.22 · 60 simulations de films directement dans le Leica M9

Les tons chair délicats de la Portra 400, les noirs profonds et le grain marqué de la Tri-X 400, le halo rouge si particulier de la CineStill 800T. Le M9 restitue ces rendus dès la prise de vue, en JPEG.

**Chaque film a sa propre recette.** De la teinte des ombres au dégradé des hautes lumières, les couleurs, le contraste, la balance des blancs et le gain HDR sont réglés pour chacun des 60 profils. La taille et l’intensité du grain sont calibrées séparément.

À 3 200 K, le même réverbère s’entoure d’un halo rouge avec la CineStill 800T et garde des contours nets avec la Kodak VISION3 500T. Le gain HDR est de +1,5 EV pour la première et de +1,0 EV pour la seconde.

**Mode pellicule.** Une même recette pour 24 ou 36 poses en JPEG. La lecture attend la fin du rouleau. Le panoramique 21:9 reste accessible à tout moment. Après la dernière vue, le film se rembobine automatiquement.

**Dos dateur.** Imprimez la date et, au choix, l’heure et les minutes. 15 formats et 25 villes au choix. Activez-le même en cours de pellicule. Le choix du fuseau ne modifie pas l’horloge.

**Nouvelle navigation.** La navigation dans les menus a été entièrement repensée pour rendre le M9 plus facile à utiliser.

## Fonctions

- 60 simulations avec leurs propres couleurs, contraste, balance des blancs et grain. Quatre favoris et affichage du film à la lecture.
- Changer de film à chaque photo ou attendre la fin des 24 ou 36 poses pour revoir ses images.
- JPEG HDR directement dans le boîtier, diffusion des hautes lumières, vignettage et halos rouges du 800T.
- Couleurs du CCD et monochrome, filtres noir et blanc et développement retenu ou poussé de −1 à +2.
- Cinq formats, dos dateur avec indication du fuseau au choix et nouveaux écrans SET et INFO.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Compatibilité et installation

| Boîtier | Compatibilité avec la v3.22 | Essais sur boîtier |
|---|---|---|
| Leica M9 (modèle couleur d’origine) | Pris en charge | Mise à jour directe et restauration testées avec succès |
| Leica M9-P | Compatibilité théorique | Aucun essai |
| Leica M-E (Typ 220) | Compatibilité théorique | Aucun essai |
| Leica M Monochrom | Non pris en charge | — |

Le M9-P et le M-E (Typ 220) utilisent le même fichier de firmware Leica 1.216 que le M9 d’origine. La v3.22 pourrait donc fonctionner sans modification sur ces deux modèles. L’installation, la prise de vue et le retour à la version 1.216 restent à tester sur les deux boîtiers. Seul le M9 couleur d’origine est pris en charge. Cette évaluation ne concerne pas le M-E (Typ 240).

Lisez le comparatif, décompressez le fichier ZIP, sauvegardez vos photos et chargez complètement la batterie. Suivez le guide pour installer le firmware ou revenir à la version Leica.

## Guides

### v3.3 · Manuels en 11 langues

Ces captures et manuels correspondent à la v3.3 sur simulateur. Les essais sur boîtier restent à faire.

| Langue | Installation | Comparatif |
|---|---|---|
| Français | [Installation et utilisation](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Preview-v3.3/Fran%C3%A7ais/Darkroom-9-v3.3-Feature-Comparison-fr.pdf) |
| English | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/Preview-v3.3/English/Darkroom-9-v3.3-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/Preview-v3.3/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/Preview-v3.3/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.3-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/Preview-v3.3/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.3-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Preview-v3.3/Deutsch/Darkroom-9-v3.3-Feature-Comparison-de.pdf) |
| Italiano | [Installazione e uso](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Preview-v3.3/Italiano/Darkroom-9-v3.3-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Preview-v3.3/Espa%C3%B1ol/Darkroom-9-v3.3-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/Preview-v3.3/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/Darkroom-9-v3.3-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/Preview-v3.3/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.3-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Preview-v3.3/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.3-Feature-Comparison-pt-BR.pdf) |

[v3.3 · ↓ Télécharger les 22 manuels (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Preview-v3.3/Darkroom-9-v3.3-Manuals.zip)

### v3.22 · Version stable actuelle

| Langue | Installation | Comparatif |
|---|---|---|
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.22-Feature-Comparison-fr.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.22-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/简体中文/Darkroom-9-v3.22-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/简体中文/Darkroom-9-v3.22-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/繁體中文/Darkroom-9-v3.22-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/日本語/Darkroom-9-v3.22-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/日本語/Darkroom-9-v3.22-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.22-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.22-Feature-Comparison-de.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.22-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.22-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.22-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.22-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.22-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.22-Feature-Comparison-pt-BR.pdf) |

[v3.22 · ↓ Télécharger les 22 guides (ZIP)](https://github.com/YifanZhang828/Darkroom-9/raw/refs/heads/main/Manuals/Darkroom-9-v3.22-Manuals.zip)

<a name="version-history"></a>

## Historique des versions

### Darkroom 9 v3.3 · Aperçu sur simulateur · Aucun essai sur boîtier à ce jour

Les 60 films proposent quatre modes de balance des blancs. Changer de film ou charger une pellicule active F-AWB. Appuyez sur SET et ouvrez la balance des blancs en haut à droite. Le retrait de la pellicule rétablit le réglage précédent.

- **AWB film** — Remplace le T-AUTO de la v3.22 par une mesure du M9 à chaque vue, sans dépendre de l’heure, des ISO ni de la vitesse. Avec le 800T et le 5219, ce mode atténue la dominante bleue par temps couvert et préserve davantage la teinte du film sous une lumière chaude.
- **AWB natif** — Utilise la balance automatique du M9 tout en gardant les couleurs, le contraste et le grain du film.
- **AWB ambiance** — Conserve davantage la couleur d’un coucher de soleil ou d’un éclairage intérieur.
- **BdB fixe du film** — Fixe la balance à 3200 K pour les neuf films tungstène et à D55 pour les 51 autres. En plein jour, 3200 K peut donner une forte dominante bleue.

Sans film, le M9 reprend son réglage, automatique par défaut. Le mélange F-AWB et A-AWB concerne le JPEG et l’aperçu. Le mode fixe modifie aussi la balance de prise de vue inscrite dans les métadonnées DNG.

Le coréen et le portugais du Brésil rejoignent les menus et les descriptions des 60 films. Le site, les fichiers README et les 22 guides illustrés avec les écrans correspondants couvrent désormais 11 langues.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · Pour neuf films tungstène, dont les 800T et 5219, T-AUTO active la balance des blancs automatique en journée selon les conditions de prise de vue et conserve 3 200 K la nuit. Réglez l’horloge sur l’heure locale.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Les menus et les descriptions des 60 films suivent la langue de l’appareil. Les noms des films restent inchangés.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · Première version publique pour le Leica M9 avec 60 simulations de films, des pellicules virtuelles de 24 ou 36 vues et des JPEG HDR produits par le boîtier.

## Mises à jour et suggestions

Darkroom 9 continue d’évoluer. Les mises à jour paraissent dès qu’elles sont prêtes. Une pellicule à ajouter ou une idée pour faciliter la prise de vue ? Partagez vos suggestions à tout moment sur [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

---

Merci à [ROIKIMI (LiJianle)](../Legal/CREDITS.md) pour Pro Max v1.3, sur lequel repose Darkroom 9.

J’ai testé l’installation et la restauration sur mon M9. Je ne peux garantir le même résultat sur chaque boîtier. Installation à vos risques. Projet indépendant sans affiliation avec Leica.

**Gratuit pour un usage personnel non commercial** · [Conditions d’utilisation](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
