# Darkroom 9

**Firmware personalizzato per Leica M9, M9-P e M-E (Typ 220)** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**Il miglior firmware alternativo per Leica M9, M9-P e M-E (Typ 220) e il più completo oggi disponibile.**

## v3.43 · Toni più morbidi

Più dettagli nelle ombre, meno contrasto nei mezzitoni e passaggi più graduali nelle alte luci. I colori vivaci sono più tenui e ogni pellicola conserva il suo carattere. Tutte le 60 pellicole sono state riviste in entrambe le modalità pellicola. HDF richiede meno calcoli. I dati grezzi DNG restano invariati.

**Provato su una Leica M9 da Y.Zhang**


## [↓ Download consigliato · Ultima versione stabile](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Per la fotocamera scarica l’ultima versione stabile e il manuale corrispondente. · [Sito del progetto](https://yifanzhang828.github.io/Darkroom-9/it.html)

**[↓ Scarica il firmware v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [Verifica dei file](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [Tutti i manuali (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · Tre modalità della fotocamera · S / DR9　 C / M9　 Autoscatto / M9-D

**Le tre fotocamere usano lo stesso file del firmware.** Y.Zhang ha provato la v3.43 su una Leica M9 originale a colori. Tutte le prove sono riuscite. Si può aggiornare direttamente da Leica 1.216 e ripristinare la versione 1.216 con il file ufficiale Leica.

La schermata di aggiornamento indica 3.430. Dopo il riavvio, il menu del firmware e i metadati delle foto indicano 3.43.

### [Manuali](#manuali) · [Cronologia delle versioni](#version-history)

## v3.43 · Tre modalità della fotocamera

Seleziona la modalità con la leva di accensione. Prima di cambiarla, rilascia il pulsante di scatto e attendi che la spia di scrittura si spenga.

- **S  /  Darkroom 9** — Torna su S per riprendere il rullino dallo stesso fotogramma. Nella simulazione pellicola e in modalità analogica puoi regolare manualmente il bilanciamento del bianco con tutte e quattro le opzioni, anche quella fissa della pellicola.
- **C  /  M9** — Menu in stile Leica 1.216 e riproduzione normale. Entrambe le modalità M9 escludono gli effetti pellicola, la correzione WB aggiuntiva e i vincoli del rullino. Il contatore non avanza.
- **Autoscatto  /  M9-D** — Anteprima automatica e riproduzione disattivate. PLAY mostra brevemente «M9-D PLAY OFF» e torna a INFO. Per rivedere le foto passa a C.
- **MENU  /  Modo di scatto** — In MENU scegli scatto singolo, raffica o autoscatto da 2 o 12 s. Su S apri il menu di ripresa. Nelle modalità M9 usa la quarta riga. Il valore è condiviso. Dopo l’avvio a freddo si torna allo scatto singolo.

Le tre modalità funzionano in Darkroom 9. Il cambio non reinstalla il firmware Leica.


<details>
<summary>Novità della v3.32</summary>

Subito dopo lo scatto, ingrandendo la foto si poteva perdere l’effetto della pellicola fino al ritorno alla vista intera. La fotocamera ora usa l’anteprima elaborata di quello scatto. Una foto con Kodak Tri-X 400 rimane in bianco e nero anche spostando l’area ingrandita.

<p align="center">
<img width="300" alt="v3.31 · Simulatore M9 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · Simulatore M9 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>Simulatore M9 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

Finché la spia di scrittura è accesa, la piccola anteprima può apparire poco nitida a forti ingrandimenti. Per controllare la messa a fuoco, attendere che la spia si spenga, passare a un’altra foto e tornare al JPEG salvato.

La correzione vale per tutte le 60 pellicole in JPEG e DNG + JPEG. La riproduzione in solo DNG o senza simulazione resta invariata. I profili delle pellicole e le immagini salvate non cambiano.

</details>

<a name="v331-speed"></a>

| Elaborazione | Aumento di velocità rispetto alla prima versione interna di Darkroom |
| --- | ---: |
| Modalità rullino · tutte le 38 pellicole | +26,4% |
| Modalità rullino · 28 pellicole a colori | +24,4% |
| Modalità rullino · 10 pellicole in bianco e nero | +33,3% |
| Solo DNG compresso (8 bit) | +71,0% |
| Solo DNG non compresso (16 bit) | +5,3% |
| DNG compresso · raffica di 5 scatti | +67,7% |
| DNG non compresso · raffica di 5 scatti | +4,8% |
| DNG compresso + JPEG | +12,7% |
| DNG non compresso + JPEG | +1,2% |
| JPEG standard | +1,0% |
| JPEG HDR (+1 EV) | +1,9% |

| Simulazione pellicola (modalità rullino) | Aumento di velocità rispetto alla prima versione interna di Darkroom |
| --- | ---: |
| CineStill 800T | +20,8% |
| Kodak VISION3 500T 5219 | +23,3% |
| Kodak VISION3 250D 5207 | +21,9% |
| Kodak Portra 400 | +22,9% |
| Kodak Gold 200 | +25,8% |
| Fujifilm Velvia 50 | +27,6% |
| Kodak Ektachrome E100 | +28,7% |
| Kodak Tri-X 400 | +35,9% |
| RICOH GR Moriyama | +36,6% |

Ogni nuova pellicola o nuovo rullino parte con AWB pellicola (F-AWB). Premi SET e scegli il bilanciamento del bianco in alto a destra. Disattivando la pellicola, la fotocamera torna alla sua impostazione, di norma AWB.

### Registrare un obiettivo a mano

`MENU > Ripresa > EXIF obiettivo`

Puoi memorizzare un obiettivo con marca, focale, apertura massima e un codice di quattro caratteri al massimo (A–Z, 0–9 o spazi). La scrittura in JPEG e DNG è disattivata di default.

Attiva «Scrivi EXIF». Seleziona il campo o il carattere con i tasti su e giù. Modifica con destra, sinistra o la ghiera. SET salva, MENU annulla. Se disattivi la scrittura, i dati restano memorizzati.

<p>
<img width="300" alt="EXIF obiettivo · Leica EXIF" src="../docs/menu-it-lens-auto.png">
<img width="300" alt="Preferiti · Tutte le pellicole" src="../docs/menu-it-all-films.png"><br>
<img width="300" alt="Menu principale" src="../docs/menu-it-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-it-portra.png"><br>
<img width="300" alt="SET con CineStill 800T" src="../docs/menu-it-wb-roll-grid.png">
<img width="300" alt="Bilanciamento del bianco" src="../docs/menu-it-wb-shot.png"><br>
<img width="300" alt="EXIF obiettivo nel menu Ripresa" src="../docs/menu-it-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 con codice modificabile" src="../docs/menu-it-lens-code.png">
</p>

I sei profili CONTAX G sono modificabili (16, 21, 28, 35, 45 e 90 mm). Scegli 45 mm e premi SET per salvare CONTAX G 45mm f/2.

Apri Check-Photo.html dalla cartella estratta per confrontare JPEG e DNG originali sul computer. Le foto non vengono caricate online.

**INFO · Meter / EV**  
In M la scala mostra lo scarto fino a ±2 EV. A sinistra indica sottoesposizione, al centro corrisponde alla lettura e a destra indica sovraesposizione. «--» indica che manca una lettura valida. In A si vede la compensazione dell’esposizione.

v3.43 · [Installazione e uso (PDF)](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) · [Confronto delle funzioni (PDF)](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf)

## v3.43 · 60 simulazioni di pellicola per Leica M9, M9-P e M-E (Typ 220)

Gli incarnati delicati della Portra 400, i neri profondi e la grana grossa della Tri-X 400, il caratteristico alone rosso della CineStill 800T. Tutto nei JPEG della fotocamera, già allo scatto.

**Ogni pellicola ha la sua ricetta.** Dal colore delle ombre alle sfumature delle alte luci, ogni profilo ha una taratura dedicata di colore, contrasto, bilanciamento del bianco e guadagno HDR. Dimensione e intensità della grana sono calibrate separatamente.

Per ritrovare i colori a 3200 K sotto i lampioni, scegli «WB fisso pellicola» con CineStill 800T o Kodak VISION3 500T 5219. La 800T crea un alone rosso, la 5219 mantiene i contorni più nitidi. AWB pellicola si adatta alla luce.

**Modalità rullino.** Una sola ricetta per 24 o 36 scatti in JPEG. Le foto si vedono a fine rullino, dopo il riavvolgimento automatico. Puoi passare al panorama 21:9 in qualsiasi momento.

**Dorso datario.** Imprimi la data e, se vuoi, ore e minuti. Scegli tra 15 formati e 25 città. Puoi attivarlo anche a metà rullino. La sigla del fuso non cambia l’ora della fotocamera.

**Nuovi menu.** La navigazione nei menu è stata riprogettata da zero per rendere la fotocamera più intuitiva e semplice da usare.

## Funzioni

- 60 simulazioni con colori, contrasto, bilanciamento del bianco e grana propri. Quattro preferiti e nome della pellicola in riproduzione.
- Cambia pellicola a ogni scatto o aspetta di finire un rullino da 24 o 36 pose per vedere le foto.
- JPEG HDR in macchina, diffusione delle alte luci, vignettatura e aloni rossi della 800T.
- Colori del CCD e monocromatico, filtri per il bianco e nero e sviluppo da −1 a +2 stop.
- Cinque formati, dorso datario con sigla del fuso orario a scelta e nuove schermate SET e INFO.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Compatibilità e installazione

Y.Zhang ha provato la v3.43 su una Leica M9 originale a colori. Tutte le prove sono riuscite. Si può aggiornare direttamente da Leica 1.216 e ripristinare la versione 1.216 con il file ufficiale Leica.

| Fotocamera | Compatibilità del firmware | Prove sulla fotocamera |
|---|---|---|
| Leica M9 (modello originale a colori) | Supportata | v3.43 provata sulla fotocamera dall’autore |
| Leica M9-P | Supportata | Un utente ha confermato l’aggiornamento alla v3.30 |
| Leica M-E (Typ 220) | Supportata | Un utente ha confermato l’installazione e il funzionamento |
| Leica M Monochrom | Non supportata | — |
| Leica M-E (Typ 240) | Non supportata | — |

Un utente ha confermato di aver aggiornato con successo la propria M9-P a Darkroom 9 v3.30. Un utente ha confermato di aver installato e usato con successo Darkroom 9 sulla propria M-E (Typ 220). La M9-P e la M-E (Typ 220) hanno un hardware quasi identico a quello della M9 e usano lo stesso file del firmware Leica 1.216. Sulla piattaforma comune simulata sono riusciti aggiornamento, avvio e ripristino. Installazione e ripristino potrebbero non riuscire. La valutazione non riguarda la M-E (Typ 240). La M Monochrom non è supportata.

[Note Leica sulla versione 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Leggi il confronto, estrai lo ZIP, salva le foto e carica completamente la batteria. Segui il manuale per installare il firmware o ripristinare quello Leica.

Usa una copia affidabile di Start.html per verificare M9-3_430.UPD sul computer e poi sulla scheda. In caso di errore fermati. Espelli la scheda in sicurezza. Se il file M9-3_430.UPD già installato ha la stessa impronta SHA-256 indicata qui sotto, non occorre reinstallarlo.

### Ripristinare Leica 1.216

Termina il rullino e disattiva la simulazione e il rilevamento dell’obiettivo Leica. In «EXIF obiettivo» disattiva la scrittura, cancella marca, apertura e tutti i quattro caratteri. Imposta 50 mm, salva con SET, seleziona l’inglese e spegni la fotocamera.

[Firmware ufficiale Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Installazione e uso (PDF · 12)](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf)

**Salva le foto e carica completamente la batteria. Interrompere l’aggiornamento può causare perdita di dati o impedire l’avvio.**

<details>
<summary>Verifica dei file · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Manuali

### v3.43 · Manuali in 11 lingue

Per la fotocamera scarica l’ultima versione stabile e il manuale corrispondente.

| Lingua | Installazione | Confronto |
|---|---|---|
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ Scarica tutti i 22 manuali · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## Cronologia delle versioni

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Toni più morbidi

Più dettagli nelle ombre, meno contrasto nei mezzitoni e passaggi più graduali nelle alte luci. I colori vivaci sono più tenui e ogni pellicola conserva il suo carattere. Tutte le 60 pellicole sono state riviste in entrambe le modalità pellicola. HDF richiede meno calcoli. I dati grezzi DNG restano invariati.

Provato su una Leica M9 da Y.Zhang

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Data impressa

L’alone delle cifre torna come in Lite V1.10. Rimane la correzione della fascia arancione dietro le date lunghe. In fondo all’elenco scegli '26 12 27 per stampare anno, mese e giorno in grande, con due cifre ciascuno, senza ora né fuso orario. Restano disponibili i 15 formati precedenti.

Verificato nel simulatore M9

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Data impressa

Tutte le 60 pellicole sono state riviste in entrambe le modalità pellicola. HDF richiede meno calcoli. I dati grezzi DNG restano invariati. L’alone attorno alle cifre è più tenue. È stata eliminata la striscia arancione che poteva comparire dietro le date lunghe.

Provato su Leica M9

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · Tre modalità della fotocamera

Seleziona la modalità con la leva di accensione. Prima di cambiarla, rilascia il pulsante di scatto e attendi che la spia di scrittura si spenga.

- **S  /  Darkroom 9** — Torna su S per riprendere il rullino dallo stesso fotogramma. Nella simulazione pellicola e in modalità analogica puoi regolare manualmente il bilanciamento del bianco con tutte e quattro le opzioni, anche quella fissa della pellicola.
- **C  /  M9** — Menu in stile Leica 1.216 e riproduzione normale. Entrambe le modalità M9 escludono gli effetti pellicola, la correzione WB aggiuntiva e i vincoli del rullino. Il contatore non avanza.
- **Autoscatto  /  M9-D** — Anteprima automatica e riproduzione disattivate. PLAY mostra brevemente «M9-D PLAY OFF» e torna a INFO. Per rivedere le foto passa a C.
- **MENU  /  Modo di scatto** — In MENU scegli scatto singolo, raffica o autoscatto da 2 o 12 s. Su S apri il menu di ripresa. Nelle modalità M9 usa la quarta riga. Il valore è condiviso. Dopo l’avvio a freddo si torna allo scatto singolo.

Le tre modalità funzionano in Darkroom 9. Il cambio non reinstalla il firmware Leica.

v3.40 provata sulla fotocamera dall’autore · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

Per Leica M9, M9-P e M-E (Typ 220) · Le tre fotocamere usano lo stesso file del firmware.

- Con la v3.32, la simulazione pellicola resta visibile quando si ingrandisce la foto o si sposta l’inquadratura durante la scrittura sulla scheda.
- Finché la spia di scrittura è accesa, la piccola anteprima può apparire poco nitida a forti ingrandimenti. Per controllare la messa a fuoco, attendere che la spia si spenga, passare a un’altra foto e tornare al JPEG salvato.
- La correzione vale per tutte le 60 pellicole in JPEG e DNG + JPEG. La riproduzione in solo DNG o senza simulazione resta invariata. I profili delle pellicole e le immagini salvate non cambiano.

Y.Zhang ha provato la v3.32 su una Leica M9 originale a colori. Tutte le prove sono riuscite. Si può aggiornare direttamente da Leica 1.216 e ripristinare la versione 1.216 con il file ufficiale Leica.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- Quando la M9 riconosce l’obiettivo o scegli un modello nel menu Leica, «Scrivi EXIF» si disattiva. Per usare i dati registrati, attiva l’opzione e premi SET. Su INFO compare un segno rosso accanto alla focale.
- L’impostazione temporanea si annulla al riavvio o se il corpo rileva un altro codice o la rimozione dell’obiettivo. Con codici uguali controlla l’opzione. Per gli obiettivi non riconosciuti resta la preferenza salvata. Correzioni, esposizione e MakerNote restano invariati.
- In SET, destra e sinistra passano da un’estremità all’altra della riga. La ghiera scorre le nove caselle. Nei preferiti scegli «Tutte le pellicole» sotto la voce di disattivazione o premi destra su quest’ultima. Spostare un preferito scambia due posizioni. Riselezionare la stessa pellicola conserva il WB.
- Ottimizzati il salvataggio dei DNG compressi e non compressi, la grana e i filtri JPEG, l’alone della 800T e la scrittura su scheda. Le impostazioni di qualità, il clock SD e il buffer restano invariati. La raffica dipende dalla scheda e dalla modalità di scatto.

Y.Zhang ha provato la v3.31 su una Leica M9 originale a colori. Tutte le prove sono riuscite. Si può aggiornare direttamente da Leica 1.216 e ripristinare la versione 1.216 con il file ufficiale Leica.

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Registrare un obiettivo a mano** · Puoi memorizzare un obiettivo con marca, focale, apertura massima e un codice di quattro caratteri al massimo (A–Z, 0–9 o spazi). La scrittura in JPEG e DNG è disattivata di default. I sei profili CONTAX G sono modificabili (16, 21, 28, 35, 45 e 90 mm). Scegli 45 mm e premi SET per salvare CONTAX G 45mm f/2.

Tutte le 60 pellicole offrono quattro modalità di bilanciamento del bianco. Quando si cambia pellicola o si carica un rullino si parte da F-AWB. Premere SET e scegliere il bilanciamento del bianco in alto a destra. Estraendo il rullino si torna all’impostazione precedente.

- **AWB pellicola** — Sostituisce T-AUTO della v3.22 e usa la lettura della M9 a ogni scatto, indipendentemente da ora, ISO e tempo di posa. Con 800T e 5219 riduce la dominante blu nelle giornate nuvolose e conserva di più il carattere della pellicola sotto luci calde.
- **AWB nativo** — Usa il bilanciamento automatico della M9 e conserva colori, contrasto e grana della pellicola.
- **AWB ambiente** — Mantiene meglio il colore della luce al tramonto o negli interni.
- **WB fisso pellicola** — Imposta 3200 K per le nove pellicole al tungsteno e D55 per le altre 51. Di giorno 3200 K può dare una forte dominante blu.

Senza pellicola vale l’impostazione della M9, automatica in origine. La miscela di F-AWB e A-AWB riguarda JPEG e anteprima. Il WB fisso cambia anche il valore di scatto nei metadati DNG.

I menu e le descrizioni di tutte le 60 pellicole ora includono il coreano e il portoghese brasiliano. Il sito, i file README e i 22 manuali con schermate nella lingua corrispondente sono disponibili in 11 lingue.

Y.Zhang ha provato la v3.30 su una Leica M9 originale a colori. Tutte le prove sono riuscite. Si può aggiornare direttamente da Leica 1.216 e ripristinare la versione 1.216 con il file ufficiale Leica.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · Per nove pellicole al tungsteno, tra cui 800T e 5219, T-AUTO attiva il bilanciamento automatico del bianco di giorno in base alle condizioni di scatto e mantiene 3200 K di notte. Imposta l’ora locale sulla fotocamera.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · I menu e le descrizioni di tutte le 60 pellicole seguono la lingua della fotocamera. I nomi delle pellicole restano invariati.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · Prima versione pubblica per Leica M9 con 60 simulazioni di pellicola, rullini virtuali da 24 o 36 pose e JPEG HDR elaborati in macchina.

## Aggiornamenti e suggerimenti

Lo sviluppo di Darkroom 9 continua. Gli aggiornamenti escono appena sono pronti. Hai in mente una pellicola da aggiungere o un modo per rendere più comodi i comandi? Scrivi quando vuoi su [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

---

Grazie a [ROIKIMI (LiJianle)](../Legal/CREDITS.md) per Pro Max v1.3, la base di Darkroom 9.

Ho provato installazione e ripristino sulla mia M9. Non posso garantire lo stesso risultato su ogni fotocamera. Installazione a proprio rischio. Progetto indipendente senza affiliazione con Leica.

**Gratuito per uso personale non commerciale** · [Condizioni d’uso](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
