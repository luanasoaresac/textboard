# Text Board

![Tela inicial do Text Board, com os textos organizados em colunas por etapa](capa.png)

[Abrir a demonstração](https://luanasoaresac.github.io/textboard/)

Painel para organizar textos de qualquer tipo, da primeira ideia à versão final. Serve para artigos, posts de redes sociais, roteiros ou o que você estiver escrevendo. Esta é a versão de demonstração, com textos fictícios.

## O problema

Quem escreve com frequência acaba com rascunhos, datas e ideias espalhados. O painel junta tudo em um lugar só.

## O que dá para fazer

- Acompanhar cada texto por etapa: planejamento, em desenvolvimento, em revisão, finalizado, publicado, cancelado e algum dia
- Escrever com título, subtítulo, negrito, itálico, links, listas e imagens
- Marcar assuntos e filtrar os textos por eles
- Ver a evolução: textos concluídos por mês, palavras escritas e assuntos mais citados
- Alternar entre modo claro e escuro
- Se quiser, preparar ao lado do texto um post de divulgação, com sugestões de hashtags para o LinkedIn

## Como funciona

A página inteira está no `index.html`, em HTML, CSS e JavaScript, sem etapa de instalação. Na demonstração, o que o visitante escreve fica guardado só no navegador dele. O botão "Restaurar exemplos" volta ao estado inicial.

## Como foi feito

Definição do problema, requisitos e decisões de interface são meus. O código foi escrito com o Claude, em conversa: eu descrevia o que precisava, testava e pedia os ajustes.

## Versões

### Versão 2, dezembro de 2026

- **Modo claro e escuro:** botão ao lado da busca, que lembra a escolha de quem usa
- **Nova cor de destaque:** o azul deu lugar ao rosa, com um tom para cada modo, para manter a leitura confortável
- **Botão de novo texto:** ficou redondo, só com o sinal de mais, e mostra o nome ao passar o mouse. A tela ganhou espaço sem perder a explicação
- **Para qualquer texto:** o painel deixou de falar só de newsletter, e a divulgação no LinkedIn passou a ser opcional

### Versão 1, dezembro de 2026

- Primeira versão publicada, criada para organizar meus próprios textos
- Etapas em colunas, editor de texto, assuntos com filtro, área de divulgação com hashtags e painel de evolução
- Ajustes feitos durante o uso: a área de divulgação foi para a lateral, para não sumir em textos longos, e os assuntos passaram a valer para todos os textos

## Licença

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br): você pode usar, compartilhar e adaptar este projeto, desde que dê o crédito e indique o que mudou. Não é permitido o uso comercial, como vender o projeto ou uma versão modificada dele. Para uso comercial, fale comigo. O texto completo está no arquivo [LICENSE](LICENSE).

Sugestão de crédito: "Baseado no [Text Board](https://github.com/luanasoaresac/textboard), de Luana Soares".

A fonte Hanken Grotesk e a biblioteca DOMPurify, usadas na página, têm licenças próprias.

## Créditos

Criado e mantido por [@luanasoaresac](https://github.com/luanasoaresac). Código escrito com o Claude, da Anthropic. Referência visual: [Tweek](https://tweek.so/).
