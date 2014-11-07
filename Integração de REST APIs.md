Nesta aula, vamos conhecer o que são REST APIs e como acessar (de forma básica) as APIs de serviços populares como Facebook e Twitter.

## REST APIs

APIs (*interfaces para programação de aplicações*) do tipo REST são um tipo de protocolo para a comunicação enttre cliente e servidor. Seus principais diferenciais são:

+ Cada pedido é independente de outros e não exige que o servidor guarde dados entre pedidos (estado)
+ Interface padrão: comandos GET (buscar), POST (escrever), PUT (sobre-escrever), DELETE (apagar)
+ Uso de resultados e informações em formatos hipermídia / hipertexo: HMTL, XML, JSON
+ Sintaxxe universal, através do uso de endereços URI (*Universal Resource Identifier*)

A arquitetura de API que segue esses princípios é bastante utilizada para serviços web, ou seja, como forma de acessar e escrever informações no banco de dados de serviços hospedados em servidores remotos e públicos. Assim, serviços web podem agregar valor ao permitir que outros serviços secundários integremse à sua rede. Por exemplo, jogos que se conectam ao Facebook para accessar os amigos de um usuário e realizar cross-promotion.

Para ter mais controle em relação a quem acessa as informações de seus banco de dados, é comum que provedores de serviços exijam que todo acesso à seus serviços sejam autenticados, ou seja, estejam associados a uma chave ou autorização em seu banco.

### Facebook e Twitter

Usa autorização OAuth e exige cadastro do desenvolvedor em uma central de desenvolvedores. É então gerada uma chave (*API key*) que é usada para identificar todos os pedidos feitos por esse aplicativo e rastrear sua utilização.

## Saiba mais

+ [REST](http://pt.wikipedia.org/wiki/REST)
+ [REST (EN)](http://en.wikipedia.org/wiki/Representational_state_transfer)
