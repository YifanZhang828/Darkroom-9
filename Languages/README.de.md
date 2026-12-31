# Darkroom 9

**Alternative Firmware für die Leica M9** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Deutsch** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Die beste und umfangreichste alternative Firmware, die es derzeit für die Leica M9 gibt.**

## [↓ Empfohlen · Neueste stabile Version herunterladen](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Verwenden Sie an der Kamera die neueste stabile Firmware und das dazugehörige Handbuch. · [Projektseite](https://yifanzhang828.github.io/Darkroom-9/de.html)

**[↓ Firmware herunterladen v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [Dateien prüfen](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [Alle Handbücher (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

Mit v3.30 lassen sich Objektivdaten von Hand eintragen und vier Weißabgleichsmodi für alle 60 Filme wählen. Mit Koreanisch und brasilianischem Portugiesisch stehen jetzt elf Menüsprachen zur Verfügung.

**Y.Zhang hat v3.30 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.**

Das Update zeigt 3.300 an, das Kameramenü 3.3. Beides steht für v3.30. Prüfen Sie nach dem Neustart unter „Aufnahme“, ob „Objektiv-EXIF“ vorhanden ist.

### [Handbücher](#handbücher) · [Versionsverlauf](#version-history)

## Neu in v3.30

Jeder neue Film und jede neue Rolle beginnen mit Film-AWB (F-AWB). Drücken Sie SET und wählen Sie oben rechts den Weißabgleich. Ohne Film gilt die bisherige Einstellung der M9, standardmäßig AWB.

### Objektivdaten manuell eintragen

`MENU > Aufnahme > Objektiv-EXIF`

Speichern Sie für ein Objektiv Marke, Brennweite, Lichtstärke und ein Kürzel mit bis zu vier Zeichen (A–Z, 0–9 und Leerzeichen). Der Eintrag in JPEG und DNG ist zunächst ausgeschaltet.

Aktivieren Sie den EXIF-Eintrag. Oben und unten wählen das Feld oder die Zeichenposition. Mit links, rechts oder dem Rad ändern Sie den Wert. SET speichert, MENU verwirft die Änderungen. Beim Ausschalten der Funktion bleiben die Daten erhalten.

<p>
<img width="300" alt="Hauptmenü" src="../docs/menu-de-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-de-portra.png"><br>
<img width="300" alt="SET mit CineStill 800T" src="../docs/menu-de-wb-roll-grid.png">
<img width="300" alt="Weißabgleich" src="../docs/menu-de-wb-shot.png"><br>
<img width="300" alt="Objektiv-EXIF im Aufnahmemenü" src="../docs/menu-de-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 mit editierbarem Kürzel" src="../docs/menu-de-lens-code.png">
</p>

Sechs editierbare Vorlagen für CONTAX G stehen bereit (16, 21, 28, 35, 45 und 90 mm). Wählen Sie 45 mm und drücken Sie SET, um CONTAX G 45mm f/2 zu speichern.

Die Eingabe hat auch bei codierten Objektiven Vorrang in den Standard-EXIF-Feldern. Leica MakerNotes, Objektivkorrektur und Aufnahmeblende bleiben unverändert. Beim Objektivwechsel den Eintrag anpassen oder ausschalten.

Mit Check-Photo.html aus dem ZIP vergleichen Sie die Daten in JPEG und DNG lokal. Es werden keine Bilder hochgeladen.

**INFO · Meter / EV**  
In M zeigt die Messung die Abweichung bis ±2 EV an. Links bedeutet Unterbelichtung, die Mitte entspricht dem Messwert, rechts liegt Überbelichtung vor. Bei „--“ fehlt ein gültiger Messwert. In A zeigt die Skala die Belichtungskorrektur.

v3.30 · [Installation und Bedienung (PDF)](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) · [Funktionsvergleich (PDF)](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf)

## v3.30 · 60 Filmsimulationen direkt aus der Leica M9

Sanfte Hauttöne mit Portra 400, tiefes Schwarz und grobes Korn mit Tri-X 400 oder die roten Lichthöfe des CineStill 800T. Die M9 speichert den fertigen Look direkt im JPEG.

**Jeder Film hat seine eigene Abstimmung.** Farbe, Kontrast, Weißabgleich und HDR-Verstärkung sind für alle 60 Profile einzeln abgestimmt, bis hin zum Farbton der Schatten und zum Übergang in die Spitzlichter. Korngröße und Kornstärke sind getrennt kalibriert.

Für den gewohnten Farbton bei 3200 K unter Straßenlaternen wählen Sie bei CineStill 800T oder Kodak VISION3 500T 5219 „Fester Film-WB“. Beim 800T glühen Lichter rot, beim 5219 sind die Konturen schärfer. Film-AWB passt sich dem Licht an.

**Filmmodus.** 24 oder 36 Aufnahmen mit derselben Abstimmung, direkt als JPEG. Die Wiedergabe bleibt bis zum Filmende gesperrt. Für Panoramen lässt sich jederzeit auf 21:9 wechseln. Nach dem letzten Bild wird der Film automatisch entladen.

**Datumsrückwand.** Datum und auf Wunsch die Uhrzeit einbelichten. 15 Formate und 25 Städte zur Wahl. Auch mitten im Film ein- und ausschaltbar. Das Zeitzonenkürzel ändert die Kamerauhr nicht.

**Neue Menüführung.** Die Menüführung wurde von Grund auf neu gestaltet und macht die Bedienung der M9 einfacher.

## Funktionen

- 60 Filmsimulationen mit eigener Farbwiedergabe, eigenem Kontrast, Weißabgleich und Korn. Vier Favoriten und Filmanzeige bei der Wiedergabe.
- Für jedes Bild neu wählen oder einen Film einlegen und erst nach 24 oder 36 Aufnahmen die Bilder ansehen.
- HDR-JPEG direkt aus der Kamera, Lichtstreuung, Vignettierung und rote Lichthöfe bei 800T.
- CCD-Farbe und Monochrom, Schwarzweißfilter und Pull- oder Push-Entwicklung von −1 bis +2.
- Fünf Seitenverhältnisse, Datumsrückwand mit wählbarem Zeitzonenkürzel und neue SET- und INFO-Ansichten.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Kompatibilität und Installation

Y.Zhang hat v3.30 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

| Kamera | Kompatibilität mit v3.30 | Praxistest an der Kamera |
|---|---|---|
| Leica M9 (ursprüngliches Farbmodell) | Unterstützt | Direktes Update und Wiederherstellung erfolgreich getestet |
| Leica M9-P | Theoretisch kompatibel | Ein Nutzer meldet ein erfolgreiches Update (Version unbekannt) |
| Leica M-E (Typ 220) | Theoretisch kompatibel | Noch nicht getestet |
| Leica M Monochrom | Nicht unterstützt | — |

Ein Nutzer hat nach eigenen Angaben Darkroom 9 auf seiner M9-P erfolgreich installiert. Die Version hat er nicht angegeben. Ob alle Funktionen von v3.30 auf der M9-P verfügbar sind und sich Leica 1.216 wiederherstellen lässt, ist noch offen. Zur M-E (Typ 220) liegen uns noch keine Praxistests vor.

Die M9-P und die M-E (Typ 220) haben fast dieselbe Hardware wie die M9 und verwenden dieselbe Firmware-Datei von Leica für 1.216. Beide dürften alle Funktionen von v3.30 unterstützen und sich auf 1.216 zurücksetzen lassen. Im Simulator der gemeinsamen Plattform waren Update, Start und Wiederherstellung erfolgreich. Y.Zhang besitzt keines der beiden Modelle und konnte sie nicht an realen Kameras testen. Installation und Wiederherstellung können fehlschlagen. Diese Einschätzung gilt nicht für die M-E (Typ 240). Die M Monochrom wird nicht unterstützt.

[Leica-Hinweise zu Version 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Zuerst den Funktionsvergleich lesen, die ZIP-Datei entpacken, Fotos sichern und den Akku voll aufladen. Das Handbuch beschreibt die Installation und die Rückkehr zur Leica-Firmware.

Prüfen Sie M9-3_300.UPD nach dem Entpacken und auf der Karte mit einer vertrauenswürdigen Kopie von Start.html. Bei Fehlern abbrechen. Werfen Sie die Karte sicher aus.

### Zurück zu Leica 1.216

Beenden Sie die Rolle und schalten Sie Film und EXIF-Eintrag aus. Löschen Sie Marke, Lichtstärke und alle vier Zeichen. Stellen Sie 50 mm ein, speichern Sie mit SET, wählen Sie English und schalten Sie die Kamera aus.

[Originalfirmware Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installation und Bedienung (PDF · 12)](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf)

**Sichern Sie Ihre Fotos und laden Sie den Akku voll auf. Ein abgebrochenes Update kann zu Datenverlust führen oder den Start der Kamera verhindern.**

<details>
<summary>Dateien prüfen · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Handbücher

### v3.30 · Handbücher in 11 Sprachen

Verwenden Sie an der Kamera die neueste stabile Firmware und das dazugehörige Handbuch.

| Sprache | Installation | Funktionsvergleich |
|---|---|---|
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ Alle 22 Handbücher herunterladen · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## Versionsverlauf

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Objektivdaten manuell eintragen** · Speichern Sie für ein Objektiv Marke, Brennweite, Lichtstärke und ein Kürzel mit bis zu vier Zeichen (A–Z, 0–9 und Leerzeichen). Der Eintrag in JPEG und DNG ist zunächst ausgeschaltet. Sechs editierbare Vorlagen für CONTAX G stehen bereit (16, 21, 28, 35, 45 und 90 mm). Wählen Sie 45 mm und drücken Sie SET, um CONTAX G 45mm f/2 zu speichern.

Für alle 60 Filme stehen vier Weißabgleichsmodi zur Wahl. Nach einem Filmwechsel oder dem Einlegen einer neuen Rolle ist F-AWB aktiv. Drücken Sie SET und wählen Sie oben rechts den Weißabgleich. Nach dem Entnehmen der Rolle gilt wieder die vorherige Einstellung.

- **Film-AWB** — Ersetzt T-AUTO aus v3.22 und nutzt für jedes Bild den Messwert der M9, unabhängig von Uhrzeit, ISO und Verschlusszeit. Bei 800T und 5219 fällt der Blaustich an trüben Tagen schwächer aus. Unter warmem Licht bleibt mehr vom Farbcharakter des Films erhalten.
- **M9-AWB** — Verwendet den automatischen Weißabgleich der M9. Farben, Kontrast und Korn des Films bleiben erhalten.
- **AWB mit Lichtstimmung** — Bewahrt mehr von der Farbe des Abendlichts oder der Raumbeleuchtung.
- **Fester Film-WB** — Neun Kunstlichtfilme verwenden 3200 K, die übrigen 51 D55. Bei Tageslicht können 3200 K einen starken Blaustich verursachen.

Ohne Film gilt die Einstellung der M9, ab Werk Automatik. F-AWB und A-AWB mischen die Farbe für JPEG und Vorschau. Der feste Weißabgleich ändert auch den in den DNG-Metadaten gespeicherten Aufnahmewert.

Koreanisch und brasilianisches Portugiesisch ergänzen die Menüs und alle 60 Filmbeschreibungen. Website, README und 22 Handbücher mit passenden Menübildern stehen jetzt in elf Sprachen zur Verfügung.

Y.Zhang hat v3.30 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · T-AUTO schaltet bei neun Kunstlichtfilmen wie 800T und 5219 je nach Aufnahmebedingungen tagsüber auf automatischen Weißabgleich um. Nachts bleiben 3200 K erhalten. Bitte die Kamerauhr auf Ortszeit stellen.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Menüs und Beschreibungen aller 60 Filme folgen der Kamerasprache. Die Filmnamen bleiben im Original.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · Erste öffentliche Version für die Leica M9 mit 60 Filmsimulationen, virtuellen Filmen für 24 oder 36 Aufnahmen und HDR-JPEGs direkt aus der Kamera.

## Updates und Feedback

Darkroom 9 wird laufend weiterentwickelt. Updates erscheinen, sobald sie fertig sind. Wünsche für neue Filme und Ideen zur Bedienung sind auf [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues) jederzeit willkommen.

---

Dank an [ROIKIMI (LiJianle)](../Legal/CREDITS.md) für Pro Max v1.3, die Grundlage von Darkroom 9.

Installation und Wiederherstellung habe ich an meiner M9 getestet. Für andere Kameras kann ich keine Garantie geben. Nutzung auf eigenes Risiko. Unabhängiges Projekt ohne offizielle Unterstützung durch Leica.

**Kostenlos für private, nicht gewerbliche Nutzung** · [Nutzungsbedingungen](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
