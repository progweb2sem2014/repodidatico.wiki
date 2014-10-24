Nesta aula, vamos trabalhar dois tópicos: o **workflow de assets** (criação, importação, ferramentas úteis) e **como salvar e recuperar dados localmente**.

## Workflow de assets

Todo asset carregado durante o `preload` passa pela classe [`Phaser.Loader`](http://docs.phaser.io/Phaser.Loader.html). Vale a pena dar uma olhada em algumas de suas funções.

#### Imagens

#### Spritesheets

#### Tilemaps

Para caarregar mapas, são necessárias duas informações diferentes: o *tilemap*, com as informações sobre a disposição dos tiles no level em questão, e o *tileset*, que é a imagem de referência.

#### Sons

#### Atlas


## Dados locais

Para guardar dados localmente, podemos usar a funcionalidade `localStorage`, definida e suportada nos browsers mais modernos. O seu funcionamento é bastante simples.

```javascript
// para gravar
localStorage.setItem('nomeInfo', 'conteudo');
// para recuperar
localStorage.getItem('nomeInfo');
```

O `localStorage` guarda apenas strings, então, para guardar um objeto mais complexo, é necessário transformá-lo em JSON (formato de objeto serializado). Veja o exemplo abaixo.

```javascript
// para guardar
localStorage.setItem('chaveMeuObjeto', JSON.stringify(meuObjeto));
// para recuperar
meuObjeto = JSON.parse(localStorage.getItem('chaveMeuObjeto'));
```