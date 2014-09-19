Neste exercício, vamos ver como criar um jogo de pequeno escopo usando a ferramenta Phaser. O código completo está no repositório para download, na pasta `Exemplo_Pescaria`. A [documentação mais detalhada de cada linha de códico está disponível nesta página](https://dl.dropboxusercontent.com/u/18325132/Exemplo_FishingDerby/docs/a_pescaria.html).

## Planejamento

Para começar, vamos definir o jogo que vamos criar. No caso, será um remake de um clássico de Atari chamado [Fishing Derby](http://en.wikipedia.org/wiki/Fishing_Derby). 

![Tela da versão de Atari.](http://upload.wikimedia.org/wikipedia/en/7/72/Fishing_Derby_Atari_2600_screenshot1a.png)

Basicamente, dois jogadores competem pescando peixes o mais rápido possível: quem pescar 100kg primeiro, ganha. Os jogadores controlam os anzóis tentando encostar nos peixes e depois puxá-los até a superfície.

Antes de abrir o editor de texto sair programando, é importante analisar o jogo e fazer algumas perguntas.

### Fluxo: telas e estados

+ **Em que etapas o jogo pode ser dividido?** O jogo tem uma apresentação, depois o momento da competição entre os jogadores e depois um momento de recompensa para quem ganhou. É um jogo simples, com uma única etapa mais interativa.
+ **Quantas telas são necessárias?** Uma tela inicial, com o nome do jogo, outra em que o jogo em si acontece e outra que mostra o resultado da disputa.

### Regras

+ **Como o jogo começa?** Os dois anzóis perto da superfície, nenhum peixe na tela ainda, e com os dois jogadores com 0kg na sua pontuação.
+ **Qual é o objetivo do jogo?** Pescar peixes (encostando neles com o anzol vazio e depois arrastar até a superfície) até somar 100kg.
+ **Como os jogadores interagem?** Os jogadores controlam os anzóis usando as teclas direcionais (jogador 2) e as teclas WASD (jogador 1).
+ **Quando o jogo acaba?** Assim que um jogador arrastar um peixe para a superfície e a soma dos pesos completar 100kg o jogo acaba.

### Objetos
+ **Que tipos de objetos encontramos?** Temos dois tipos de objetos dinâmicos: peixes, que começam fora da tela e andam horizontalmente até saírem dela, e anzóis, que estão sempre na área visível embaixo da superfície.
+ **Quais são seus sub-tipos?** Temos peixes de vários tamanhos, todos com posições iniciais e pontuação diferentes. A velocidade de cada peixe é aleatória, sem depender de seu tipo.
+ **Quais são as ações que realizam?** Os anzóis se movimentam de acordo com o input dos jogadores, e coolidem com as paredes, com os peixes e com a superfície da água. Os peixes se movimentam com velocidade constante, e quando colidem com o anzol param de se movimentar autonomamente.
+ **Qual é o seu ciclo de vida?** Os anzóis estão sempre na tela, nunca são destruídos. Cada peixe surge numa posição fora da tela, seja à esquerda ou direita, e nada em direção ao outro lado da tela, até desaparecer quando não está mais visível.

## Programação

Primeiro, temos de criar um projeto vazio com todos os elementos que precisamos. Basicamente: um arquivo html e um arquivo de Javascript. Dentro do arquivo html faremos referências ao arquivo Javascript com nossa lógica de programação e a outro arquivo com a bibliotecca Phaser.

### Passo-a-passo

1. Criar um objeto `Phaser.Game`, que gerencia o nosso jogo.
2. Criar objetos segundo a estrutura do `Phaser.State` para gerenciar as telas e estados do jogo. Cada um desses estados tem funções para carregar arquivos externos (`preload()`), inicializar o estado (`create()`) e para processar alterações a cada frame (`update()`).
3. Definir algumas variáveis globais, acessíveis em todos os estados.
3. Definir como serão as funções do estado do menu inicial.
4. Importar e adicionar ao jogo arquivos de imagens externos.
5. Criar textos e outros objetos necessários.
3. Definir como serão as funções do estado do jogo.
   5. Criar os objetos dinâmicos: anzol, peixes. Para os peixes, acaba se tornando necessário uma função específica, já que é usada muitas vezes.
   6. Verificar o input do jogador
   6. Aplicar movimento nos anzois de acordo com o input
   7. Checar e tratar colisões, fazendo alterações lógicas necessárias
   8. Importar sons e tocar quando necessário
   9. Checar se o jogo já deve acabar.
3. Definir o estado de fim de jogo.