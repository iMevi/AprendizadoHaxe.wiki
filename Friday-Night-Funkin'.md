O que é preciso saber para modificar o FNF
# Criação
## Criando Um Sprite

Para criar um sprite, usamos o tipo de variável `FlxSprite`, onde armazena as posições `x` e `y` e o gráfico do sprite. Para criar um sprite, use o seguinte código:
`var nomedosprite:FlxSprite = new FlxSprite();`

## Definindo a Imagem do Sprite
Com o sprite criado, podemos carregar um gráfico para o sprite da seguinte forma:
`nomedosprite.loadGraphic(Paths.image('localDoSprite'));`

Você não precisa necessariamente carregar a imagem depois de criar a variável dele, você também pode criar o sprite da seguinte forma:
`var nomedosprite:FlxSprite = new FlxSprite().loadGraphic(Paths.image('localDoSprite'));`
Dessa forma você cria e adiciona uma imagem para o sprite na mesma linha.

## Adicionando o Sprite A Tela:
Com o sprite criado, precisamos adicioná-lo ao jogo. Para fazermos isso, digite o seguinte código:
`add(nomedosprite);`

## Definindo a Posição do Sprite:
Para definir a posição do sprite, podemos faze-lo da seguinte forma:
`nomedosprite.x = <posiçãoHorizontal>;`
`nomedosprite.y = <posiçãoVertical>;`

Podemos centralizar um sprite usando:
`nomedosprite.screenCenter();`

#