# Darkroom 9

**Firmware personalizado para Leica M9, M9-P y M-E (Typ 220)** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Русский](README.ru.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md)

**El mejor firmware alternativo para Leica M9, M9-P y M-E (Typ 220) y el más completo hasta la fecha.**

## v3.43 · Tonos más suaves

Más detalle en las sombras, menos contraste en los tonos medios y transiciones suaves en las altas luces. Los colores intensos se moderan y cada película conserva su carácter. Se han ajustado las 60 películas en ambos modos de película. HDF requiere menos cálculos. Los datos RAW del DNG no cambian.

**Probado en una Leica M9 por Y.Zhang**


## [↓ Descarga recomendada · Última versión estable](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Para la cámara, descarga la última versión estable y el manual correspondiente. · [Sitio del proyecto](https://yifanzhang828.github.io/Darkroom-9/es.html)

**[↓ Descargar firmware v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [Verificación de archivos](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [Todos los manuales (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

v3.43 · Tres modos de cámara · S / DR9　 C / M9　 Temporizador / M9-D

**Los tres modelos usan el mismo archivo de firmware.** Y.Zhang probó la v3.43 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

El aviso de actualización muestra 3.430. Tras reiniciar, el menú del firmware y los metadatos de las fotos muestran 3.43.

### [Manuales](#manuales) · [Historial de versiones](#version-history)

## v3.43 · Tres modos de cámara

Selecciona el modo con el interruptor principal. Suelta el disparador y espera a que se apague la luz de escritura antes de cambiar.

- **S  /  Darkroom 9** — Vuelve a S para continuar el carrete con el mismo contador. En simulación de película y en modo analógico puedes ajustar a mano el balance de blancos en las cuatro opciones, incluida la fija de cada película.
- **C  /  M9** — Menú al estilo de Leica 1.216 y reproducción normal. Ambos modos M9 desactivan los efectos de película, el ajuste adicional del balance de blancos y las restricciones del carrete. El contador no avanza.
- **Temporizador  /  M9-D** — Sin revisión automática ni reproducción. PLAY muestra brevemente «M9-D PLAY OFF» y vuelve a INFO. Pasa a C para ver las fotos.
- **MENU  /  Modo de disparo** — En MENU elige disparo único, ráfaga o temporizador de 2 o 12 s. En S abre el menú de disparo. En ambos modos M9 usa la cuarta fila. El ajuste es común. Al arrancar en frío se vuelve al disparo único.

Los tres modos funcionan dentro de Darkroom 9. Cambiar de modo no reinstala el firmware Leica.


<details>
<summary>Novedades de la v3.32</summary>

Antes, al ampliar una foto justo después de disparar, el efecto podía desaparecer hasta volver a la vista completa. Ahora la cámara utiliza la vista previa procesada de esa toma. Una foto con Kodak Tri-X 400 sigue en blanco y negro al recorrer la imagen ampliada.

<p align="center">
<img width="300" alt="v3.31 · Simulador M9 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · Simulador M9 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>Simulador M9 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

Mientras esté encendido el piloto de escritura, la vista previa pequeña puede verse borrosa al ampliarla. Para comprobar el enfoque, espera a que se apague, pasa a otra foto y vuelve al JPEG guardado.

La corrección se aplica a las 60 películas en JPEG y DNG + JPEG. La reproducción en DNG solo o con la simulación desactivada sigue igual. Los perfiles de película y las fotos guardadas no cambian.

</details>

<a name="v331-speed"></a>

| Procesamiento | Aumento de velocidad respecto a la primera versión interna de Darkroom |
| --- | ---: |
| Modo carrete · las 38 películas | +26,4 % |
| Modo carrete · 28 películas en color | +24,4 % |
| Modo carrete · 10 películas en blanco y negro | +33,3 % |
| Solo DNG comprimido (8 bits) | +71,0 % |
| Solo DNG sin comprimir (16 bits) | +5,3 % |
| DNG comprimido · ráfaga de 5 fotos | +67,7 % |
| DNG sin comprimir · ráfaga de 5 fotos | +4,8 % |
| DNG comprimido + JPEG | +12,7 % |
| DNG sin comprimir + JPEG | +1,2 % |
| JPEG estándar | +1,0 % |
| JPEG HDR (+1 EV) | +1,9 % |

| Simulación de película (modo carrete) | Aumento de velocidad respecto a la primera versión interna de Darkroom |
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

Cada película o carrete nuevo empieza en AWB película (F-AWB). Pulsa SET y elige el balance de blancos arriba a la derecha. Al desactivar la película se recupera el ajuste de la cámara, normalmente AWB.

### Registro manual de objetivos

`MENU > Toma > EXIF objetivo`

Guarda un objetivo con su marca, distancia focal, apertura máxima y un código de hasta cuatro caracteres (A–Z, 0–9 o espacios). La escritura en JPEG y DNG está desactivada por defecto.

Activa «Grabar EXIF». Con arriba y abajo elige el campo o carácter. Usa izquierda, derecha o la rueda para modificarlo. SET guarda los cambios y MENU los cancela. Los datos se conservan al desactivar la escritura.

<p>
<img width="300" alt="EXIF objetivo · Leica EXIF" src="../docs/menu-es-lens-auto.png">
<img width="300" alt="Favoritos · Todas las películas" src="../docs/menu-es-all-films.png"><br>
<img width="300" alt="Menú principal" src="../docs/menu-es-root.png">
<img width="300" alt="Kodak Portra 400" src="../docs/menu-es-portra.png"><br>
<img width="300" alt="SET con CineStill 800T" src="../docs/menu-es-wb-roll-grid.png">
<img width="300" alt="Balance de blancos" src="../docs/menu-es-wb-shot.png"><br>
<img width="300" alt="EXIF objetivo en el menú Toma" src="../docs/menu-es-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 con código editable" src="../docs/menu-es-lens-code.png">
</p>

Los seis preajustes CONTAX G se pueden editar (16, 21, 28, 35, 45 y 90 mm). Selecciona 45 mm y pulsa SET para guardar CONTAX G 45mm f/2.

Abre Check-Photo.html en la carpeta extraída para comparar el JPEG y el DNG originales. Las fotos se quedan en tu equipo.

**INFO · Meter / EV**  
En M, el exposímetro muestra la desviación hasta ±2 EV. A la izquierda indica subexposición, en el centro coincide con la medición y a la derecha indica sobreexposición. «--» significa que no hay una lectura válida. En A se muestra la compensación de exposición.

v3.43 · [Instalación y uso (PDF)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) · [Comparativa de funciones (PDF)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf)

## v3.43 · 60 simulaciones de película para Leica M9, M9-P y M-E (Typ 220)

Los tonos de piel suaves de Portra 400, los negros profundos y el grano grueso de Tri-X 400, el inconfundible halo rojo de CineStill 800T. La cámara captura cada uno de estos estilos directamente en JPEG.

**Cada película tiene su propia receta.** Desde el color de las sombras hasta la transición a las altas luces, cada perfil cuenta con ajustes específicos de color, contraste, balance de blancos y ganancia HDR. El tamaño y la intensidad del grano se calibran por separado.

Para conservar el aspecto de 3200 K bajo las farolas, elige «WB fijo de película» con CineStill 800T o Kodak VISION3 500T 5219. La 800T crea un halo rojo donde la 5219 conserva contornos más nítidos. AWB película se adapta a la luz.

**Modo carrete.** Una misma receta para 24 o 36 fotos en JPEG. La reproducción se activa al terminar el carrete, tras el rebobinado automático. Puedes pasar a 21:9 en cualquier toma.

**Respaldo fechador.** Imprime la fecha y, si quieres, la hora y los minutos. Elige entre 15 formatos y 25 ciudades. Actívalo incluso a mitad del carrete. La etiqueta de zona horaria no cambia el reloj.

**Nuevos menús.** La navegación por los menús se ha rediseñado por completo para que la cámara sea más fácil de usar.

## Funciones

- 60 simulaciones con color, contraste, balance de blancos y grano propios. Cuatro favoritas y nombre de la película al revisar las fotos.
- Cambia de película en cada foto o espera a terminar un carrete de 24 o 36 exposiciones para verlas.
- JPEG HDR en la cámara, difusión de luces altas, viñeteado y halos rojos de la 800T.
- Color del CCD y monocromo, filtros para blanco y negro y revelado de −1 a +2 pasos.
- Cinco formatos, respaldo fechador con sigla de zona horaria a elegir y nuevas pantallas SET e INFO.

**3:2 · 4:3 · 1:1 · 16:9 · 21:9**

## Compatibilidad e instalación

Y.Zhang probó la v3.43 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

| Cámara | Compatibilidad del firmware | Pruebas en cámara |
|---|---|---|
| Leica M9 (modelo original en color) | Compatible | El autor probó v3.43 en la cámara |
| Leica M9-P | Compatible | Un usuario confirmó la actualización a v3.30 |
| Leica M-E (Typ 220) | Compatible | Un usuario confirmó la instalación y el funcionamiento |
| Leica M Monochrom | No compatible | — |
| Leica M-E (Typ 240) | No compatible | — |

Un usuario confirmó que actualizó su M9-P a Darkroom 9 v3.30 con éxito. Otro usuario confirmó que pudo instalar y usar Darkroom 9 en su M-E (Typ 220). La M9-P y la M-E (Typ 220) tienen un hardware casi idéntico al de la M9 y usan exactamente el mismo archivo de firmware Leica 1.216. La actualización, el arranque y la restauración funcionaron en el simulador de la plataforma común. Existe riesgo de fallo al instalar o restaurar. Esta evaluación excluye la M-E (Typ 240). La M Monochrom no es compatible.

[Notas de Leica sobre la versión 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

Lee la comparativa, descomprime el ZIP, guarda una copia de tus fotos y carga la batería por completo. Sigue el manual para instalar el firmware o restaurar el de Leica.

Verifica M9-3_430.UPD con una copia de confianza de Start.html en el ordenador y luego en la tarjeta. Si falla, detente. Expulsa la tarjeta de forma segura. Si el archivo M9-3_430.UPD que instalaste ya coincide con el SHA-256 de abajo, no hace falta volver a instalarlo.

### Volver a Leica 1.216

Termina el carrete, desactiva la simulación y la detección de objetivos de Leica. En «EXIF objetivo», desactiva la escritura y borra la marca, la apertura y los cuatro caracteres. Selecciona 50 mm, guarda con SET, cambia al inglés y apaga la cámara.

[Firmware oficial Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Instalación y uso (PDF · 12)](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf)

**Haz una copia de las fotos y carga la batería por completo. Interrumpir la actualización puede causar pérdida de datos o impedir que la cámara se encienda.**

<details>
<summary>Verificación de archivos · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Manuales

### v3.43 · Manuales en 11 idiomas

Para la cámara, descarga la última versión estable y el manual correspondiente.

| Idioma | Instalación | Comparativa |
|---|---|---|
| Español | [Instalación y uso](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Installation-and-Use-es.pdf) | [Comparativa de funciones](../Manuals/Espan%CC%83ol/Darkroom-9-v3.43-Feature-Comparison-es.pdf) |
| English | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Installation-and-Use-en.pdf) | [Download PDF](../Manuals/English/Darkroom-9-v3.43-Feature-Comparison-en.pdf) |
| 简体中文 | [安装与使用手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-CN.pdf) | [功能对照手册](../Manuals/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-CN.pdf) |
| 繁體中文 | [安裝與使用手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Installation-and-Use-zh-TW.pdf) | [功能對照手冊](../Manuals/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87/Darkroom-9-v3.43-Feature-Comparison-zh-TW.pdf) |
| 日本語 | [インストールと使い方](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Installation-and-Use-ja.pdf) | [機能比較](../Manuals/%E6%97%A5%E6%9C%AC%E8%AA%9E/Darkroom-9-v3.43-Feature-Comparison-ja.pdf) |
| Deutsch | [Installation und Bedienung](../Manuals/Deutsch/Darkroom-9-v3.43-Installation-and-Use-de.pdf) | [Funktionsvergleich](../Manuals/Deutsch/Darkroom-9-v3.43-Feature-Comparison-de.pdf) |
| Français | [Installation et utilisation](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Installation-and-Use-fr.pdf) | [Comparatif des fonctions](../Manuals/Franc%CC%A7ais/Darkroom-9-v3.43-Feature-Comparison-fr.pdf) |
| Italiano | [Installazione e uso](../Manuals/Italiano/Darkroom-9-v3.43-Installation-and-Use-it.pdf) | [Confronto delle funzioni](../Manuals/Italiano/Darkroom-9-v3.43-Feature-Comparison-it.pdf) |
| Русский | [Установка и использование](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Installation-and-Use-ru.pdf) | [Сравнение функций](../Manuals/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B8%CC%86/Darkroom-9-v3.43-Feature-Comparison-ru.pdf) |
| 한국어 | [설치 및 사용 설명서](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Installation-and-Use-ko.pdf) | [기능 비교표](../Manuals/%ED%95%9C%EA%B5%AD%EC%96%B4/Darkroom-9-v3.43-Feature-Comparison-ko.pdf) |
| Português (Brasil) | [Instalação e uso](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) | [Comparativo de recursos](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf) |

[↓ Descargar los 22 manuales · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## Historial de versiones

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Tonos más suaves

Más detalle en las sombras, menos contraste en los tonos medios y transiciones suaves en las altas luces. Los colores intensos se moderan y cada película conserva su carácter. Se han ajustado las 60 películas en ambos modos de película. HDF requiere menos cálculos. Los datos RAW del DNG no cambian.

Probado en una Leica M9 por Y.Zhang

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Impresión de fecha

Las cifras vuelven a tener el halo de Lite V1.10. Se mantiene la corrección de la franja naranja en las fechas largas. Al final de la lista, elige '26 12 27 para imprimir año, mes y día en grande, con dos cifras cada uno, sin hora ni zona horaria. Se mantienen los 15 formatos anteriores.

Probado en el simulador de la M9

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Impresión de fecha

Se han ajustado las 60 películas en ambos modos de película. HDF requiere menos cálculos. Los datos RAW del DNG no cambian. Se ha reducido el halo de las cifras y eliminado la franja naranja que podía aparecer detrás de las fechas largas.

Probado en una Leica M9

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · Tres modos de cámara

Selecciona el modo con el interruptor principal. Suelta el disparador y espera a que se apague la luz de escritura antes de cambiar.

- **S  /  Darkroom 9** — Vuelve a S para continuar el carrete con el mismo contador. En simulación de película y en modo analógico puedes ajustar a mano el balance de blancos en las cuatro opciones, incluida la fija de cada película.
- **C  /  M9** — Menú al estilo de Leica 1.216 y reproducción normal. Ambos modos M9 desactivan los efectos de película, el ajuste adicional del balance de blancos y las restricciones del carrete. El contador no avanza.
- **Temporizador  /  M9-D** — Sin revisión automática ni reproducción. PLAY muestra brevemente «M9-D PLAY OFF» y vuelve a INFO. Pasa a C para ver las fotos.
- **MENU  /  Modo de disparo** — En MENU elige disparo único, ráfaga o temporizador de 2 o 12 s. En S abre el menú de disparo. En ambos modos M9 usa la cuarta fila. El ajuste es común. Al arrancar en frío se vuelve al disparo único.

Los tres modos funcionan dentro de Darkroom 9. Cambiar de modo no reinstala el firmware Leica.

El autor probó v3.40 en la cámara · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

Para Leica M9, M9-P y M-E (Typ 220) · Los tres modelos usan el mismo archivo de firmware.

- Con la v3.32, la simulación de película se mantiene al ampliar la foto y al desplazar la zona ampliada mientras la cámara escribe en la tarjeta.
- Mientras esté encendido el piloto de escritura, la vista previa pequeña puede verse borrosa al ampliarla. Para comprobar el enfoque, espera a que se apague, pasa a otra foto y vuelve al JPEG guardado.
- La corrección se aplica a las 60 películas en JPEG y DNG + JPEG. La reproducción en DNG solo o con la simulación desactivada sigue igual. Los perfiles de película y las fotos guardadas no cambian.

Y.Zhang probó la v3.32 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- Si la M9 reconoce el objetivo o eliges un modelo en el menú de Leica, «Grabar EXIF» se desactiva por defecto. Para usar tu ficha, activa esa opción y pulsa SET. Verás una marca roja junto a la distancia focal en INFO.
- La selección temporal se borra al reiniciar o si la cámara detecta otro código o la retirada del objetivo. Si dos objetivos comparten código, revisa el ajuste. Los no reconocidos conservan tu preferencia. Se mantienen las correcciones, la exposición y las MakerNotes.
- En SET, izquierda y derecha vuelven al otro extremo de la fila. El dial recorre las nueve casillas. En Favoritos, elige «Todas las películas» debajo de la opción de apagado o pulsa derecha sobre esta última. Mover un favorito intercambia dos posiciones. Volver a elegir la misma película conserva el balance de blancos.
- Se ha optimizado el guardado de DNG con y sin compresión, el grano y los filtros JPEG, el halo de 800T y la escritura en la tarjeta. Se mantienen los ajustes de calidad, el reloj SD y el tamaño del búfer. La ráfaga depende de la tarjeta y del modo de disparo.

Y.Zhang probó la v3.31 en una Leica M9 original en color. Todas las pruebas fueron satisfactorias. Se puede actualizar directamente desde Leica 1.216 y restaurar esa versión con el archivo oficial de Leica.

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
