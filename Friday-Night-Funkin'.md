O que é preciso saber para modificar o FNF
# Sprites
## Criando o Sprite

Para criar um sprite, usamos o tipo de variável `FlxSprite`, onde armazena as posições `x` e `y` e o gráfico do sprite. Para criar um sprite, use o seguinte código:
```haxe
var nomedosprite:FlxSprite = new FlxSprite();
```

## Definindo a Imagem do Sprite
Com o sprite criado, podemos carregar um gráfico para o sprite da seguinte forma:
```haxe
nomedosprite.loadGraphic(Paths.image('localDoSprite'));
```

Você não precisa necessariamente carregar a imagem depois de criar a variável dele, você também pode criar o sprite da seguinte forma:
```haxe
var nomedosprite:FlxSprite = new FlxSprite().loadGraphic(Paths.image('localDoSprite'));
```
Dessa forma você cria e adiciona uma imagem para o sprite na mesma linha.

## Definindo o Tamanho do Sprite:
Para definir o tamanho do sprite, podemos faze-lo da seguinte forma:
```
nomedosprite.setGraphicSize(<largura>, <altura>);
```

## Adicionando o Sprite A Tela:
Com o sprite criado, precisamos adicioná-lo ao jogo. Para fazermos isso, digite o seguinte código:
```haxe
add(nomedosprite);
```

## Definindo a Posição do Sprite:
Para definir a posição do sprite, podemos faze-lo da seguinte forma:
```haxe
nomedosprite.setPosition(<posiçãoHorizontal>, <posiçãoVertical>);
```
Da mesma forma que usamos o `loadGraphic()` na criação do sprite, podemos fazer com as posições da seguinte forma:
```haxe
var nomedosprite:FlxSprite = new FlxSprite(x, y);
```

Podemos centralizar um sprite usando:
```haxe
nomedosprite.screenCenter();
```

## Definindo a Câmera do Sprite (Apenas no PlayState)

No PlayState temos duas câmeras, a `camHUD`, onde ficam todas as informações do HUD, como as setas, a barra de HP e afins, e a `camGame`, que é onde os personagens e o estágio ficam. Para definir em qual dessas câmeras o seu sprite ficará, use:
```haxe
nomedosprite.cameras = [<câmera>];
```
## Criando um Sprite Animado

Para fazer com que seu sprite seja animado, precisamos que ele possua o arquivo de imagem SpriteSheet, onde contêm todos os frames do sprite, e também do arquivo XML, onde separam todos os frames por coordenadas. Para adicionar os frames ao sprite, usamos o seguinte código:
```haxe
nomedosprite.frames = Paths.getFrames('localDoSprite'); // A função pode variar de acordo com a engine
```

Após isso precisamos adicionar um prefixo para as animações, e fazemos isso da seguinte forma:
```haxe
nomedosprite.animation.addByPrefix('<nomeDaAnimação', '<nomeDaAnimaçãoNoXML>', <quantidadeDeFramesPorQuadros>, <bool:Looping?>);
```


É necessário fazer isso para cada animação que o sprite terá.

## Executando a animação

Para executar a animação do sprite, usamos o seguinte código:
```haxe
nomedosprite.animation.play('<nomeDaAnimação>');
```

## Desenhando uma figura

Nem sempre os sprites são imagens, as vezes queremos apenas fazer uma forma básica, como um retângulo. Para isso usamos a função `makeGraphic`, que pode ser usada tanto ao inicializar a variável `FlxSprite`, quanto definida no código:
```haxe
var blackScreen:FlxSprite = new FlxSprite().makeGraphic(1920, 1080, FlxColor.BLACK); // Exemplo ao inicializar a variável

blackScreen.makeGraphic(19020, 1080, FlxColor.BLACK); // Exemplo ao definir o gráfico
```