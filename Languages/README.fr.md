# Darkroom 9

**Firmware personnalisé pour Leica M9, M9-P et M-E (Typ 220)** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Le meilleur firmware alternatif pour Leica M9, M9-P et M-E (Typ 220) et le plus complet à ce jour.**

## v3.43 · Des tonalités plus douces

Les ombres gardent plus de détails, les tons moyens sont moins contrastés et les hautes lumières plus progressives. Les couleurs vives sont plus douces sans perdre le caractère de chaque film. Les 60 films ont été ajustés dans les deux modes argentiques. Le HDF demande moins de calculs. Les données brutes DNG restent intactes.

**Testé sur un Leica M9 par Y.Zhang**


## [↓ Téléchargement recommandé · Dernière version stable](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Pour votre boîtier, choisissez la dernière version stable et le manuel correspondant. · [Site du projet](https://yifanzhang828.github.io/Darkroom-9/fr.html)

**[↓ Télécharger le firmware v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [Vérifier les fichiers](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [Tous les manuels (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · Trois modes de prise de vue · S / DR9　 C / M9　 Retardateur / M9-D

**Les trois boîtiers utilisent le même fichier de firmware.** Y.Zhang a testé la v3.43 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.43 et réinstaller la version officielle 1.216 de Leica.

Le message de mise à jour indique 3.430. Après le redémarrage, le menu du micrologiciel et les métadonnées des photos indiquent 3.43.

### [Guides](#guides) · [Historique des versions](#version-history)

## v3.43 · Trois modes de prise de vue

Le commutateur principal sélectionne le mode. Relâchez le déclencheur et attendez que le voyant d’écriture s’éteigne avant de changer de mode.

- **S  /  Darkroom 9** — Revenez sur S pour reprendre la pellicule au même compteur. En simulation de film et en mode argentique, le réglage fin de la balance des blancs fonctionne avec les quatre options, y compris la valeur fixe du film.
- **C  /  M9** — Menu de style Leica 1.216 et lecture normale. Les deux modes M9 désactivent les effets de film, le décalage BdB supplémentaire et les contraintes de chargement. Le compteur de la pellicule reste inchangé.
- **Retardateur  /  M9-D** — Aucun aperçu automatique ni lecture. PLAY affiche brièvement « M9-D PLAY OFF », puis INFO. Passez sur C pour revoir vos images.
- **MENU  /  Déclenchement** — Dans MENU, choisissez vue par vue, rafale ou retardateur de 2 ou 12 s. Sur S, ouvrez Prise de vue. Dans les deux modes M9, utilisez la quatrième ligne. Le réglage est commun. Au démarrage à froid, retour en vue par vue.

Ces modes fonctionnent dans Darkroom 9. Le changement de mode ne réinstalle pas le micrologiciel Leica.


<details>
<summary>Nouveautés de la v3.32</summary>

Juste après la prise de vue, un zoom pouvait faire disparaître la simulation jusqu’au retour à la vue d’ensemble. Le boîtier utilise désormais l’aperçu traité de la photo affichée. Un cliché pris avec Kodak Tri-X 400 reste en noir et blanc, même en déplaçant la zone agrandie.

<p align="center">
<img width="300" alt="v3.31 · Simulateur M9 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · Simulateur M9 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>Simulateur M9 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

Tant que le voyant d’écriture est allumé, le petit aperçu peut manquer de netteté à fort grossissement. Pour vérifier la mise au point, attendez que le voyant s’éteigne, passez à une autre photo puis revenez au JPEG enregistré.

Cette correction concerne les 60 films en JPEG et DNG + JPEG. La lecture en DNG seul ou sans simulation reste la même. Les profils de film et les images enregistrées ne changent pas.

</details>

<a name="v331-speed"></a>

| Traitement | Gain de vitesse par rapport à la première version interne de Darkroom |
| --- | ---: |
| Mode pellicule · les 38 films | +26,4 % |
| Mode pellicule · 28 films couleur | +24,4 % |
| Mode pellicule · 10 films noir et blanc | +33,3 % |
| DNG compressé seul (8 bits) | +71,0 % |
| DNG non compressé seul (16 bits) | +5,3 % |
| DNG compressé · rafale de 5 vues | +67,7 % |
| DNG non compressé · rafale de 5 vues | +4,8 % |
| DNG compressé + JPEG | +12,7 % |
| DNG non compressé + JPEG | +1,2 % |
| JPEG standard | +1,0 % |
| JPEG HDR (+1 EV) | +1,9 % |

| Simulation de film (mode pellicule) | Gain de vitesse par rapport à la première version interne de Darkroom |
| --- | ---: |
| CineStill 800T | +20,8 % |
| Kodak VISION3 500T 5219 | +23,3 % |
| Kodak VISION3 250D 5207 | +21,9 % |
| Kodak Portra 400 | +22,9 % |
| Kodak Gold 200 | +25,8 % |
| Fujifilm Velvia 50 | +27,6 % |
| Kodak Ektachrome E100 | +28,7 % |
| Kodak Tri-X 400 | +35,9 % |
| RICOH GR Moriyama | +36,6 % |

Chaque nouveau film ou rouleau démarre en AWB film (F-AWB). Appuyez sur SET, puis choisissez la balance des blancs en haut à droite. Sans film, le boîtier reprend son réglage habituel, AWB par défaut.

### Saisie manuelle de l’objectif

`MENU > Prise de vue > EXIF objectif`

Enregistrez un objectif avec sa marque, sa focale, son ouverture maximale et un code de quatre caractères au plus (A–Z, 0–9 ou espaces). L’écriture dans les JPEG et DNG est désactivée par défaut.

Activez « Écrire EXIF ». Sélectionnez le champ ou le caractère avec les touches haut et bas. Modifiez-le avec les touches gauche et droite ou la molette. SET enregistre, MENU annule. Désactiver l’écriture conserve la fiche.

<p>
<img width="300" alt="EXIF objectif · Leica EXIF" src="../docs/menu-fr-lens-auto.png">
<img width="300" alt="Favoris · Tous les films" src="../docs/menu-fr-all-films.png"><br>
<img width="300" alt="Menu principal" src="../docs/menu-fr-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-fr-portra.png"><br>
<img width="300" alt="Menu SET avec CineStill 800T" src="../docs/menu-fr-wb-roll-grid.png">
<img width="300" alt="Balance des blancs" src="../docs/menu-fr-wb-shot.png"><br>
<img width="300" alt="EXIF objectif dans le menu Prise de vue" src="../docs/menu-fr-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 avec code modifiable" src="../docs/menu-fr-lens-code.png">
</p>

Six préréglages CONTAX G sont modifiables (16, 21, 28, 35, 45 et 90 mm). Choisissez 45 mm et validez avec SET pour enregistrer CONTAX G 45mm f/2.

Ouvrez Check-Photo.html dans le dossier extrait pour comparer le JPEG et le DNG d’origine en local, sans envoyer les photos.

**INFO · Meter / EV**  
En mode M, la mesure indique un écart de ±2 IL au maximum. À gauche, la photo sera sous-exposée. Au centre, elle suit la mesure. À droite, elle sera surexposée. « -- » indique une mesure indisponible. En mode A, l’échelle indique la correction d’exposition.

v3.43 · [Installation et utilisation (PDF)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) · [Comparatif des fonctions (PDF)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf)

## v3.43 · 60 simulations de films pour Leica M9, M9-P et M-E (Typ 220)

Les tons chair délicats de la Portra 400, les noirs profonds et le grain marqué de la Tri-X 400, le halo rouge si particulier de la CineStill 800T. Le boîtier restitue ces rendus dès la prise de vue, en JPEG.

**Chaque film a sa propre recette.** De la teinte des ombres au dégradé des hautes lumières, les couleurs, le contraste, la balance des blancs et le gain HDR sont réglés pour chacun des 60 profils. La taille et l’intensité du grain sont calibrées séparément.

Pour retrouver le rendu à 3200 K sous les réverbères, choisissez « BdB fixe du film » avec CineStill 800T ou Kodak VISION3 500T 5219. Les lumières ont un halo rouge avec la 800T et des contours plus nets avec la 5219. Le mode AWB film s’adapte à la lumière.

**Mode pellicule.** Une même recette pour 24 ou 36 poses en JPEG. La lecture attend la fin du rouleau. Le panoramique 21:9 reste accessible à tout moment. Après la dernière vue, le film se rembobine automatiquement.

**Dos dateur.** Imprimez la date et, au choix, l’heure et les minutes. 15 formats et 25 villes au choix. Activez-le même en cours de pellicule. Le choix du fuseau ne modifie pas l’horloge.

**Nouvelle navigation.** La navigation dans les menus a été entièrement repensée pour rendre le boîtier plus facile à utiliser.

## Fonctions

- 60 simulations avec leurs propres couleurs, contraste, balance des blancs et grain. Quatre favoris et affichage du film à la lecture.
- Changer de film à chaque photo ou attendre la fin des 24 ou 36 poses pour revoir ses images.
- JPEG HDR directement dans le boîtier, diffusion des hautes lumières, vignettage et halos rouges du 800T.
- Couleurs du CCD et monochrome, filtres noir et blanc et développement retenu ou poussé de −1 à +2.
- Cinq formats, dos dateur avec indication du fuseau au choix et nouveaux écrans SET et INFO.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Compatibilité et installation

Y.Zhang a testé la v3.43 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.43 et réinstaller la version officielle 1.216 de Leica.

| Boîtier | Compatibilité du firmware | Essais sur boîtier |
|---|---|---|
| Leica M9 (modèle couleur d’origine) | Compatible | v3.43 testée sur le boîtier par l’auteur |
| Leica M9-P | Compatible | Un utilisateur a confirmé la mise à jour vers la v3.30 |
| Leica M-E (Typ 220) | Compatible | Un utilisateur a confirmé l’installation et le fonctionnement |
| Leica M Monochrom | Non pris en charge | — |
| Leica M-E (Typ 240) | Non pris en charge | — |

Un utilisateur a confirmé la mise à jour de son M9-P vers Darkroom 9 v3.30. Un utilisateur a confirmé avoir réussi à installer et à utiliser Darkroom 9 sur son M-E (Typ 220). Le M9-P et le M-E (Typ 220) ont une électronique presque identique à celle du M9 et utilisent exactement le même fichier Leica 1.216. La mise à jour, le démarrage et la restauration ont réussi sur la plateforme commune en simulation. L’installation et la restauration présentent un risque d’échec. Cette analyse exclut le M-E (Typ 240). Le M Monochrom est incompatible.

[Notes de Leica sur la version 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Lisez le comparatif, décompressez le fichier ZIP, sauvegardez vos photos et chargez complètement la batterie. Suivez le guide pour installer le firmware ou revenir à la version Leica.

Vérifiez M9-3_430.UPD avec une copie fiable de Start.html sur l’ordinateur puis sur la carte. En cas d’échec, arrêtez-vous. Éjectez la carte en toute sécurité. Si le fichier M9-3_430.UPD déjà installé correspond à l’empreinte SHA-256 ci-dessous, vous pouvez le conserver sans le réinstaller.

### Revenir à Leica 1.216

Terminez le film et désactivez la simulation et la détection Leica de l’objectif. Dans « EXIF objectif », désactivez l’écriture et effacez la marque, l’ouverture et les quatre caractères. Réglez 50 mm, validez avec SET, choisissez l’anglais et éteignez le boîtier.

[Firmware officiel Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installation et utilisation (PDF · 12)](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf)

**Sauvegardez vos photos et chargez la batterie à fond. Une interruption peut entraîner une perte de données ou empêcher le boîtier de démarrer.**

<details>
<summary>Vérifier les fichiers · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Guides

### v3.43 · Manuels en 11 langues

Pour votre boîtier, choisissez la dernière version stable et le manuel correspondant.

| Langue | Installation | Comparatif |
|---|---|---|
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ Télécharger les 22 manuels · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## Historique des versions

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Des tonalités plus douces

Les ombres gardent plus de détails, les tons moyens sont moins contrastés et les hautes lumières plus progressives. Les couleurs vives sont plus douces sans perdre le caractère de chaque film. Les 60 films ont été ajustés dans les deux modes argentiques. Le HDF demande moins de calculs. Les données brutes DNG restent intactes.

Testé sur un Leica M9 par Y.Zhang

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Impression de la date

Le halo des chiffres reprend celui de Lite V1.10. Le correctif de la bande orange derrière les dates longues reste en place. En fin de liste, choisissez '26 12 27 pour imprimer en grand l’année, le mois et le jour sur deux chiffres, sans heure ni fuseau horaire. Les 15 formats précédents restent disponibles.

Testé sur simulateur M9

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Impression de la date

Les 60 films ont été ajustés dans les deux modes argentiques. Le HDF demande moins de calculs. Les données brutes DNG restent intactes. Le halo autour des chiffres est plus discret. La bande orange qui apparaissait parfois derrière les dates longues a été supprimée.

Testé sur un Leica M9

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · Trois modes de prise de vue

Le commutateur principal sélectionne le mode. Relâchez le déclencheur et attendez que le voyant d’écriture s’éteigne avant de changer de mode.

- **S  /  Darkroom 9** — Revenez sur S pour reprendre la pellicule au même compteur. En simulation de film et en mode argentique, le réglage fin de la balance des blancs fonctionne avec les quatre options, y compris la valeur fixe du film.
- **C  /  M9** — Menu de style Leica 1.216 et lecture normale. Les deux modes M9 désactivent les effets de film, le décalage BdB supplémentaire et les contraintes de chargement. Le compteur de la pellicule reste inchangé.
- **Retardateur  /  M9-D** — Aucun aperçu automatique ni lecture. PLAY affiche brièvement « M9-D PLAY OFF », puis INFO. Passez sur C pour revoir vos images.
- **MENU  /  Déclenchement** — Dans MENU, choisissez vue par vue, rafale ou retardateur de 2 ou 12 s. Sur S, ouvrez Prise de vue. Dans les deux modes M9, utilisez la quatrième ligne. Le réglage est commun. Au démarrage à froid, retour en vue par vue.

Ces modes fonctionnent dans Darkroom 9. Le changement de mode ne réinstalle pas le micrologiciel Leica.

v3.40 testée sur le boîtier par l’auteur · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

Pour Leica M9, M9-P et M-E (Typ 220) · Les trois boîtiers utilisent le même fichier de firmware.

- Avec la v3.32, le rendu du film reste visible quand vous agrandissez la photo ou déplacez le cadre pendant l’écriture sur la carte.
- Tant que le voyant d’écriture est allumé, le petit aperçu peut manquer de netteté à fort grossissement. Pour vérifier la mise au point, attendez que le voyant s’éteigne, passez à une autre photo puis revenez au JPEG enregistré.
- Cette correction concerne les 60 films en JPEG et DNG + JPEG. La lecture en DNG seul ou sans simulation reste la même. Les profils de film et les images enregistrées ne changent pas.

Y.Zhang a testé la v3.32 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.32 et réinstaller la version officielle 1.216 de Leica.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- Si le M9 reconnaît l’objectif ou si vous choisissez un modèle dans le menu Leica, « Écrire EXIF » se désactive par défaut. Pour utiliser votre fiche, activez cette option et appuyez sur SET. Un trait rouge apparaît à côté de la focale dans INFO.
- Le choix est annulé au redémarrage ou dès que le boîtier détecte un autre code ou le retrait de l’objectif. Vérifiez le réglage si deux objectifs ont le même code. Un objectif non reconnu conserve votre préférence. Les corrections, l’exposition et les MakerNotes restent intactes.
- Dans SET, les flèches gauche et droite bouclent sur la ligne. La molette parcourt les neuf cases. Dans les favoris, choisissez « Tous les films » sous la ligne de désactivation ou appuyez à droite sur cette ligne. Déplacer un favori échange deux places. Resélectionner le film en cours conserve la balance des blancs.
- Les calculs ont été allégés pour les DNG compressés et non compressés, le grain et les filtres JPEG, le halo du 800T et les écritures sur carte. La qualité réglée, la fréquence SD et le tampon restent identiques. La cadence dépend de la carte et du mode de prise de vue.

Y.Zhang a testé la v3.31 sur un Leica M9 couleur d’origine. Tous les essais ont réussi. Vous pouvez passer directement de la version Leica 1.216 à la v3.31 et réinstaller la version officielle 1.216 de Leica.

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
