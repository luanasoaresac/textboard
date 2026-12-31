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
- Se quiser, preparar ao lado do texto o post de divulgação para LinkedIn, Instagram, Threads ou Twitter (X), com sugestões de hashtag e aviso de limite de caracteres

## Como funciona

A página inteira está no `index.html`, em HTML, CSS e JavaScript, sem etapa de instalação. Na demonstração, o que o visitante escreve fica guardado só no navegador dele. Em "Sobre a demo", o botão "Restaurar exemplos" volta ao estado inicial. As sugestões de hashtag seguem regras escritas na própria página: nenhum texto é enviado para fora.

## Como foi feito

Definição do problema, requisitos e decisões de interface são meus. O código foi escrito com o Claude, em conversa: eu descrevia o que precisava, testava e pedia os ajustes.

## Versões

### Versão 5, dezembro de 2026

- **Divulgação com foco na legenda:** ao abrir um card, a legenda fica no centro da tela, com data planejada, status, contador e hashtags. O artigo passa para a lateral, só para consulta
- **Consultar artigo:** o texto original abre em uma janela ao lado, para comparar com a legenda enquanto se escreve
- **Emojis e símbolos:** um botão insere os dois no ponto em que a pessoa está escrevendo
- **Status de agendador:** rascunho, agendado e publicado. O controle é manual, o painel não publica nas redes
- **Cards mais diretos:** mostram as redes e o título do artigo. Clicar em uma rede abre a legenda dela
- **Atalho entre as telas:** a chamada, dentro do artigo, tem um link para a Divulgação, e a seta volta para onde a pessoa estava

### Versão 4, dezembro de 2026

- **Uma rede por vez:** a chamada para a leitura virou abas. Cada rede tem um texto só, e a coluna lateral deixou de crescer a cada post
- **Hashtags que se renovam:** o painel mostra cinco sugestões. Quem não gosta de uma fecha e recebe outra no lugar, até completar a quantidade ideal da rede. Também dá para criar as próprias
- **Botões flutuantes:** o modo claro e escuro e o "Sobre a demo" ficam no canto inferior esquerdo em todas as telas
- **Cards mais limpos:** a tela de artigos mostra só o título e a data


### Versão 3, dezembro de 2026

- **Hashtags por rede:** o painel lê título, subtítulo, texto e assuntos e sugere hashtags para a rede escolhida. A pessoa usa, ignora ou digita as próprias
- **Limite de caracteres:** um anel enche conforme a pessoa escreve. Perto do fim aparece quanto falta e, se passar, o número fica vermelho e negativo
- **Exclusão mais segura:** a confirmação tem botões do mesmo tamanho, com o de excluir em vermelho e uma lixeira. Clicar fora fecha sem mudar nada
- **Link da postagem:** saiu da tela de escrita e foi para a aba Divulgação. Na versão 4, saiu de lá também
- **Redes mais enxutas:** ficaram LinkedIn, Instagram, Threads e Twitter (X)
- **Modo claro e escuro no editor:** agora dá para trocar sem sair do texto
- **Aviso da demonstração:** virou um botão flutuante, que abre e fecha
- **Ajustes visuais:** mais respiro entre a seta e a borda nos campos de seleção

### Versão 2, dezembro de 2026

- **Modo claro e escuro:** botão ao lado da busca, que lembra a escolha de quem usa
- **Nova cor de destaque:** o azul deu lugar ao rosa, com um tom para cada modo, para manter a leitura confortável
- **Botão de novo texto:** ficou redondo, só com o sinal de mais, e mostra o nome ao passar o mouse. A tela ganhou espaço sem perder a explicação
- **Para qualquer texto:** o painel deixou de falar só de newsletter, e a divulgação no LinkedIn passou a ser opcional

### Versão 1, dezembro de 2026

- Primeira versão publicada, criada para organizar meus próprios textos
- Etapas em colunas, editor de texto, assuntos com filtro, área de divulgação com hashtags e painel de evolução
- Ajustes feitos durante o uso: a área de divulgação foi para a lateral, para não sumir em textos longos, e os assuntos passaram a valer para todos os textos

## Próximos passos

- Mudança de cores, para o usuário poder personalizar


## Licença

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br): você pode usar, compartilhar e adaptar este projeto, desde que dê o crédito e indique o que mudou. Não é permitido o uso comercial, como vender o projeto ou uma versão modificada dele. Para uso comercial, fale comigo. O texto completo está no arquivo [LICENSE](LICENSE).

Sugestão de crédito: "Baseado no [Text Board](https://github.com/luanasoaresac/textboard), de Luana Soares".

A fonte [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk), do Google Fonts, é gratuita e tem licença aberta (SIL Open Font License). A biblioteca DOMPurify também tem licença própria.

## Créditos

Criado e mantido por [@luanasoaresac](https://github.com/luanasoaresac). Código escrito com o Claude, da Anthropic. Referência visual: [Tweek](https://tweek.so/).
