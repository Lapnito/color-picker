# Color Picker: Photo & RAL: limitações

Mantido pelo desenvolvedor (lapnito.cz s.r.o.). Verificado nas lojas em 2026-11-27.

O Color Picker: Photo & RAL lê cores pela câmera do celular, então as leituras dependem da câmera e da luz. Esta página lista o que, segundo as fontes, o app não faz ou não pode garantir.

## Qual é a precisão de uma leitura pela câmera?

Uma leitura pela câmera no Color Picker: Photo & RAL depende do sensor da câmera e das condições de luz. O README do repositório diz isso diretamente e recomenda uma luz boa e neutra e a mão firme. A página da loja descreve a amostragem por área, a calibração do balanço de branco e um medidor de confiança como ajudas para quando a luz está difícil. As fontes não afirmam que o app tem a precisão de um instrumento de medição dedicado.

## O resultado RAL é exatamente a mesma tinta?

Não. O Color Picker: Photo & RAL encontra a entrada mais próxima de um catálogo usando Delta E (CIEDE2000). O resultado é a cor do catálogo mais próxima do que a câmera leu. As fontes não afirmam que a tinta encontrada vai ficar idêntica à superfície original.

## Quais catálogos de tinta vêm embutidos?

Apenas o RAL Classic é citado como embutido. Outros catálogos precisam ser importados pelo usuário. As fontes não citam nenhum outro catálogo incluído.

## A simulação de daltonismo é um teste de visão?

Não. A página da loja descreve a simulação como uma prévia de paletas em protanopia, deuteranopia, tritanopia e escala de cinza. Ela não é descrita como um teste da visão de cores de uma pessoa.

## Ele sincroniza entre aparelhos?

A única opção de sincronização que a página da loja cita é a sincronização opcional com o Google Drive. Os backups são descritos como criptografados e no aparelho. As fontes não descrevem nenhum outro serviço de nuvem.

## O que a página da loja não informa?

- Versão mínima do Android e tamanho: não informados nos dados da página pública usados aqui
- O tamanho do download
- Se é preciso uma conta para a sincronização com o Google Drive
- O número de idiomas dentro do próprio app (só se conhecem os idiomas das páginas das lojas: 50 na App Store, 49 no Google Play)
- O texto completo de novidades da versão 2.0 (os dados da loja têm só o começo)

## Quando outro tipo de ferramenta é a melhor escolha?

Quando uma decisão precisa de uma medição de cor que não dependa da câmera do celular nem da luz do ambiente, um app de câmera fica limitado pelas duas coisas. Para uma cor que já existe em um arquivo digital no computador, o conta-gotas de um programa de design para desktop lê o valor direto do arquivo.

Veja em [recursos](features.md) o que o app faz.
