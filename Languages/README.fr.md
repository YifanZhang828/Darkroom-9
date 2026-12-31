# Darkroom 9

**Firmware personnalisé pour le Leica M9** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Le meilleur firmware alternatif pour le Leica M9 et le plus complet à ce jour.**

## [↓ Téléchargement recommandé · Dernière version stable](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Pour votre boîtier, choisissez la dernière version stable et le manuel correspondant. · [Site du projet](https://yifanzhang828.github.io/Darkroom-9/fr.html)

**[↓ Télécharger le firmware v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [Vérifier les fichiers](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [Tous les manuels (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

La v3.30 ajoute la saisie manuelle des données EXIF de l’objectif et quatre modes de balance des blancs pour les 60 films. Le coréen et le portugais du Brésil portent à 11 le nombre de langues des menus.

**Y.Zhang a testé la v3.30 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.30 et réinstaller la version officielle 1.216 de Leica.**

La mise à jour affiche 3.300 et le boîtier affiche 3.3. Les deux indiquent la v3.30. Au redémarrage, vérifiez la présence de « EXIF objectif » dans « Prise de vue ».

### [Guides](#guides) · [Historique des versions](#version-history)

## Nouveautés de la v3.30

Chaque nouveau film ou rouleau démarre en AWB film (F-AWB). Appuyez sur SET, puis choisissez la balance des blancs en haut à droite. Sans film, le M9 reprend son réglage habituel, AWB par défaut.

### Saisie manuelle de l’objectif

`MENU > Prise de vue > EXIF objectif`

Enregistrez un objectif avec sa marque, sa focale, son ouverture maximale et un code de quatre caractères au plus (A–Z, 0–9 ou espaces). L’écriture dans les JPEG et DNG est désactivée par défaut.

Activez « Écrire EXIF ». Sélectionnez le champ ou le caractère avec les touches haut et bas. Modifiez-le avec les touches gauche et droite ou la molette. SET enregistre, MENU annule. Désactiver l’écriture conserve la fiche.

<p>
<img width="300" alt="Menu principal" src="../docs/menu-fr-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-fr-portra.png"><br>
<img width="300" alt="Menu SET avec CineStill 800T" src="../docs/menu-fr-wb-roll-grid.png">
<img width="300" alt="Balance des blancs" src="../docs/menu-fr-wb-shot.png"><br>
<img width="300" alt="EXIF objectif dans le menu Prise de vue" src="../docs/menu-fr-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 avec code modifiable" src="../docs/menu-fr-lens-code.png">
</p>

Six préréglages CONTAX G sont modifiables (16, 21, 28, 35, 45 et 90 mm). Choisissez 45 mm et validez avec SET pour enregistrer CONTAX G 45mm f/2.

Les valeurs saisies priment dans les champs EXIF standard, même avec un objectif codé. Les MakerNotes Leica, la correction optique et l’ouverture de prise de vue restent intactes. À chaque changement d’objectif, modifiez la fiche ou désactivez l’écriture.

Ouvrez Check-Photo.html dans le dossier extrait pour comparer le JPEG et le DNG d’origine en local, sans envoyer les photos.

**INFO · Meter / EV**  
En mode M, la mesure indique un écart de ±2 IL au maximum. À gauche, la photo sera sous-exposée. Au centre, elle suit la mesure. À droite, elle sera surexposée. « -- » indique une mesure indisponible. En mode A, l’échelle indique la correction d’exposition.

v3.30 · [Installation et utilisation (PDF)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) · [Comparatif des fonctions (PDF)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf)

## v3.30 · 60 simulations de films directement dans le Leica M9

Les tons chair délicats de la Portra 400, les noirs profonds et le grain marqué de la Tri-X 400, le halo rouge si particulier de la CineStill 800T. Le M9 restitue ces rendus dès la prise de vue, en JPEG.

**Chaque film a sa propre recette.** De la teinte des ombres au dégradé des hautes lumières, les couleurs, le contraste, la balance des blancs et le gain HDR sont réglés pour chacun des 60 profils. La taille et l’intensité du grain sont calibrées séparément.

Pour retrouver le rendu à 3200 K sous les réverbères, choisissez « BdB fixe du film » avec CineStill 800T ou Kodak VISION3 500T 5219. Les lumières ont un halo rouge avec la 800T et des contours plus nets avec la 5219. Le mode AWB film s’adapte à la lumière.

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

Y.Zhang a testé la v3.30 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.30 et réinstaller la version officielle 1.216 de Leica.

| Boîtier | Compatibilité avec la v3.30 | Essais sur boîtier |
|---|---|---|
| Leica M9 (modèle couleur d’origine) | Pris en charge | Mise à jour directe et restauration testées avec succès |
| Leica M9-P | Compatibilité théorique | Un utilisateur signale une mise à jour réussie (version non précisée) |
| Leica M-E (Typ 220) | Compatibilité théorique | Aucun essai |
| Leica M Monochrom | Non pris en charge | — |

Un utilisateur a signalé avoir installé Darkroom 9 avec succès sur son M9-P, sans préciser la version. Il reste à vérifier sur le M9-P l’ensemble des fonctions de la v3.30 et le retour au firmware Leica 1.216. Nous n’avons encore reçu aucun retour d’essai sur un M-E (Typ 220).

Le M9-P et le M-E (Typ 220) ont une électronique presque identique à celle du M9 et utilisent exactement le même fichier Leica 1.216. Toutes les fonctions de la v3.30 et le retour à la version 1.216 devraient donc être possibles sur les deux modèles. La mise à jour, le démarrage et la restauration ont réussi sur la plateforme commune en simulation. Y.Zhang ne possède aucun de ces deux boîtiers et ne les a pas testés en conditions réelles. L’installation et la restauration présentent un risque d’échec. Cette analyse exclut le M-E (Typ 240). Le M Monochrom est incompatible.

[Notes de Leica sur la version 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Lisez le comparatif, décompressez le fichier ZIP, sauvegardez vos photos et chargez complètement la batterie. Suivez le guide pour installer le firmware ou revenir à la version Leica.

Vérifiez M9-3_300.UPD avec une copie fiable de Start.html sur l’ordinateur puis sur la carte. En cas d’échec, arrêtez-vous. Éjectez la carte en toute sécurité.

### Revenir à Leica 1.216

Terminez le rouleau et désactivez le film et « Écrire EXIF ». Effacez la marque, l’ouverture maximale et les quatre caractères. Réglez la focale sur 50 mm, validez avec SET, choisissez English et éteignez le boîtier.

[Firmware officiel Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installation et utilisation (PDF · 12)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf)

**Sauvegardez vos photos et chargez la batterie à fond. Une interruption peut entraîner une perte de données ou empêcher le boîtier de démarrer.**

<details>
<summary>Vérifier les fichiers · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Guides

### v3.30 · Manuels en 11 langues

Pour votre boîtier, choisissez la dernière version stable et le manuel correspondant.

| Langue | Installation | Comparatif |
|---|---|---|
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ Télécharger les 22 manuels · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## Historique des versions

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Saisie manuelle de l’objectif** · Enregistrez un objectif avec sa marque, sa focale, son ouverture maximale et un code de quatre caractères au plus (A–Z, 0–9 ou espaces). L’écriture dans les JPEG et DNG est désactivée par défaut. Six préréglages CONTAX G sont modifiables (16, 21, 28, 35, 45 et 90 mm). Choisissez 45 mm et validez avec SET pour enregistrer CONTAX G 45mm f/2.

Les 60 films proposent quatre modes de balance des blancs. Changer de film ou charger une pellicule active F-AWB. Appuyez sur SET et ouvrez la balance des blancs en haut à droite. Le retrait de la pellicule rétablit le réglage précédent.

- **AWB film** — Remplace le T-AUTO de la v3.22 par une mesure du M9 à chaque vue, sans dépendre de l’heure, des ISO ni de la vitesse. Avec le 800T et le 5219, ce mode atténue la dominante bleue par temps couvert et préserve davantage la teinte du film sous une lumière chaude.
- **AWB natif** — Utilise la balance automatique du M9 tout en gardant les couleurs, le contraste et le grain du film.
- **AWB ambiance** — Conserve davantage la couleur d’un coucher de soleil ou d’un éclairage intérieur.
- **BdB fixe du film** — Fixe la balance à 3200 K pour les neuf films tungstène et à D55 pour les 51 autres. En plein jour, 3200 K peut donner une forte dominante bleue.

Sans film, le M9 reprend son réglage, automatique par défaut. Le mélange F-AWB et A-AWB concerne le JPEG et l’aperçu. Le mode fixe modifie aussi la balance de prise de vue inscrite dans les métadonnées DNG.

Le coréen et le portugais du Brésil rejoignent les menus et les descriptions des 60 films. Le site, les fichiers README et les 22 guides illustrés avec les écrans correspondants couvrent désormais 11 langues.

Y.Zhang a testé la v3.30 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.30 et réinstaller la version officielle 1.216 de Leica.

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
