# Haxe

## Array

Uma Array é um armazenamento para valores. Você pode acessar usando índices ou com sua API.

Veja também: 
    - https://haxe.org/manual/std-Array.html
    - https://haxe.org/manual/lf-array-comprehension.html

### Construtor
`new()`
Cria uma nova array.

### Variáveis
`[apenas leitura] length:Int`
A largura da Array `this`.

### Métodos
`concat(a:Array<T>):Array<T>`
Retorna uma nova Array anexando os elementos de `a` para os elementos da Array `this`.
Esta operaçãonão modifica a Array `this`.
Se `a` é uma Array vazia `[]`, uma cópia da Array `this` é retornada.
Se o tamanho da Array retornada é igual a soma de `this.length` e `a.length`.
Se `a` é `null`, o resultado não é especificado.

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

##### `makeGraphic()`
Este método é uma maneira prática de fazer uma simples cor cheia para testar rapidamente uma simples feature ou ter uma forma básica.

Exemplo:
```haxe
var quadradoBranco = new FlxSprite();
quadradoBranco.makeGraphic(200, 200, FlxColor.WHITE);
add(quadradoBranco);
```

### Propriedades
#### Posição: x, y
Exemplo:
```haxe
quadradoBranco.x = 100;
quadradoBranco.y = 3000;

#### Tamanho: width, height (largura e altura)
Automaticamente define um `loadGraphic()` ou `makeGraphic()`, mudando isso afetará apenas a hitbox do sprite, use scale para mudar o tamanho de um gráfico.

Exemplo:
```haxe
// conseguir
var getLargura = quadradoBranco.width;

// definir
quadradoBranco.width = 100;
quadradoBranco.height = 100;
```

#### Escala
(FlxPoint) Muda o tamanho do gráfico do seu sprite. NOTA: A hitbox não é ajustada automaticamente, use `updateHitbox()` para isso (ou `setGraphicSize()`).

Exemplo:
```haxe
// Duas vezes maior
quadradoBranco.scale.set(2, 2);

// 50%
quadradoBranco.scale.set(0.5, 0.5);
```

#### Offset
(FlxPoint) Controla a posição da hitbox do sprite. Provavelmente precisa ser ajustado depois de mudar a largura, altura ou escala do sprite.

Exemplo:
```haxe
quadradoBranco.offset.set(50, 50);
```

#### Origem
(FlxPoint) Rotaciona o eixo. Padrão: centro.

ATENÇÂO: Se você mudar isso, os visuais e a colisão irão provavelmente ficar muito foras de sincronia se você fizer qualquer rotação.

Exemplo:
```haxe
// Rotaciona o canto ao topo esquerdo ao invés do centro
quadradoBranco.origin.set(0, 0);
```

#### Variáveis estáticas

***

`[estático] defaultAntialiasing:Bool = false`
O valor padrão para `antialiasing` entre todos os `FlxSprites`, padroniza para [false](https://github.com/MaevisS2/AprendizadoHaxe/wiki/B%C3%A1sico#bool).

Disponível desde a versão 5.0.0.

#### Construtor

***

`new(X:Float = 0, Y:Float = 0, ?SimpleGraphic:Null<FlxGraphicAsset>)`
Cria um `FlxSprite` para a posição especificada com o gráfico de um frame especificado. Se nada é providenciado, uma imagem 16x16 da logo do HaxeFlixel é usada.

Parâmetros:
|Variável|Função|
|---|-------------------------------|
|`X`| A posição X inicial do sprite |
|`Y`| A posição Y inicial do sprite |
|`SimpleGraphic`| O gráfico que você quer mostrar (OPCIONAL - apenas para coisas simples, NÃO use para images animadas!).|

#### Variáveis

***

`alpha:Float = 1.0`
Define a opacidade com números entre `0` e `1`.

Veja também:
- https://snippets.haxeflixel.com/sprites/alpha/

***

`animation:FlxAnimationController`
Classe que lida com a adição e reprodução de animações no sprite.

Veja também:
- https://snippets.haxeflixel.com/sprites/animation/

***

`antialiasing:Bool = defaultAntialiasing`
Controla se o objeto é suavizado quando rotacionado, afeta performance.

***

`[apenas leitura] bakedRotationAngle:Float = 0`
O ângulo minimo (fora de 360°) para cada o qual existe uma rotação cozida. Exemplo: `90` significa que existem 3 rotações cozidas no spritesheet. `0`se o sprite não tem nenhuma rotação cozida.

Vejá também:
- https://snippets.haxeflixel.com/sprites/baked-rotations/

***

`blend:BlendMode`

Modos de mesclagem, como no Photoshop ou qualquer outro, por exemplo: "multiply" (multiplicar), "screen" (tela), etc.

***

`clipRect:FlxRect`
Recorta retângulo para o sprite. Mudando as propriedades do retângulo diretamente não tem quaisquer efeitos, reatribua a propriedade para atualizá-lo (`sprite.clipRect = sprite.clipRect;`). Defina para `null` par descartar o clipping do frame gráfico.

***

`color:FlxColor = 0xffffff`

Pinta todo o aprite para uma cor (formato 0xRRGGBB) - similar ao OpenGL vertex colors. Você pode usar cores `0xAARRGGBB`, mas o valor alpha será simplesmente ignorado. Para mudar a opacidade, use `alpha`.

Veja também:
- https://snippets.haxeflixel.com/sprites/color

