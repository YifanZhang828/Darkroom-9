# Darkroom 9

**Firmware personalizado para Leica M9, M9-P e M-E (Typ 220)** · Y.Zhang

[English](../README.md) · [简体中文](../README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Русский](README.ru.md) · [한국어](README.ko.md) · **Português (Brasil)**

[Site em português do Brasil](https://yifanzhang828.github.io/Darkroom-9/pt-BR.html) · [PDF](https://yifanzhang828.github.io/Darkroom-9/pt-BR.html#manuals) · [Histórico de versões](#version-history)

## v3.43 · Tons mais suaves

As sombras preservam mais detalhes, os meios-tons têm menos contraste e as altas luzes ganham transições suaves. As cores vivas ficam mais discretas sem perder o caráter de cada filme. Os 60 filmes foram ajustados nos dois modos de filme. O HDF exige menos cálculos. Os dados brutos do DNG permanecem intactos.

**Testado em uma Leica M9 por Y.Zhang**


## [↓ Download recomendado · Versão estável mais recente](https://github.com/YifanZhang828/Darkroom-9/releases/latest)

Para a câmera, baixe a versão estável mais recente e o manual correspondente.

**[↓ Baixar firmware v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip)** · [Verificar os arquivos](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt) · [Todos os manuais (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

![v3.43 downloads](https://img.shields.io/github/downloads/YifanZhang828/Darkroom-9/v3.43/Darkroom-9-v3.43-Firmware.zip?label=v3.43%20downloads)

Gratuito para uso pessoal e não comercial.

## 60 simulações de filme para Leica M9, M9-P e M-E (Typ 220)

v3.43 · Três modos de câmera · S / DR9　 C / M9　 Temporizador / M9-D

**Os três modelos usam o mesmo arquivo de firmware.** Y.Zhang testou a v3.43 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica.

A tela de atualização mostra 3.430. Depois de reiniciar, o menu do firmware e os metadados das fotos mostram 3.43.

## v3.43 · Três modos de câmera

Use a chave de energia para selecionar o modo. Solte o disparador e espere a luz de gravação apagar antes de mudar.

- **S  /  Darkroom 9** — Volte a S para continuar o rolo com a mesma contagem. Na simulação de filme e no modo de câmera analógica, o ajuste manual do balanço de branco funciona nas quatro opções, inclusive no valor fixo do filme.
- **C  /  M9** — Menu no estilo Leica 1.216 e reprodução normal. Os dois modos M9 desativam efeitos de filme, ajuste adicional de WB e restrições de carregamento do rolo. O contador não avança.
- **Temporizador  /  M9-D** — Sem revisão automática ou reprodução. PLAY mostra “M9-D PLAY OFF” por um instante e volta a INFO. Mude para C para ver as fotos.
- **MENU  /  Modo de disparo** — No MENU, escolha disparo único, contínuo ou temporizador de 2 ou 12 s. Em S, abra o menu de captura. Nos modos M9, use a quarta linha. O ajuste vale para todos os modos. Ao ligar a câmera após desligá-la completamente, o padrão é disparo único.

Os três modos funcionam dentro do Darkroom 9. Mudar de modo não reinstala o firmware Leica.


<details>
<summary>Novidades da v3.32</summary>

Antes, ao ampliar uma foto logo após o disparo, o efeito podia desaparecer até a volta à imagem inteira. Agora a câmera usa a prévia processada daquela foto. Uma imagem feita com Kodak Tri-X 400 continua em preto e branco mesmo ao mover a área ampliada.

<p align="center">
<img width="300" alt="v3.31 · Simulador da M9 · Kodak Tri-X 400" src="../docs/playback-v3.31-tri-x.png">
<img width="300" alt="v3.32 · Simulador da M9 · Kodak Tri-X 400" src="../docs/playback-v3.32-tri-x.png"><br><em>Simulador da M9 · Kodak Tri-X 400 · v3.31 → v3.32</em>
</p>

Enquanto a luz de gravação estiver acesa, a prévia pequena pode parecer pouco nítida ao ampliar. Para conferir o foco, espere a luz apagar, passe para outra foto e volte ao JPEG salvo.

A correção vale para os 60 filmes em JPEG e DNG + JPEG. A reprodução em DNG puro ou com a simulação desligada continua igual. Os perfis de filme e as imagens salvas não mudam.

</details>

<a name="v331-speed"></a>

| Processamento | Ganho de velocidade em relação à primeira versão interna do Darkroom |
| --- | ---: |
| Modo filme · todos os 38 filmes | +26,4% |
| Modo filme · 28 filmes coloridos | +24,4% |
| Modo filme · 10 filmes em preto e branco | +33,3% |
| Somente DNG comprimido (8 bits) | +71,0% |
| Somente DNG sem compressão (16 bits) | +5,3% |
| DNG comprimido · sequência de 5 fotos | +67,7% |
| DNG sem compressão · sequência de 5 fotos | +4,8% |
| DNG comprimido + JPEG | +12,7% |
| DNG sem compressão + JPEG | +1,2% |
| JPEG padrão | +1,0% |
| JPEG HDR (+1 EV) | +1,9% |

| Filme selecionado (modo filme) | Ganho de velocidade em relação à primeira versão interna do Darkroom |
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

Ao trocar de filme ou carregar um rolo, a câmera começa com AWB de filme (F-AWB). Pressione SET e escolha o balanço de branco no canto superior direito. Sem filme, vale o ajuste da câmera, normalmente AWB.

### Cadastro manual de lente

`MENU > Fotografia > EXIF da lente`

Salve a marca, a distância focal, a abertura máxima e um código de até quatro caracteres (A–Z, 0–9 ou espaços) para uma lente. A gravação em JPEG e DNG vem desativada.

Ative “Gravar EXIF”. Escolha o campo ou a posição com as setas para cima e para baixo. Use as setas laterais ou o seletor para editar. SET salva e MENU cancela. Desativar a gravação mantém o cadastro.

<p>
<img width="300" alt="EXIF da lente · Leica EXIF" src="../docs/menu-pt-BR-lens-auto.png">
<img width="300" alt="Favoritos · Todos os filmes" src="../docs/menu-pt-BR-all-films.png"><br>
<img width="300" alt="Menu principal" src="../docs/menu-pt-BR-root.png">
<img width="300" alt="Perfil do filme Kodak Portra 400" src="../docs/menu-pt-BR-portra.png"><br>
<img width="300" alt="SET com o CineStill 800T carregado" src="../docs/menu-pt-BR-wb-roll-grid.png">
<img width="300" alt="Quatro modos de balanço de branco" src="../docs/menu-pt-BR-wb-shot.png"><br>
<img width="300" alt="EXIF da lente no menu Fotografia" src="../docs/menu-pt-BR-lens-row.png">
<img width="300" alt="CONTAX G 45mm f/2 com código editável" src="../docs/menu-pt-BR-lens-code.png">
</p>

Há seis predefinições editáveis para CONTAX G (16, 21, 28, 35, 45 e 90 mm). Selecione 45 mm e pressione SET para salvar CONTAX G 45mm f/2.

Abra Check-Photo.html na pasta extraída para comparar o JPEG e o DNG originais no computador. As fotos não são enviadas pela internet.

**INFO · Meter / EV**  
Em M, a escala mostra a diferença de até ±2 EV. À esquerda há subexposição, no centro a exposição coincide com a medição e à direita há superexposição. “--” indica que não há leitura válida. Em A, a escala mostra a compensação de exposição.

v3.43 · [Instalação e uso (PDF)](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf) · [Comparativo de recursos (PDF)](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Feature-Comparison-pt-BR.pdf)

### v3.43 · Versão estável atual

Os tons de pele suaves do Portra 400, os pretos densos e o grão forte do Tri-X 400, o halo vermelho do CineStill 800T. A câmera já grava esses efeitos no JPEG.

**Cada filme tem sua receita.** Ajustei a cor, o contraste, o balanço de branco e o ganho HDR de cada um dos 60 perfis, das sombras à transição nas altas luzes. O tamanho e a intensidade do grão foram calibrados separadamente.

Para manter o tom de 3200 K sob a luz dos postes, selecione “WB fixo do filme” com CineStill 800T ou Kodak VISION3 500T 5219. O 800T dá um halo vermelho às luzes, enquanto o 5219 mantém os contornos mais nítidos. AWB de filme se adapta à luz.

**Modo filme.** Carregue um rolo de 24 ou 36 fotos. A mesma receita vale para todo o rolo. A câmera grava em JPEG e libera a reprodução ao fim do rolo. Você pode mudar para o panorama 21:9 durante a sessão. A última foto encerra o rolo automaticamente.

**Datador.** Grave a data e, se quiser, a hora na foto. São 15 formatos e 25 opções de cidade e horário de verão. Você pode ligar ou desligar o datador a cada foto. Alterar a indicação do fuso preserva o relógio da câmera.

**Menus reorganizados.** A tecla SET reúne os ajustes rápidos. Em MENU, as opções de fotografia, arquivos e tela ficam separadas por assunto.

## Recursos

- **60 simulações de filme** — Negativos coloridos, cromos, filmes de cinema e clássicos em preto e branco.
- **Modo filme** — Fotografe 24 ou 36 quadros antes de rever as imagens.
- **Ajustes por filme** — Cor, contraste, grão, balanço de branco e HDR próprios de cada perfil.
- **Filmes favoritos** — Acesso rápido a quatro filmes à sua escolha.
- **HDR JPEG** — A câmera processa as altas luzes para exibição em telas compatíveis.
- **Efeitos ópticos** — Difusão de luz, vinheta e halos específicos de cada filme.
- **CineStill 800T** — O halo vermelho característico em torno de fontes de luz intensa.
- **Kodak CCD** — Cor original e modo dedicado em preto e branco.
- **Revelação** — Ajuste digital de pull e push, de −1 a +2.
- **Filtros para preto e branco** — Explore como os filtros de cor alteram os tons de cinza.
- **Cinco proporções** — 3:2, 4:3, 1:1, 16:9 e panorama 21:9.
- **Datador** — Escolha os formatos de data e hora e a indicação de fuso.
- **Controles reorganizados** — Ajustes rápidos e informações de captura em uma só tela.
- **Identificação do filme** — Veja o nome do filme ao rever a foto.

## Compatibilidade

Y.Zhang testou a v3.43 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica.

| Câmera | Compatibilidade do firmware | Teste em câmera |
|---|---|---|
| Leica M9 colorida original | Compatível | O autor testou a v3.43 na câmera |
| Leica M9-P | Compatível | Um usuário confirmou a atualização para a v3.30 |
| Leica M-E (Typ 220) | Compatível | Um usuário confirmou a instalação e o funcionamento |
| Leica M Monochrom | Incompatível | — |
| Leica M-E (Typ 240) | Incompatível | — |

Um usuário confirmou que atualizou sua M9-P para o Darkroom 9 v3.30 com sucesso. Outro usuário relatou que conseguiu instalar e usar o Darkroom 9 na sua M-E (Typ 220). A M9-P e a M-E (Typ 220) têm hardware quase idêntico ao da M9 e usam exatamente o mesmo arquivo de firmware Leica 1.216. A atualização, a inicialização e a restauração funcionaram no simulador da plataforma comum. A instalação e a restauração podem falhar. Esta avaliação não inclui a M-E (Typ 240). A M Monochrom não é compatível.

[Notas da Leica sobre a versão 1.216 (PDF)](https://leica-camera.com/sites/default/files/Improvments-Firmware-Updates-1_216_1022_en_0.pdf)

## Instalação

1. Baixe o [pacote de firmware](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip).
2. Descompacte o arquivo ZIP no computador.
3. Leia o guia de instalação no idioma de sua preferência.
4. Faça uma cópia das fotos e carregue a bateria por completo antes de atualizar.

O guia também explica como restaurar o firmware original da Leica.

Verifique M9-3_430.UPD em uma cópia confiável de Start.html, primeiro no computador e depois no cartão. Se houver falha, pare. Ejete o cartão com segurança. Se o arquivo M9-3_430.UPD já instalado tiver o SHA-256 indicado abaixo, não é preciso reinstalá-lo.

### Restaurar a Leica 1.216

Termine o rolo e desative a simulação e a detecção de lente da Leica. Em “EXIF da lente”, desative a gravação e limpe a marca, a abertura e os quatro caracteres. Selecione 50 mm, salve com SET, mude para inglês e desligue a câmera.

[Firmware oficial Leica 1.216 · M9-1_216.UPD](https://leica-camera.com/sites/default/files/m9-1_216.upd) · [Instalação e uso (PDF · 12)](../Manuals/Portugu%C3%AAs%20%28Brasil%29/Darkroom-9-v3.43-Installation-and-Use-pt-BR.pdf)

**Faça backup das fotos e carregue a bateria por completo. Uma interrupção pode causar perda de dados ou impedir que a câmera ligue.**

<details>
<summary>Verificar os arquivos · SHA-256</summary>

[Darkroom-9-v3.43-SHA256SUMS.txt](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-SHA256SUMS.txt)

| v3.43 | SHA-256 |
| --- | --- |
| Darkroom-9-v3.43-Firmware.zip | `8d677f1a49fa9f1c6a25e0b7247887044f1f6222cd1c8767fee8487905a03e77` |
| M9-3_430.UPD | `5f67178d121628db1c8ff8e937a095e1132f2af4e16a1acb2b9f406c8dcf03ef` |
| Darkroom-9-v3.43-Manuals.zip | `73132ace1276fdccf6c5e716ed35d33a9301ad77bceb501848955a13f978765a` |
| Ed25519 · raw public key | `56cfe5113a03bab8efab07a5c9b9f1bef0ec56219054e8624b74e4f4bc8c0f26` |
| Leica M9-1_216.UPD | `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

</details>

## Manuais

### v3.43 · Manuais em 11 idiomas

Para a câmera, baixe a versão estável mais recente e o manual correspondente.

| Idioma | Instalação e uso | Comparativo de recursos |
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

[↓ Baixar os 22 manuais · v3.43 (ZIP)](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Manuals.zip)

<a name="version-history"></a>

## Histórico de versões

### [Darkroom 9 v3.43](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Tons mais suaves

As sombras preservam mais detalhes, os meios-tons têm menos contraste e as altas luzes ganham transições suaves. As cores vivas ficam mais discretas sem perder o caráter de cada filme. Os 60 filmes foram ajustados nos dois modos de filme. O HDF exige menos cálculos. Os dados brutos do DNG permanecem intactos.

Testado em uma Leica M9 por Y.Zhang

### [Darkroom 9 v3.42](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.42) · Impressão da data

Os números voltaram a ter o brilho da Lite V1.10. A correção da faixa laranja atrás de datas longas foi mantida. No fim da lista, escolha '26 12 27 para imprimir ano, mês e dia em tamanho maior, com dois dígitos cada, sem hora nem fuso horário. Os 15 formatos anteriores continuam disponíveis.

Testado no simulador da M9

### [Darkroom 9 v3.41](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.43) · Impressão da data

Os 60 filmes foram ajustados nos dois modos de filme. O HDF exige menos cálculos. Os dados brutos do DNG permanecem intactos. O brilho ao redor dos números ficou mais suave. Corrigimos a faixa laranja que podia aparecer atrás de datas longas.

Testado em uma Leica M9

### [Darkroom 9 v3.40](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.40) · Três modos de câmera

Use a chave de energia para selecionar o modo. Solte o disparador e espere a luz de gravação apagar antes de mudar.

- **S  /  Darkroom 9** — Volte a S para continuar o rolo com a mesma contagem. Na simulação de filme e no modo de câmera analógica, o ajuste manual do balanço de branco funciona nas quatro opções, inclusive no valor fixo do filme.
- **C  /  M9** — Menu no estilo Leica 1.216 e reprodução normal. Os dois modos M9 desativam efeitos de filme, ajuste adicional de WB e restrições de carregamento do rolo. O contador não avança.
- **Temporizador  /  M9-D** — Sem revisão automática ou reprodução. PLAY mostra “M9-D PLAY OFF” por um instante e volta a INFO. Mude para C para ver as fotos.
- **MENU  /  Modo de disparo** — No MENU, escolha disparo único, contínuo ou temporizador de 2 ou 12 s. Em S, abra o menu de captura. Nos modos M9, use a quarta linha. O ajuste vale para todos os modos. Ao ligar a câmera após desligá-la completamente, o padrão é disparo único.

Os três modos funcionam dentro do Darkroom 9. Mudar de modo não reinstala o firmware Leica.

O autor testou a v3.40 na câmera · Leica M9

### [Darkroom 9 v3.32](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.32)

Para Leica M9, M9-P e M-E (Typ 220) · Os três modelos usam o mesmo arquivo de firmware.

- Na v3.32, o efeito do filme continua visível ao ampliar a foto e mover a área ampliada enquanto a câmera grava no cartão.
- Enquanto a luz de gravação estiver acesa, a prévia pequena pode parecer pouco nítida ao ampliar. Para conferir o foco, espere a luz apagar, passe para outra foto e volte ao JPEG salvo.
- A correção vale para os 60 filmes em JPEG e DNG + JPEG. A reprodução em DNG puro ou com a simulação desligada continua igual. Os perfis de filme e as imagens salvas não mudam.

Y.Zhang testou a v3.32 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica.

### [Darkroom 9 v3.31](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.31)

- Se a M9 reconhecer a lente ou você escolher um modelo no menu Leica, “Gravar EXIF” fica desativado por padrão. Para usar o cadastro manual, ative a opção e pressione SET. Uma marca vermelha aparece ao lado da distância focal em INFO.
- A seleção temporária é cancelada ao reiniciar ou quando a câmera detecta outro código ou a remoção da lente. Confira o ajuste se duas lentes tiverem o mesmo código. Lentes não reconhecidas mantêm a preferência salva. A correção, a exposição e as MakerNotes são preservadas.
- Em SET, as setas laterais circulam na mesma linha. O seletor percorre as nove posições. Nos favoritos, escolha “Todos os filmes” abaixo de “Deslig.” ou pressione a seta direita em “Deslig.”. Mover um favorito troca duas posições. Escolher o mesmo filme de novo mantém o balanço de branco.
- A gravação de DNG com e sem compressão, a granulação e os filtros JPEG, o halo do 800T e a escrita no cartão exigem menos operações. Os ajustes de qualidade, o clock SD e o tamanho do buffer são os mesmos. A velocidade da sequência depende do cartão e do modo de captura.

Y.Zhang testou a v3.31 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica.

### [Darkroom 9 v3.30](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.30)

**Cadastro manual de lente** · Salve a marca, a distância focal, a abertura máxima e um código de até quatro caracteres (A–Z, 0–9 ou espaços) para uma lente. A gravação em JPEG e DNG vem desativada. Há seis predefinições editáveis para CONTAX G (16, 21, 28, 35, 45 e 90 mm). Selecione 45 mm e pressione SET para salvar CONTAX G 45mm f/2.

Os 60 filmes agora permitem escolher entre quatro modos de balanço de branco. Ao trocar de filme ou carregar um rolo, o padrão é F-AWB. Pressione SET e abra o ajuste de WB no canto superior direito. Ao retirar o rolo, a câmera recupera o ajuste anterior.

- **AWB de filme** — Substitui o T-AUTO da v3.22. Usa a leitura da M9 em cada foto, sem depender do horário, do ISO ou da velocidade do obturador. No 800T e no 5219, reduz o tom azulado em dias nublados e preserva mais a cor do filme sob luz quente.
- **AWB nativo** — Usa o AWB da M9 e mantém as cores, o contraste e a granulação do filme.
- **AWB de ambiente** — Preserva mais a cor do pôr do sol ou da iluminação interna.
- **WB fixo do filme** — Fixa os nove filmes de tungstênio em 3200 K e os outros 51 em D55. À luz do dia, 3200 K pode deixar a imagem bem azulada.

Sem filme, a M9 volta ao ajuste da câmera, que por padrão é AWB. A mistura de cores de F-AWB e A-AWB vale para o JPEG e a prévia. O modo fixo também altera o balanço de branco registrado nos metadados do DNG.

Adicionamos o coreano e o português do Brasil aos menus e às descrições dos 60 filmes. O site, os arquivos README e os 22 manuais com telas em cada idioma agora estão disponíveis em 11 idiomas.

Y.Zhang testou a v3.30 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica.

[**Darkroom 9 v3.22**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.22) · Em nove filmes para luz de tungstênio, como o 800T e o 5219, o T-AUTO usa o balanço de branco automático da câmera quando as condições indicam luz do dia. À noite, mantém 3200 K. Ajuste o relógio da câmera para a hora local.

[**Darkroom 9 v3.21**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.21) · Os menus e as descrições dos 60 filmes seguem o idioma selecionado na câmera. Os nomes comerciais mantêm a grafia original.

[**Darkroom 9 v3.2**](https://github.com/YifanZhang828/Darkroom-9/releases/tag/v3.2) · Primeira versão pública para a Leica M9. Inclui 60 simulações de filme, rolos virtuais de 24 ou 36 fotos e HDR JPEG processado na câmera.

## Perguntas frequentes

**Em quais câmeras posso usar o Darkroom 9?**

Y.Zhang testou a v3.43 em uma Leica M9 colorida original. Todos os testes passaram. Você pode atualizar diretamente da versão Leica 1.216 e voltar a ela com o arquivo oficial da Leica. Um usuário confirmou que atualizou sua M9-P para o Darkroom 9 v3.30 com sucesso. Outro usuário relatou que conseguiu instalar e usar o Darkroom 9 na sua M-E (Typ 220). A M9-P e a M-E (Typ 220) têm hardware quase idêntico ao da M9 e usam exatamente o mesmo arquivo de firmware Leica 1.216. A atualização, a inicialização e a restauração funcionaram no simulador da plataforma comum. A instalação e a restauração podem falhar. Esta avaliação não inclui a M-E (Typ 240). A M Monochrom não é compatível.

**O Darkroom 9 é gratuito?**

Sim, para uso pessoal e não comercial. Y.Zhang desenvolveu o projeto de forma independente da Leica.

**Qual arquivo ZIP devo baixar?**

Descompacte [Darkroom-9-v3.43-Firmware.zip](https://github.com/YifanZhang828/Darkroom-9/releases/download/v3.43/Darkroom-9-v3.43-Firmware.zip) e abra Start.html. Leia o guia de instalação antes de atualizar. Ele também explica como restaurar o firmware Leica.

**Posso trocar de filme entre as fotos?**

Sim, no modo de foto única. Com um rolo carregado, termine o rolo ou encerre-o antes de trocar de filme.

## Atualizações e sugestões

O Darkroom 9 continua em desenvolvimento. Se quiser sugerir um filme ou contar como foi fotografar com a M9, escreva em [GitHub Issues](https://github.com/YifanZhang828/Darkroom-9/issues).

## Agradecimentos

Agradeço a [LiJianle](https://github.com/LiJianle) pelo Leica M9 Pro Max v1.3, que serviu de base para o Darkroom 9.

[Créditos e agradecimentos](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md)

## Aviso de responsabilidade

Testei a v3.43 na minha Leica M9. A experiência pode variar de uma câmera para outra.

A instalação pode causar perda de dados ou impedir a inicialização da câmera. Você assume os riscos de instalação e uso. Nos limites permitidos por lei, não me responsabilizo por danos ou perda de dados.

O Darkroom 9 é um projeto independente, sem vínculo ou endosso da Leica Camera AG.

---

**Darkroom 9 · Y.Zhang**

Gratuito para uso pessoal e não comercial.

[Termos de uso](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/TERMS.md) · [Licença](https://github.com/YifanZhang828/Darkroom-9/blob/main/LICENSE) · [Créditos](https://github.com/YifanZhang828/Darkroom-9/blob/main/Legal/CREDITS.md) · [Todas as versões](https://github.com/YifanZhang828/Darkroom-9/releases)

© Y.Zhang
