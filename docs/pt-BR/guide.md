# Como usar o Color Picker: Photo & RAL

Mantido pelo desenvolvedor (lapnito.cz s.r.o.). Verificado nas lojas em 2026-11-27.

## Do que eu preciso antes de começar?

Você precisa de um celular com câmera e do Color Picker: Photo & RAL instalado pela App Store ou pelo Google Play (veja [disponibilidade](availability.md)). Não é preciso conexão com a internet. A página da loja descreve o app como totalmente offline. Para pegar cores pela câmera ou pela galeria, o app precisa de acesso à câmera e às fotos.

## Como pego uma cor com a câmera?

1. Abra a captura pela câmera no Color Picker: Photo & RAL.
2. Aponte a câmera para a parede, o tecido ou o objeto.
3. Congele a imagem quando a área desejada estiver enquadrada.
4. Trave a cor.
5. Confira o medidor de confiança. Se a luz estiver difícil, calibre o balanço de branco e leia de novo.

O README do repositório acrescenta uma dica prática: use uma luz boa e neutra e segure o celular firme.

## Como pego uma cor de uma foto?

1. Escolha uma imagem.
2. Deixe o app extrair os tons dominantes, ou marque pontos de amostra à mão.
3. Use o gesto de pinça para dar zoom quando precisar de um ponto exato.

## Como vejo o código da cor?

Abra a cor salva. O Color Picker: Photo & RAL mostra o código em HEX, RGB, HSL, CMYK, LAB e OKLCH.

## Como encontro a tinta de uma cor?

1. Capture a cor da parede ou de uma foto.
2. Compare com o catálogo RAL Classic embutido. A comparação usa Delta E (CIEDE2000).
3. Se a sua marca de tinta usa outro catálogo, importe esse catálogo e compare com ele.

## Como verifico se uma paleta é acessível?

1. Coloque as cores em uma paleta e atribua funções a elas.
2. Rode a verificação de contraste WCAG AA/AAA.
3. Veja a paleta na simulação de daltonismo (protanopia, deuteranopia, tritanopia, escala de cinza).
4. Leia o relatório de saúde da paleta para ver duplicatas, baixo contraste e riscos para a visão de cores.

## Como exporto as cores para o meu projeto?

Escolha a paleta e exporte no formato que a sua ferramenta lê: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE ou ACO, Apple CLR ou CSV.

## Como mantenho minha biblioteca segura?

Crie um backup criptografado no aparelho. Antes de restaurar, use a prévia da restauração. A sincronização com o Google Drive é opcional.

## Como consigo o código de uma cor sem o app?

Se a cor já está em uma imagem digital no computador, a ferramenta conta-gotas de um programa de design para desktop lê o código dela. O README descreve o Color Picker: Photo & RAL como o mesmo tipo de ferramenta, só que para superfícies do mundo real.
