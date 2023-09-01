# Flixel

## [FlxSprite](https://api.haxeflixel.com/flixel/FlxSprite.html)

### Gráficos
`FlxSprites` são apenas `FlxObjects`com a habilidade de mostrar algum gráfico. Estes são alguns jeitos de fazer isso:

##### `loadGraphic()`
Esta é a forma mais fácil de usar uma única imagem como seu FlxSprite. Usando o sistema de assets OpenFL no arquivo `project.xml`, você, de forma simples pode definir um caminho para a sua imagem enquanto o compilador faz o resto.

Exemplo:
```haxe
var player = new FlxSprite();
player.loadGraphic("assets/player.png");
add(player);
```

#### Animações
Ao carregar um gráfico para um FlxSprite, você consegue especificar que é um gráfico animado. Então, usando animações, você pode configurar animações e reproduzi-las.

Exemplo:
```haxe
// O gráfico do sprite será carregador do 'caminho/da/imagem.png' e é definido como permitido animações
sprite.loadGraphic('caminho/da/imagem/png', true);

// Adiciona uma animação chamada 'correr' para o sprite, usando os frames especificados
sprite.animation.add('correr', [0, 1, 2, 1]);

// Reproduz a animação 'correr'
sprite.animation.play('correr');
```