Nesta aula vamos aprofundar um pouco o planejamento e implementação de inputs multi-plataforma em Phaser. Também vamos dedicar algum tempo à discussão e trabalho nos jogos coletivos.

## Inputs multi-plataforma

Exitem duas etapas principais para o desenvolvimento de sistemas de input multi-plataformas. Primeiro, é importante desacoplar as ações no mundo do jogo de um tipo de entrada. Segundo, é importante associar essa nova camada de abstração a cada uma das plataformas desejadas, adaptando conforme necessário. Para ajudar nesse processo, vamos trabalhar com a criação de objetos para auxiliar nosso input.

A própria biblioteca também agrupa uma série de funcionalidade de input dentro do próprio `Sprite`, na propriedade `sprite.input`, do tipo `InputHandler`. A documentação desta classe está disponível [aqui](http://docs.phaser.io/Phaser.InputHandler.html#toc0).

+ Docs: [Phaser.Input](http://docs.phaser.io/Phaser.Input.html)
+ Docs: [Phaser.InputHandler](http://docs.phaser.io/Phaser.InputHandler.html)
+ Docs: [Phaser.Key](http://docs.phaser.io/Phaser.Key.html)
+ Docs: [Phaser.Keyboard](http://docs.phaser.io/Phaser.Keyboard.html)
+ Docs: [Phaser.Pointer](http://docs.phaser.io/Phaser.Pointer.html)
+ Docs: [Phaser.Mouse](http://docs.phaser.io/Phaser.Mouse.html)
+ Docs: [Phaser.Gamepad](http://docs.phaser.io/Phaser.Gamepad.html)

#### Teclado

+ Exemplo: [usando teclas direcionais](http://examples.phaser.io/_site/view_full.html?d=input&f=cursor+key+movement.js&t=cursor%20key%20movement)
+ Exemplo: [teclas com funções](http://examples.phaser.io/_site/view_full.html?d=input&f=keyboard+hotkeys.js&t=keyboard%20hotkeys)
+ Exxemplo: [bloquear eventos-padrão do browser](http://examples.phaser.io/_site/view_full.html?d=input&f=override%20default%20controls.js&t=override%20default%20controls&phaser_version=v2.1.2&)

#### Mouse e toque

Phaser usa o conceito de *pointer* tanto para o mouse quanto para interfaces de toque. A classe Pointer guarda uma série de informações relativas à posição, velocidade, id e estado dos eventos de toque e mouse.

+ Exemplo: [eventos de mouse/toque](http://examples.phaser.io/_site/view_full.html?d=input&f=button+open+popup.js&t=button%20open%20popup)
+ Exemplo: [toque fora do jogo](http://examples.phaser.io/_site/view_full.html?d=input&f=out+of+game.js&t=out%20of%20game)
+ Exemplo: [multi-toque](http://examples.phaser.io/_site/view_full.html?d=input&f=multi+touch.js&t=multi%20touch).
+ Exemplo: [joystick por toque](http://examples.phaser.io/_site/view_full.html?d=input&f=touch+joystick.js&t=touch%20joystick)

#### Gamepad

O Phaser tem suporte a gamepads, como de XBox 360 ou qualquer outro conectado ao dispositivo PC. No entanto, este suporte ainda é experimental e instável.

+ Exemplo: [tela de teste de gamepad](http://examples.phaser.io/_site/view_full.html?d=input&f=gamepad+debug.js&t=gamepad%20debug)
+ Exemplo: [múltiplos gamepads](http://examples.phaser.io/_site/view_full.html?d=input&f=gamepad%20multiple%20pads.js&t=gamepad%20multiple%20pads&phaser_version=v2.1.2&)

## Oficina de jogo coletivo

Discussão dos SGDDs.

Trabalho nos jogos e plantão de dúvidas.
