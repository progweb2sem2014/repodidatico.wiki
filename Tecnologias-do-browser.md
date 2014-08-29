Nesta aula, vamos ver na prática como diferentes tecnologias se combinam dentro do browser.

### [HTML](http://en.wikipedia.org/wiki/HTML)

É uma linguagem de marcação baseada em *tags* (etiquetas) que definem tipos de informação e seu conteúdo para que um browser passa mostrá-los ao usuário. Documentos html são a base para a web, pois eles são o hub onde outros arquivos são interligados no browser. Abaixo, um exemplo simples de arquivo HTML.

```html
<!DOCTYPE html>
<html>
    <!-- isto é um comentário -->
    <head>
        <meta charset="UTF-8">
        <title>Título da página</title>
    </head>
    <body>
        <p class="exemplo">Parágrafo com conteúdo</p>
    </body>
</html>
```

Aqui está uma lista das principais tags de HTML:

+ **head** : marca o início e fim de informações meta, como caracteres autorizados, folhas de estilo, palavras-chave.
+ **title** : título da página.
+ **body** : onde está o conteúdo que é mostrado no corpo da página.
+ **script** : tag para marcar trechos de script variados, como Javascript, dentro do próprio arquivo HTML.
+ **link** : tag que indica um arquivo externo sendo referenciado pelo arquivo HTML, como folhas de estilo e scripts. 
+ **style** : marca trechos de código que define estilo visual da página.
+ **img** : define uma imagem a ser carregada de um arquivo externo.
+ **canvas** : tag que define uma área para conter gráficos desenhados por código.
+ **div** : tag que define uma sub-divisão da página, prática para organizar o seu conteúdo.
+ **a** : tag que define um hyperlink.

Cada tag em HTML pode ter atributos, que especificam como ela funciona. Alguns atributos se aplicam a todas as tags, como **ids** e **classes** (ambos servem para nomear uma parte do conteúdo da página). Outros são específicos de algumas tags, como **src** (endereço de arquivo referenciado) ou **href** (endereço para link).

```html
<h1 id="manchete">Um dentista animal!</h1>

<p class="lide">Cachorro foge de casa em Campinas pra estudar odontologia em Botucatu. <a href="noticia.html">Saiba mais!</a></p>

```

### [CSS](http://en.wikipedia.org/wiki/Cascading_Style_Sheets)

É uma linguagem que define a apresentaçvão visual de elementos de uma página. Vale tanto para HTML quanto outras linguagens de marcação, como XML. O seu fuuncionamento básico se dá através de **seletores**, que definem os objetos nos quais um determinado estilo será aplicado (seja pela tag, por atributos ou posição relativa), e **propriedades**, onde o estado de cada característica desse objeto é definido. Veja o exemplo abaixo.

```css
/* seletor de paragrafo */
p {
    // propriedades alteradas
    color : #ff0000;
    font-weight : bold;
}
```

O código em CSS pode existir de diversas formas em uma página HTML: como aprte da prórpia página, delimitada por uma tag **<style>**, dentro de um arquivo externo conectado através da tag **<link>** ou como o atributo **style** de uma tag.

Outro aspecto importante do CSS é que as regras de estilo são aplicadas em castata, ou seja, regras definidas antes são aplicadas antes que regras posteriores e regras mais específicas tem prioridade sobre regras mais gerais. Veja o exemplo abaixo.

```css
body {
    color : red;
}

p {
    color : green;
}
/* nesse exemplo, os parágrafos serão verdes e  todos outros textos no corpo da página serão vermelhos. */
```

Mais referências e tutoriais sobre HTML e CSS [aqui](https://github.com/progweb2sem2014/repodidatico/wiki/Refer%C3%AAncias-e-tutoriais#html-e-css). Para fazer testes e praticar HTML e CSS, o [Codepen](http://codepen.io/) é uma boa alternativa.

### [Javascript (ou JS)](http://en.wikipedia.org/wiki/JavaScript)

É uma linguagem de programação de alto nível, que permite o uso de vários apradigmas de programação. É também dinâmica, orientada a objetos (através de protótipos), imperativa e funcional. É através de JS que criamos a maior parte da interatividade dentro de uma página no browser. O Javascript tem acesso a diferentes propriedades e informações contidas numa página e podemos criar **scripts** para manuseá-las.

Código em JS pode estar conectado a uma páginad e duas maneiras principais: através de tags **<script>** e de arquivos externos linkados com tags **<script>**. Exemplo abaixo.

```javascript
<script type="text/javascript">
function OlaMundo () {
    console.log("ola mundo");
}
</script>

<script src="olaMundo.js" />


```

Bibliotecas de JS