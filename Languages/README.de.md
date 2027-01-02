# Darkroom 9

**Alternative Firmware für Leica M9, M9-P und M-E (Typ 220)** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Deutsch** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Die beste und umfangreichste alternative Firmware, die es derzeit für Leica M9, M9-P und M-E (Typ 220) gibt.**

## v3.43 · Sanftere Tonwerte

Mehr Zeichnung in den Schatten, weniger Kontrast in den Mitteltönen und weichere Übergänge in den Lichtern. Kräftige Farben sind etwas dezenter. Jeder Film behält seinen Charakter. Alle 60 Filme wurden für beide Filmmodi abgestimmt. HDF benötigt weniger Rechenschritte. Die DNG-Rohdaten bleiben unverändert.

**Von Y.Zhang an einer Leica M9 getestet**


## [↓ Empfohlen · Neueste stabile Version herunterladen](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Verwenden Sie an der Kamera die neueste stabile Firmware und das dazugehörige Handbuch. · [Projektseite](https://yifanzhang828.github.io/Darkroom-9/de.html)

**[↓ Firmware herunterladen v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [Dateien prüfen](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [Alle Handbücher (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · Drei Kameramodi · S / DR9　 C / M9　 Selbstauslöser / M9-D

**Alle drei Modelle verwenden dieselbe Firmwaredatei.** Y.Zhang hat v3.43 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

Beim Update erscheint 3.430. Nach dem Neustart steht im Firmwaremenü und in den Metadaten der Fotos 3.43.

### [Handbücher](#handbücher) · [Versionsverlauf](#version-history)

## v3.43 · Drei Kameramodi

Der Hauptschalter wählt den Modus. Vor dem Wechsel den Auslöser loslassen und warten, bis die Schreibanzeige erlischt.

- **S  /  Darkroom 9** — Zurück auf S läuft der angefangene Film beim gleichen Bild weiter. In der Filmsimulation und im Filmkameramodus lässt sich der Weißabgleich in allen vier Einstellungen manuell korrigieren, auch beim festen Filmwert.
- **C  /  M9** — Menü im Stil von Leica 1.216 mit normaler Wiedergabe. Beide M9-Modi umgehen Filmeffekte, zusätzliche WB-Korrektur und Filmsperren. Der Bildzähler des Films bleibt stehen.
- **Selbstauslöser  /  M9-D** — Keine Bildkontrolle oder Wiedergabe. PLAY zeigt kurz „M9-D PLAY OFF“, dann wieder INFO. Für die Wiedergabe auf C wechseln.
- **MENU  /  Aufnahmeart** — Einzelbild, Serie oder Selbstauslöser mit 2 oder 12 s im MENU wählen. Bei S unter Aufnahme, in beiden M9-Modi in Zeile 4. Die Einstellung gilt für alle Modi. Nach einem Kaltstart ist Einzelbild aktiv.

Alle Modi laufen in Darkroom 9. Ein Wechsel installiert keine Leica-Firmware.


<details>
<summary>Neu in v3.32</summary>

Direkt nach der Aufnahme konnte beim Vergrößern das Bild ohne Filmsimulation erscheinen. Erst die Gesamtansicht zeigte wieder den gewählten Look. Die Kamera verwendet jetzt die bearbeitete Vorschau der jeweiligen Aufnahme. Ein Bild mit Kodak Tri-X 400 bleibt auch im Ausschnitt schwarzweiß.

<p align="center">
<img width="300" alt="v3.31 · M9-Simulator · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · M9-Simulator · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>M9-Simulator · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

Solange die Schreibanzeige leuchtet, kann die kleine Vorschau bei starker Vergrößerung unscharf wirken. Zur Schärfekontrolle warten Sie, bis die Anzeige erlischt. Wechseln Sie dann zum nächsten Bild und zurück, um das gespeicherte JPEG zu vergrößern.

Die Änderung gilt für alle 60 Filme bei JPEG und DNG + JPEG. Bei reinen DNG-Aufnahmen oder ausgeschalteter Filmsimulation bleibt die Wiedergabe unverändert. Die Filmprofile und die gespeicherten Bilder bleiben gleich.

</details>

<a name="v331-speed"></a>

| Verarbeitung | Tempogewinn gegenüber der ersten internen Darkroom-Version |
| --- | ---: |
| Filmmodus · alle 38 Filme | +26,4 % |
| Filmmodus · 28 Farbfilme | +24,4 % |
| Filmmodus · 10 Schwarzweißfilme | +33,3 % |
| Nur komprimiertes DNG (8 Bit) | +71,0 % |
| Nur unkomprimiertes DNG (16 Bit) | +5,3 % |
| Komprimiertes DNG · 5 Aufnahmen in Folge | +67,7 % |
| Unkomprimiertes DNG · 5 Aufnahmen in Folge | +4,8 % |
| Komprimiertes DNG + JPEG | +12,7 % |
| Unkomprimiertes DNG + JPEG | +1,2 % |
| Standard-JPEG | +1,0 % |
| HDR-JPEG (+1 EV) | +1,9 % |

| Filmsimulation (Filmmodus) | Tempogewinn gegenüber der ersten internen Darkroom-Version |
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

Jeder neue Film und jede neue Rolle beginnen mit Film-AWB (F-AWB). Drücken Sie SET und wählen Sie oben rechts den Weißabgleich. Ohne Film gilt die bisherige Einstellung der Kamera, standardmäßig AWB.

### Objektivdaten manuell eintragen

`MENU > Aufnahme > Objektiv-EXIF`

Speichern Sie für ein Objektiv Marke, Brennweite, Lichtstärke und ein Kürzel mit bis zu vier Zeichen (A–Z, 0–9 und Leerzeichen). Der Eintrag in JPEG und DNG ist zunächst ausgeschaltet.

Aktivieren Sie den EXIF-Eintrag. Oben und unten wählen das Feld oder die Zeichenposition. Mit links, rechts oder dem Rad ändern Sie den Wert. SET speichert, MENU verwirft die Änderungen. Beim Ausschalten der Funktion bleiben die Daten erhalten.

<p>
<img width="300" alt="Objektiv-EXIF · Leica EXIF" src="../docs/menu-de-lens-auto.png">
<img width="300" alt="Favoriten · Alle Filme" src="../docs/menu-de-all-films.png"><br>
<img width="300" alt="Hauptmenü" src="../docs/menu-de-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-de-portra.png"><br>
<img width="300" alt="SET mit CineStill 800T" src="../docs/menu-de-wb-roll-grid.png">
<img width="300" alt="Weißabgleich" src="../docs/menu-de-wb-shot.png"><br>
<img width="300" alt="Objektiv-EXIF im Aufnahmemenü" src="../docs/menu-de-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 mit editierbarem Kürzel" src="../docs/menu-de-lens-code.png">
</p>

Sechs editierbare Vorlagen für CONTAX G stehen bereit (16, 21, 28, 35, 45 und 90 mm). Wählen Sie 45 mm und drücken Sie SET, um CONTAX G 45mm f/2 zu speichern.

Mit Check-Photo.html aus dem ZIP vergleichen Sie die Daten in JPEG und DNG lokal. Es werden keine Bilder hochgeladen.

**INFO · Meter / EV**  
In M zeigt die Messung die Abweichung bis ±2 EV an. Links bedeutet Unterbelichtung, die Mitte entspricht dem Messwert, rechts liegt Überbelichtung vor. Bei „--“ fehlt ein gültiger Messwert. In A zeigt die Skala die Belichtungskorrektur.

v3.43 · [Installation und Bedienung (PDF)](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) · [Funktionsvergleich (PDF)](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf)

## v3.43 · 60 Filmsimulationen für Leica M9, M9-P und M-E (Typ 220)

Sanfte Hauttöne mit Portra 400, tiefes Schwarz und grobes Korn mit Tri-X 400 oder die roten Lichthöfe des CineStill 800T. Die Kamera speichert den fertigen Look direkt im JPEG.

**Jeder Film hat seine eigene Abstimmung.** Farbe, Kontrast, Weißabgleich und HDR-Verstärkung sind für alle 60 Profile einzeln abgestimmt, bis hin zum Farbton der Schatten und zum Übergang in die Spitzlichter. Korngröße und Kornstärke sind getrennt kalibriert.

Für den gewohnten Farbton bei 3200 K unter Straßenlaternen wählen Sie bei CineStill 800T oder Kodak VISION3 500T 5219 „Fester Film-WB“. Beim 800T glühen Lichter rot, beim 5219 sind die Konturen schärfer. Film-AWB passt sich dem Licht an.

**Filmmodus.** 24 oder 36 Aufnahmen mit derselben Abstimmung, direkt als JPEG. Die Wiedergabe bleibt bis zum Filmende gesperrt. Für Panoramen lässt sich jederzeit auf 21:9 wechseln. Nach dem letzten Bild wird der Film automatisch entladen.

**Datumsrückwand.** Datum und auf Wunsch die Uhrzeit einbelichten. 15 Formate und 25 Städte zur Wahl. Auch mitten im Film ein- und ausschaltbar. Das Zeitzonenkürzel ändert die Kamerauhr nicht.

**Neue Menüführung.** Die Menüführung wurde von Grund auf neu gestaltet und macht die Bedienung der Kamera einfacher.

## Funktionen

- 60 Filmsimulationen mit eigener Farbwiedergabe, eigenem Kontrast, Weißabgleich und Korn. Vier Favoriten und Filmanzeige bei der Wiedergabe.
- Für jedes Bild neu wählen oder einen Film einlegen und erst nach 24 oder 36 Aufnahmen die Bilder ansehen.
- HDR-JPEG direkt aus der Kamera, Lichtstreuung, Vignettierung und rote Lichthöfe bei 800T.
- CCD-Farbe und Monochrom, Schwarzweißfilter und Pull- oder Push-Entwicklung von −1 bis +2.
- Fünf Seitenverhältnisse, Datumsrückwand mit wählbarem Zeitzonenkürzel und neue SET- und INFO-Ansichten.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Kompatibilität und Installation

Y.Zhang hat v3.43 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

| Kamera | Firmware-Kompatibilität | Praxistest an der Kamera |
|---|---|---|
| Leica M9 (ursprüngliches Farbmodell) | Unterstützt | v3.43 vom Entwickler an der Kamera getestet |
| Leica M9-P | Unterstützt | Ein Nutzer hat das Update auf v3.30 bestätigt |
| Leica M-E (Typ 220) | Unterstützt | Ein Nutzer hat Installation und Betrieb bestätigt |
| Leica M Monochrom | Nicht unterstützt | — |
| Leica M-E (Typ 240) | Nicht unterstützt | — |

Ein Nutzer hat das erfolgreiche Update seiner M9-P auf Darkroom 9 v3.30 bestätigt. Ein Nutzer berichtete, dass er Darkroom 9 auf seiner M-E (Typ 220) erfolgreich installiert und verwendet hat. Die M9-P und die M-E (Typ 220) haben fast dieselbe Hardware wie die M9 und verwenden dieselbe Firmware-Datei von Leica für 1.216. Im Simulator der gemeinsamen Plattform waren Update, Start und Wiederherstellung erfolgreich. Installation und Wiederherstellung können fehlschlagen. Diese Einschätzung gilt nicht für die M-E (Typ 240). Die M Monochrom wird nicht unterstützt.

[Leica-Hinweise zu Version 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Zuerst den Funktionsvergleich lesen, die ZIP-Datei entpacken, Fotos sichern und den Akku voll aufladen. Das Handbuch beschreibt die Installation und die Rückkehr zur Leica-Firmware.

Prüfen Sie M9-3_430.UPD nach dem Entpacken und auf der Karte mit einer vertrauenswürdigen Kopie von Start.html. Bei Fehlern abbrechen. Werfen Sie die Karte sicher aus. Stimmt der SHA-256-Wert der bereits installierten Datei M9-3_430.UPD mit dem unten angegebenen überein, ist keine Neuinstallation nötig.

### Zurück zu Leica 1.216

Film beenden, Simulation und Leica-Objektiverkennung ausschalten. Unter „Objektiv-EXIF“ den Eintrag deaktivieren, Marke, Lichtstärke und alle vier Zeichen löschen. 50 mm einstellen, mit SET speichern, Englisch wählen und die Kamera ausschalten.

[Originalfirmware Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installation und Bedienung (PDF · 12)](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf)

**Sichern Sie Ihre Fotos und laden Sie den Akku voll auf. Ein abgebrochenes Update kann zu Datenverlust führen oder den Start der Kamera verhindern.**

<details>
<summary>Dateien prüfen · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Handbücher

### v3.43 · Handbücher in 11 Sprachen

Verwenden Sie an der Kamera die neueste stabile Firmware und das dazugehörige Handbuch.

| Sprache | Installation | Funktionsvergleich |
|---|---|---|
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ Alle 22 Handbücher herunterladen · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## Versionsverlauf

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Sanftere Tonwerte

Mehr Zeichnung in den Schatten, weniger Kontrast in den Mitteltönen und weichere Übergänge in den Lichtern. Kräftige Farben sind etwas dezenter. Jeder Film behält seinen Charakter. Alle 60 Filme wurden für beide Filmmodi abgestimmt. HDF benötigt weniger Rechenschritte. Die DNG-Rohdaten bleiben unverändert.

Von Y.Zhang an einer Leica M9 getestet

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Datumsaufdruck

Die Ziffern leuchten wieder wie bei Lite V1.10. Die Korrektur für den orangefarbenen Streifen bei langen Zeitangaben bleibt erhalten. Am Ende der Formatliste steht '26 12 27 für große, zweistellige Jahres-, Monats- und Tagesangaben ohne Uhrzeit und Zeitzone. Alle 15 bisherigen Formate bleiben verfügbar.

Im M9-Simulator getestet

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Datumsaufdruck

Alle 60 Filme wurden für beide Filmmodi abgestimmt. HDF benötigt weniger Rechenschritte. Die DNG-Rohdaten bleiben unverändert. Der Lichtschein um die Ziffern fällt dezenter aus. Der orangefarbene Streifen hinter langen Datumsangaben wurde entfernt.

An einer Leica M9 getestet

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · Drei Kameramodi

Der Hauptschalter wählt den Modus. Vor dem Wechsel den Auslöser loslassen und warten, bis die Schreibanzeige erlischt.

- **S  /  Darkroom 9** — Zurück auf S läuft der angefangene Film beim gleichen Bild weiter. In der Filmsimulation und im Filmkameramodus lässt sich der Weißabgleich in allen vier Einstellungen manuell korrigieren, auch beim festen Filmwert.
- **C  /  M9** — Menü im Stil von Leica 1.216 mit normaler Wiedergabe. Beide M9-Modi umgehen Filmeffekte, zusätzliche WB-Korrektur und Filmsperren. Der Bildzähler des Films bleibt stehen.
- **Selbstauslöser  /  M9-D** — Keine Bildkontrolle oder Wiedergabe. PLAY zeigt kurz „M9-D PLAY OFF“, dann wieder INFO. Für die Wiedergabe auf C wechseln.
- **MENU  /  Aufnahmeart** — Einzelbild, Serie oder Selbstauslöser mit 2 oder 12 s im MENU wählen. Bei S unter Aufnahme, in beiden M9-Modi in Zeile 4. Die Einstellung gilt für alle Modi. Nach einem Kaltstart ist Einzelbild aktiv.

Alle Modi laufen in Darkroom 9. Ein Wechsel installiert keine Leica-Firmware.

v3.40 vom Entwickler an der Kamera getestet · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

Für Leica M9, M9-P und M-E (Typ 220) · Alle drei Modelle verwenden dieselbe Firmwaredatei.

- Mit v3.32 bleibt die Filmsimulation beim Vergrößern und Verschieben des Bildausschnitts sichtbar, während die Kamera noch speichert.
- Solange die Schreibanzeige leuchtet, kann die kleine Vorschau bei starker Vergrößerung unscharf wirken. Zur Schärfekontrolle warten Sie, bis die Anzeige erlischt. Wechseln Sie dann zum nächsten Bild und zurück, um das gespeicherte JPEG zu vergrößern.
- Die Änderung gilt für alle 60 Filme bei JPEG und DNG + JPEG. Bei reinen DNG-Aufnahmen oder ausgeschalteter Filmsimulation bleibt die Wiedergabe unverändert. Die Filmprofile und die gespeicherten Bilder bleiben gleich.

Y.Zhang hat v3.32 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- Erkennt die M9 ein Objektiv oder wählen Sie ein Modell im Leica-Menü, ist „EXIF-Eintrag“ zunächst aus. Für die eigenen Daten schalten Sie die Funktion ein und drücken SET. In INFO erscheint neben der Brennweite eine rote Markierung.
- Ein erkannter Codewechsel, das erkannte Abnehmen des Objektivs oder ein Neustart hebt die Auswahl auf. Bei gleichem Code prüfen Sie die Einstellung. Für unbekannte Objektive bleibt die gespeicherte Wahl erhalten. Korrektur, Belichtung und MakerNotes bleiben gleich.
- Links und rechts springen am Zeilenende der SET-Anzeige zum anderen Ende. Das Rad durchläuft alle neun Felder. Wählen Sie unter „Aus“ die Zeile „Alle Filme“ oder drücken Sie bei „Aus“ nach rechts. Verschieben tauscht zwei Favoriten. Die erneute Wahl desselben Films behält den Weißabgleich bei.
- Optimiert wurden das Speichern beider DNG-Varianten, JPEG-Korn und Filter, Lichthöfe bei 800T sowie Kartenzugriffe. Bildqualitätseinstellungen, SD-Takt und Puffergröße bleiben gleich. Die Serienbildgeschwindigkeit hängt von Karte und Aufnahmemodus ab.

Y.Zhang hat v3.31 an einer originalen Leica M9 mit Farbsensor getestet. Alle Tests waren erfolgreich. Ein direktes Update von Leica 1.216 und die Rückkehr mit der offiziellen Firmware 1.216 sind möglich.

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
