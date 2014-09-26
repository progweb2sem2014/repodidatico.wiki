Na aula de hoje (26/09), vamos trabalhar duas frentes relativas aos jogos individuais: [repensar o escopo](#pensando-o-escopo) de nossas ideias e analisar/estudar os [sistemas e features](#sistemas-e-features) que queremos incorporar.

## Pensando escopo

Levando em conta as aulas que não tivemos desde o início do semestre, penso ser necessário repensar o escopo ddo que vamos realizar como jogo individual. Por isso, proponho de criarmos, por grupo, um objetivo específico de criar uma **fatia** do jogo. Existem dois tipos de recortes mais recorrentes, explicados abaixo, e vamos ver, caso a caso, como proceder.

### Fatia vertical

É o tipo de recorte mais parecido com uma demo. O foco está em criar uma experiência parecida com a desejada no produto final, mas mostrando apenas uma pequena parte do jogo. Poderiam ser os primeiros 2 minutos num jogo pequeno, ou a primeira fase.

### Fatia horizontal

Uma fatia horizontal representa um recorte em torno de um sistema. Por exemplo: uma fatia horizontal de interfaces seria um protótipo que já implementa, de forma próxima ao produto final, todo o sistema de interfaces do jogo, mesmo que o resto do jogo não esteja pronto. Dessa forma, o usuário/jogador pode ter uma ideia bem avançada do funcionamento desse ssitema em paralelo ao resto do desenvolvimento.

## Sistemas e features

Analisando os SGDDs, percebemos que vários jogos apresentam sistemas parecidos. Para melhor desenvolver esses sistemas, é interessante analisá-los em conjunto, dando alguns direcionamentos sobre sua implementação.

### Menus

Telas com menus são apenas [**estados**](http://docs.phaser.io/Phaser.State.html) especializados. Já vimos a criação de estados no exemplo da Pescaria e podemos ver abaixo alguns outros elementos que podemos incluir em nossos menus.

+ [Botão ativado por clique](http://examples.phaser.io/_site/view_full.html?d=buttons&f=action%20on%20click.js&t=action%20on%20click&phaser_version=v2.1.1&)
+ [Documentação da classe Button](http://docs.phaser.io/Phaser.Button.html)

### Grupos

Para organizar a interação com muitos objetos semelhantes sem perder o controle e nem afetar a performance, o Phaser usa a ideia de [**grupos**](http://docs.phaser.io/Phaser.Group.html). Eles podem funcionar tanto a partir de um conceito de layer, para agrupar objetos e renderizá-los em ordem, ou como forma de facilitar a definição de lógica para vários objetos. Vale a pena conferir os exemplos abaixo.

+ [Criando grupos](http://examples.phaser.io/_site/view_full.html?d=groups&f=create%20group.js&t=create%20group&phaser_version=v2.1.1&)
+ [Removendo elementos de um grupo](http://examples.phaser.io/_site/view_full.html?d=groups&f=remove.js&t=remove&phaser_version=v2.1.1&)
+ [Reciclando membros de um grupo para economizar performance](http://examples.phaser.io/_site/view_full.html?d=groups&f=recycling.js&t=recycling&phaser_version=v2.1.1&)

### Colisões

Na maior parte dos SGDDs, a colisão de um obejto com outro gerava dois efeitos diversos: engatilhar lógicas específicas, como pegar powerup ou matar o personagem, ou servir como obstáculo bloqueando um personagem. Abaixo temos exemplos de ambos.

+ [Colisão de um sprite com grupos](http://examples.phaser.io/_site/view_full.html?d=arcade%20physics&f=sprite%20vs%20group.js&t=sprite%20vs%20group&phaser_version=v2.1.1&)
+ [Colisão com as bordas da tela](http://examples.phaser.io/_site/view_full.html?d=sprites&f=collide%20world%20bounds.js&t=collide%20world%20bounds&phaser_version=v2.1.1&)

### Teclado e mouse

+ [Exemplo top-down com controle por teclado](http://examples.phaser.io/_site/view_full.html?d=input&f=cursor%20key%20movement.js&t=cursor%20key%20movement&phaser_version=v2.1.1&)
+ [Exemplo: movimento lateral por teclado](http://examples.phaser.io/_site/view_full.html?d=input&f=keyboard.js&t=keyboard&phaser_version=v2.1.1&)
+ [Exemplo: controle por mouse](http://examples.phaser.io/_site/view_full.html?d=arcade%20physics&f=accelerate%20to%20pointer.js&t=accelerate%20to%20pointer&phaser_version=v2.1.1&)

### Sprites animados

Abaixo está o código para a importação de um sprite animado simples.

```js
function preload() {
    game.load.spritesheet('mummy', 'assets/sprites/metalslug_mummy37x45.png', 37, 45, 18);
}

function create() {
    var mummy = game.add.sprite(300, 200, 'mummy');
    mummy.animations.add('walk');
    mummy.animations.play('walk', 20, true);
}
```

+ [Exemplo: carregando uma spritesheet](http://examples.phaser.io/_site/view_full.html?d=animation&f=sprite%20sheet.js&t=sprite%20sheet&phaser_version=v2.1.1&)
+ [Exemplo: criando animações em um grupo](http://examples.phaser.io/_site/view_full.html?d=animation&f=group%20creation.js&t=group%20creation&phaser_version=v2.1.1&)

### Tilemaps

O Phaser permite importar tilemaps criados com a ferramenta gratuita [Tiled](http://www.mapeditor.org/). É uma ferramenta bastante sólida para level design 2D, permitindo posicionar objetos além de tiles. Mais informações sobre tilempas no Phaser podem ser vistas na [documentação](http://docs.phaser.io/Phaser.Tilemap.html).

+ [Mapa com colisões e perspectiva top-down](http://examples.phaser.io/_site/view_full.html?d=tilemaps&f=csv%20map%20collide.js&t=csv%20map%20collide&phaser_version=v2.1.1&)
+ [Tilemap com visãao lateral](http://examples.phaser.io/_site/view_full.html?d=tilemaps&f=sci%20fly.js&t=sci%20fly&phaser_version=v2.1.1&)
+ [Tiles específicos podem ter callbacks, para usos como espinhos, etc.](http://examples.phaser.io/_site/view_full.html?d=tilemaps&f=tile%20callbacks.js&t=tile%20callbacks&phaser_version=v2.1.1&)

### Movimento direto

Esse tipo de movimento seria o usado para criar personagens NPC ou para criar pequenas animações.

+ [Exemplo de movimento direto](http://examples.phaser.io/_site/view_full.html?d=arcade%20physics&f=direct%20body%20movement.js&t=direct%20body%20movement&phaser_version=v2.1.1&)

### Sons e música

+ [Exemplo de AudioSprites, úteis para efeitos sonoros](http://examples.phaser.io/_site/view_full.html?d=audio&f=audio+sprite.js&t=audio%20sprite)
+ [Exemplo de colocar uma música para tocar](http://examples.phaser.io/_site/view_full.html?d=audio&f=play%20music.js&t=play%20music&phaser_version=v2.1.1&)