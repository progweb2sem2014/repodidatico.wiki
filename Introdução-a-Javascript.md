### Sintaxe

#### Tipos de dados básicos

Uma variável pode mudar de tipo de dado durante a execução. Os tipos primitivos básicos são:

```js
number, boolean, string, object
```

#### Declaração de variáveis

Variáveis podem ser declaradas em qualquer lugar do código. Se forem declaradas dentro de uma função, serão locais a essa função. Variáveis não têm seu tipo declarado.

```js
var nome = “enric”;
var idade = 27;
var controle = true; // ou false
var x, y, z;
```

#### Operadores

+ Atribuição: =
+ Igualdade e desigualdade: == ou ===, !=
+ Operadores lógicos: &&, ||, !
+ Incremento e decremento: ++, +=, --, -=

#### Repetição

```js
while (<condicao>) { … }

do { …  } while (<condicao>); 

for (<variavel> = <valor inicial>; <variavel> <= <condicao> ; <variavel>++) { …  }
```

#### Decisão / desvio de fluxo

```js
if (<condicao>) { … }

if (<condicao>) { … } else { … }

switch (<variavel>) { case <valor1> : … break; case <valor2> : … break; }
```

#### Funções e procedimentos

```js
function NomeFuncao (parametro1, parametro2) {
   return <valor>; // nao eh obrigatorio
}
```

#### Vetor

Vetores são dinâmicos e aceitam valores de vários tipos (heterogêneos).

```js
var Exemplo1 = [1, “bob”, true, 4, 5]; // declaração literal de vetor

var Exemplo2 = new Array(<tamanho>); // declaracao por objeto Array
```

---

### Orientação a objetos

A orientação a objetos é um paradigma de análise, projeto e programação de sistemas de software baseado na composição e interação entre diversas unidades de software chamadas de objetos. Na programação orientada a objetos, implementa-se um conjunto de classes que definem os objetos presentes no sistema de software. Cada classe determina o comportamento (definido nos métodos) e estados possíveis (atributos) de seus objetos, assim como o relacionamento com outros objetos.

##### Classe

Classe representa um conjunto de objetos com características afins. Uma classe define o comportamento dos objetos através de seus métodos, e quais estados ele é capaz de manter através de seus atributos. *Exemplo de classe: Os seres humanos.*

##### Subclasse

Subclasse é uma nova classe que herda características de sua(s) classe(s) ancestral.

##### Objeto / instância

Objeto / instância de uma classe. Um objeto é capaz de armazenar estados através de seus atributos e reagir a mensagens enviadas a ele, assim como se relacionar e enviar mensagens a outros objetos. *Exemplo de objetos da classe ``` Humano```: João, José, Maria.*