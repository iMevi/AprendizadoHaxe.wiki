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
```haxe
var nome:String = 'Carlos';
var idade:Int = 18;
var saldo:Float = 20,00;
var vivo:Bool = true;
```

# Condições
Básico de condições em Haxe.

## Para Que Servem as Condições
As condições são extremamente úteis e muito usadas em qualquer linguagem de programação. Elas servem para executar um código apenas se as condições necessárias são atendidas.

## Como criar uma condição
Para criar uma condição, usamos `if`, e fazemos isso de acordo com o seguinte modelo:
```haxe
if(<condição>) {
    <código>;
}
```
Também podemos usar `else`, que executa um comando caso não atenda a condição posta.
```haxe
if(<condição>) {
    <código>;
} else {
    <código>;
}
```
Também é possível misturar o `else` com `if` da seguinte forma:
```haxe
if(<condição>) {
    <código>;
} else if(<condição>) {
    <código>;
}
```
Dessa forma podemos dizer para o computador para executar um código se uma condição é atendida, senão, executar outro código caso outra condição é atendida.

# Funções
Básico de funções em Haxe.

## Funções Básicas

Em Haxe temos algumas funções básicas que podem nos ajudar de diversas formas, como:

### `trace();`
Função para exibir uma informação no console

## Criando uma função

Nós também podemos criar funções para utilizá-las sempre que quisermos. Elas são úteis para facilitar o uso de várias linhas de código, ao invés de reescrevermos várias linhas que fazem quase a mesma coisa, podemos criar uma função com elas e sempre que precisarmos usar esses códigos apenas precisaremos chamar a função.

Exemplo:
```haxe
function abrirPorta() {
    if()
```