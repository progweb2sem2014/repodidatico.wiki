Nesta aula vamos discutir e aprender mais sobre o processo de publicação, distruibuição e controle de qualidade de jogos na web.

## Publicação e distribuição

De forma resumida, para publicar um jogo web é necessário que o jogo esteja acessível através de um brower, ou seja, esteja hospedado em um servidor acessível através de uma URL. Existem algumas alternativas para preparar essa estrutura, agrupadas basicamente em dois grupos: plataformas terceirizadas e plataformas próprias.

### Em plataformas de terceiros

Essas plataformas são gerenciadas e mantidas por empresas especializadas. Exemplos são portais como Kongregate, Adult Swim e Armor Games. Essas platarformas geralmente se mantém através de anúncios e micro-vendas, repassando parte dessa renda para os desenvolvedores que colocal jogos em sua plataforma. Toda a parte técnica de hoospedar e dar acesso ao seu jogo é realizado pela própria plataforma, exigindo menos trabalho do desenvolvedor, mas tirando muita flexibilidade do processo.

### Em plataforma própria

Quando se hospeda o jogo web em um site próprio, seja hospedado em um servidor próprio ou terceirizado, algumas outras condições ganham importância em relação ao uso de serviços terceirizados.

+ Segurança
+ Consumo de banda
+ Carregamentos bem planejados
+ Uptime (tempo de serviço garantido)
+ Browser cache (tempo que deve manter uma cópia local)

Em serviços terceirizados, essas configurações são definidas pelo tipo de pacote contratado pelo desenvolvedor. Alguns serviços têm sistemas para escalar e alterar as configurações de acordo com a demanda, de forma flexível. Isso é interessante para momentos em que o jogo recebe mais vissitas (como após campanhas de marketing ou notícias populares), mas pode sair caro para o desenvolvedor se não for planejado de antemão.

## Controle de qualidade

Antes, durante e depois da publicação, é importante preparar o jogo (e seu contexto de publicação) para o encontro com seus jogadores finais. Falhas técnicas graves que afetem o funcionamento adequado, tanto em termos de gameplay como de features como salvar e carregar partidas, são muito negativas e devem ser tratadas com o cuidado devido. Outro aspecto importante a ser notado é a importância de otimizar, ou seja, tornar seu jogo mais estável e eficiente, antes de lançá-lo. Nessa etapa do desenvolvimento é essencial a prática de um controle de qualidade cuidadoso.

Testes simples que podem ser feitos e que cobrem vários cenários comuns são:

+ Rodar o jogo com medidores de performance ativos (ver [phaser-debug](https://github.com/englercj/phaser-debug))
+ Deixar o jogo rodando por um período grande de tempo
+ Alternar entre tabs do navegador várias vezes
+ Rodar o jogo em máquinas diferentes e dispositivos móveis
+ Jogar até o final do jogo em máquinas diferentes

É essencial criar um canal de comunicação efetivo entre os desenvolvedores e os jogadores, para que o processo de corrigir problemas seja transparente e mostre a preocupação do desenvolvedor com seus usuários. Além de contatos visíveis e de fácil acesso, também é comum deixar algum tipo de link ou botão para um formulário de bug collection ou de feedback geral. Existem ferramentas dedicadas para bug tracking e controle de qualidade, como [JIRA](https://www.atlassian.com/software/jira) ou [BugZilla](http://www.bugzilla.org/), que podem ser bastante úteis em projetos grandes. Em projetos menores, um simples formulário web (um [Google Form](http://www.google.com/forms/about/), por exemplo), já pdoe ser o suficiente.

![Form de coleção de feedback](https://dl.dropboxusercontent.com/u/18325132/IMGS/dropbox_request.png)

Outro tipo de ferramenta que pode ser bastante útil são ferramentas de logging. Logging é o nome dado à criação de registros de partidas, ou seja, quando eventos relevantes acontecem, são registrados para análise posterior. Isso é útil para analisar o gameplay, mas também para encontrar erros e falhas técnicas comuns. Por exemplo, se todos os jogadores acabam morrendo na sua terceira fase, pode ser que exista alguma falha de programação como causa. Uma alternativa razoavelmente simples de adotar, apesar de limitada, é o próprio [Google Analytics](http://www.google.com/analytics/), mas também existem bibliotecas dedicadas como [Clay.io](clay.io/development-tools).

## Saiba mais

+ Vídeo: [Dicas sobre publishing e cache](http://www.gdcvault.com/play/1015669/A-Practical-Guide-to-Building)
+ Artigo: [Logging em html (EN)](http://devmag.org.za/2011/01/25/make-your-logs-interactive-and-squash-bugs-faster/)