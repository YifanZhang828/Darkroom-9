# Darkroom 9

**Firmware personalizado para la Leica M9** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**El mejor firmware alternativo para la Leica M9 y el más completo hasta la fecha.**

## [↓ Descarga recomendada · Última versión estable](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Para la cámara, descarga la última versión estable y el manual correspondiente. · [Sitio del proyecto](https://yifanzhang828.github.io/Darkroom-9/es.html)

**[↓ Descargar firmware v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Firmware.zip)** · [Verificación de archivos](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt) · [Todos los manuales (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

![v3.30 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.30/Darkroom-9-v3.30-Firmware.zip?label=v3.30%20downloads)

La v3.30 permite registrar a mano los datos EXIF del objetivo y elegir entre cuatro modos de balance de blancos para las 60 películas. Con el coreano y el portugués de Brasil, los menús ya están en 11 idiomas.

**Y.Zhang probó la v3.30 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.**

El actualizador muestra 3.300 y el menú de la cámara, 3.3. Ambos corresponden a la v3.30. Al reiniciar, comprueba que aparezca «EXIF objetivo» en «Toma».

### [Manuales](#manuales) · [Historial de versiones](#version-history)

## Novedades de la v3.30

Cada película o carrete nuevo empieza en AWB película (F-AWB). Pulsa SET y elige el balance de blancos arriba a la derecha. Al desactivar la película se recupera el ajuste de la M9, normalmente AWB.

### Registro manual de objetivos

`MENU > Toma > EXIF objetivo`

Guarda un objetivo con su marca, distancia focal, apertura máxima y un código de hasta cuatro caracteres (A–Z, 0–9 o espacios). La escritura en JPEG y DNG está desactivada por defecto.

Activa «Grabar EXIF». Con arriba y abajo elige el campo o carácter. Usa izquierda, derecha o la rueda para modificarlo. SET guarda los cambios y MENU los cancela. Los datos se conservan al desactivar la escritura.

<p>
<img width="300" alt="Menú principal" src="../docs/menu-es-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-es-portra.png"><br>
<img width="300" alt="SET con CineStill 800T" src="../docs/menu-es-wb-roll-grid.png">
<img width="300" alt="Balance de blancos" src="../docs/menu-es-wb-shot.png"><br>
<img width="300" alt="EXIF objetivo en el menú Toma" src="../docs/menu-es-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 con código editable" src="../docs/menu-es-lens-code.png">
</p>

Los seis preajustes CONTAX G se pueden editar (16, 21, 28, 35, 45 y 90 mm). Selecciona 45 mm y pulsa SET para guardar CONTAX G 45mm f/2.

Los datos manuales tienen prioridad en los campos EXIF estándar incluso con objetivos codificados. No cambian las MakerNotes de Leica, la corrección óptica ni la apertura de la toma. Al cambiar de objetivo, actualiza los datos o desactiva la escritura.

Abre Check-Photo.html en la carpeta extraída para comparar el JPEG y el DNG originales. Las fotos se quedan en tu equipo.

**INFO · Meter / EV**  
En M, el exposímetro muestra la desviación hasta ±2 EV. A la izquierda indica subexposición, en el centro coincide con la medición y a la derecha indica sobreexposición. «--» significa que no hay una lectura válida. En A se muestra la compensación de exposición.

v3.30 · [Instalación y uso (PDF)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) · [Comparativa de funciones (PDF)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf)

## v3.30 · 60 simulaciones de película directamente en la Leica M9

Los tonos de piel suaves de Portra 400, los negros profundos y el grano grueso de Tri-X 400, el inconfundible halo rojo de CineStill 800T. La M9 captura cada uno de estos estilos directamente en JPEG.

**Cada película tiene su propia receta.** Desde el color de las sombras hasta la transición a las altas luces, cada perfil cuenta con ajustes específicos de color, contraste, balance de blancos y ganancia HDR. El tamaño y la intensidad del grano se calibran por separado.

Para conservar el aspecto de 3200 K bajo las farolas, elige «WB fijo de película» con CineStill 800T o Kodak VISION3 500T 5219. La 800T crea un halo rojo donde la 5219 conserva contornos más nítidos. AWB película se adapta a la luz.

**Modo carrete.** Una misma receta para 24 o 36 fotos en JPEG. La reproducción se activa al terminar el carrete, tras el rebobinado automático. Puedes pasar a 21:9 en cualquier toma.

**Respaldo fechador.** Imprime la fecha y, si quieres, la hora y los minutos. Elige entre 15 formatos y 25 ciudades. Actívalo incluso a mitad del carrete. La etiqueta de zona horaria no cambia el reloj.

**Nuevos menús.** La navegación por los menús se ha rediseñado por completo para que la M9 sea más fácil de usar.

## Funciones

- 60 simulaciones con color, contraste, balance de blancos y grano propios. Cuatro favoritas y nombre de la película al revisar las fotos.
- Cambia de película en cada foto o espera a terminar un carrete de 24 o 36 exposiciones para verlas.
- JPEG HDR en la cámara, difusión de luces altas, viñeteado y halos rojos de la 800T.
- Color del CCD y monocromo, filtros para blanco y negro y revelado de −1 a +2 pasos.
- Cinco formatos, respaldo fechador con sigla de zona horaria a elegir y nuevas pantallas SET e INFO.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Compatibilidad e instalación

Y.Zhang probó la v3.30 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

| Cámara | Compatibilidad con v3.30 | Pruebas en cámara |
|---|---|---|
| Leica M9 (modelo original en color) | Compatible | Actualización directa y restauración verificadas |
| Leica M9-P | Compatible en teoría | Un usuario informa de una actualización correcta (versión sin especificar) |
| Leica M-E (Typ 220) | Compatible en teoría | Sin probar |
| Leica M Monochrom | No compatible | — |

Un usuario ha comunicado que instaló Darkroom 9 con éxito en su M9-P, sin indicar la versión. Aún falta comprobar en la M9-P todas las funciones de la v3.30 y la restauración del firmware Leica 1.216. Todavía no hemos recibido informes de pruebas en una M-E (Typ 220).

La M9-P y la M-E (Typ 220) tienen un hardware casi idéntico al de la M9 y usan exactamente el mismo archivo de firmware Leica 1.216. En teoría, ambas admiten todas las funciones de la v3.30 y la vuelta a la 1.216. La actualización, el arranque y la restauración funcionaron en el simulador de la plataforma común. Y.Zhang no posee ninguno de esos dos modelos y no los ha probado físicamente. Existe riesgo de fallo al instalar o restaurar. Esta evaluación excluye la M-E (Typ 240). La M Monochrom no es compatible.

[Notas de Leica sobre la versión 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Lee la comparativa, descomprime el ZIP, guarda una copia de tus fotos y carga la batería por completo. Sigue el manual para instalar el firmware o restaurar el de Leica.

Verifica M9-3_300.UPD con una copia de confianza de Start.html en el ordenador y luego en la tarjeta. Si falla, detente. Expulsa la tarjeta de forma segura.

### Volver a Leica 1.216

Termina el carrete y desactiva la película y «Grabar EXIF». Borra la marca, la apertura y los cuatro caracteres. Elige 50 mm, guarda con SET, cambia el idioma a English y apaga la cámara.

[Firmware oficial Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Instalación y uso (PDF · 12)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf)

**Haz una copia de las fotos y carga la batería por completo. Interrumpir la actualización puede causar pérdida de datos o impedir que la cámara se encienda.**

<details>
<summary>Verificación de archivos · SHA-256</summary>

[Darkroom-9-v3.30-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-SHA256SUMS.txt)

| v3.30 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.30-Firmware.zip | `88866882146577b09fd8b858c83e47c8f07dea9cad9e20fec190f868650a1753` |
| M9-3_300.UPD | `8dd6c3380e61578f11e3d2803e4f902904e9e96b277e0eccfbd018c18aa21e63` |
| Darkroom-9-v3.30-Manuals.zip | `dcbcbf1de09dee92b5342f3d516cd3b45cda5699f3019df02918e347193fb7c7` |
| Ed25519 · raw public key | `a3e6b2f398029a91ec2730fe197c2bb19a0dd3d1d329ec32a739a322ff02a9c1` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Manuales

### v3.30 · Manuales en 11 idiomas

Para la cámara, descarga la última versión estable y el manual correspondiente.

| Idioma | Instalación | Comparativa |
|---|---|---|
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.30-Feature-Comparison-es.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.30-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.30-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.30-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.30-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.30-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.30-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.30-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.30-Feature-Comparison-it.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.30-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.30-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.30-Feature-Comparison-pt-BR.pdf) |

[↓ Descargar los 22 manuales · v3.30 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.30/Darkroom-9-v3.30-Manuals.zip)

<a name="version-history"></a>

## Historial de versiones

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Registro manual de objetivos** · Guarda un objetivo con su marca, distancia focal, apertura máxima y un código de hasta cuatro caracteres (A–Z, 0–9 o espacios). La escritura en JPEG y DNG está desactivada por defecto. Los seis preajustes CONTAX G se pueden editar (16, 21, 28, 35, 45 y 90 mm). Selecciona 45 mm y pulsa SET para guardar CONTAX G 45mm f/2.

Las 60 películas permiten elegir entre cuatro modos de balance de blancos. Al cambiar de película o cargar un carrete se activa F-AWB. Pulsa SET y abre el balance de blancos arriba a la derecha. Al sacar el carrete se recupera el ajuste anterior.

- **AWB película** — Sustituye a T-AUTO de la v3.22. Usa la medición de la M9 en cada toma, sin depender de la hora, el ISO o la velocidad de obturación. En 800T y 5219 reduce la dominante azul en días nublados y conserva mejor el tono de la película bajo luz cálida.
- **AWB nativo** — Utiliza el balance automático de la M9 y mantiene el color, el contraste y el grano de la película.
- **AWB ambiente** — Conserva más el color de la luz al atardecer o en interiores.
- **WB fijo de película** — Fija 3200 K para las nueve películas de tungsteno y D55 para las otras 51. Con luz diurna, 3200 K puede dar una fuerte dominante azul.

Sin película se utiliza el ajuste de la M9, automático por defecto. La mezcla de F-AWB y A-AWB afecta al JPEG y a la vista previa. El modo fijo también cambia el balance de la toma en los metadatos DNG.

Se han añadido el coreano y el portugués de Brasil a los menús y a las descripciones de las 60 películas. El sitio, los archivos README y los 22 manuales con capturas en el idioma correspondiente ya abarcan 11 idiomas.

Y.Zhang probó la v3.30 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · En nueve películas de tungsteno, entre ellas 800T y 5219, T-AUTO activa el balance de blancos automático de día según las condiciones de la toma y mantiene 3200 K por la noche. Ajusta el reloj a la hora local.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Los menús y las descripciones de las 60 películas se muestran en el idioma de la cámara. Se conservan los nombres originales.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · Primera versión pública para la Leica M9 con 60 simulaciones de película, carretes virtuales de 24 o 36 exposiciones y JPEG HDR procesados en la cámara.

## Actualizaciones y sugerencias

El desarrollo de Darkroom 9 continúa. Las actualizaciones se publican en cuanto están listas. ¿Qué película te gustaría añadir? ¿Cómo mejorarías los controles? Comparte tus ideas cuando quieras en [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

---

Gracias a [ROIKIMI (LiJianle)](../Legal/CREDITS.md) por Pro Max v1.3, la base de Darkroom 9.

He probado la instalación y la restauración en mi M9. No puedo garantizar el mismo resultado en todas las cámaras. La instalación corre por tu cuenta y riesgo. Proyecto independiente sin vínculo oficial con Leica.

**Gratis para uso personal no comercial** · [Condiciones de uso](../Legal/TERMS.md) · [LICENSE](../LICENSE)

© Y.Zhang
