# Variáveis

Básico de variáveis em Haxe.

## Tipos de variáveis

Na linguagem Haxe, temos 4 principais tipos de variáveis:

### `String`
Variáveis que armazenam um texto

### `Int`
Variáveis que armazenam um número inteiro

### `Float`
Variáveis que armazenam um número racional

### `Bool`
Variáveis que armazenam os valores true (verdadeiro) e false (falso)

Em Haxe podemos ter outros tipos de variáveis, como no HaxeFlixel, que temos variáveis como `FlxSprite`, mas isso veremos mais para frente

## Como criar uma variável

Para criar uma variável é simples, você precisa fazer o seguinte código:
`var <nomeDaVariável:<tipoDeVariável> = <valor>;`

`var` significa que você está criando uma variável
`:` significa que você está dizendo qual tipo de variável você está criando
`=` significa que você está atribuindo um valor para a variável

Exemplos:
```
var nome:String = 'Carlos';
var idade:Int = 18;
var saldo:Float = 20,00;
var vivo:Bool = true;
```