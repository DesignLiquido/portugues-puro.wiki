O escopo define a visibilidade de uma variável, ou seja, em quais partes do programa ela pode ser acessada. Existem dois escopos principais em Português Puro:

* **Escopo global:** variáveis declaradas fora de qualquer rotina ou função têm escopo global e são visíveis em todo o programa.
* **Escopo local:** variáveis declaradas dentro de uma rotina ou função têm escopo local e só existem durante a execução dessa rotina ou função.

# Declaração de variáveis globais

Variáveis globais são declaradas utilizando os artigos definidos (`o`, `os`, `a`, `as`). A sintaxe básica é:

```
<artigo definido> <nome da variável> ('é'|'são') <artigo indefinido> <tipo da variável>.
```

Exemplos:

```
A cor do ambiente de trabalho é uma cor.
A aba atual é uma aba.
As aspas duplas são um caractere.
```

Para declarar e já inicializar uma variável global com um valor literal, utiliza-se a expressão `igual a`:

```
<artigo definido> <variável> ('é'|'são') <artigo indefinido> <tipo> igual a <valor literal>.
```

Exemplos:

```
A raiz de dois é uma fração igual a 99/70.
O número pi é uma fração igual a 355/113.
O servidor SMTP é um texto igual a "localhost".
As aspas duplas são um byte igual a 34.
```

# Inicialização de variáveis locais

Variáveis locais são declaradas e inicializadas dentro de rotinas e funções utilizando artigos indefinidos (`um`, `uns`, `uma`, `umas`):

```
<artigo indefinido> <tipo> [denominado|denominada <nome da variável local>]
```

Exemplos:

```
Atribua 0 para um número denominado total.
Atribua "João" para um texto denominado nome do usuário.
Ative um sinalizador denominado status.
Atribua $DEADBEEF para uma cifra hexadecimal denominada exemplo.
```

## Contexto e referência com artigos definidos

Uma vez que uma variável local foi declarada em uma instrução, ela passa a fazer parte do contexto de ideias da rotina. Nas instruções seguintes, é possível referenciar essa variável usando o artigo definido correspondente (`o`, `a`, `os`, `as`):

```
Atribua "João" para um texto denominado nome.
Escreva o nome.
```

# Variáveis locais não nomeadas

É possível criar uma variável local sem definir explicitamente um nome para ela:

```
Atribua "João" para um texto.
```

Ao processar essa linha, a linguagem executa os seguintes passos:

1. Busca o tipo informado no catálogo de tipos (neste caso, `texto`; o sinônimo `string` herdado do compilador original também é aceito).
2. Ao encontrá-lo, atribui o próprio nome do tipo (`texto`) como nome da variável local.
3. Inicializa a variável com o valor informado (`"João"`).

Esse recurso também funciona quando o nome do tipo possui qualificadores ou modificadores derivados de um tipo já existente:

```
Atribua "José" para um segundo texto.
Atribua "Maria" para um novo texto.
Atribua "Paulo" para um outro texto.
Atribua "Marcos" para um quinto texto.
```

Quando o nome completo (por exemplo, `segundo texto`) não é encontrado diretamente no catálogo de tipos, o motor reduz o nome recursivamente da esquerda para a direita até encontrar um tipo conhecido (`texto`), utilizando a expressão completa como nome da variável local.

# Escopo e ocultação de nomes

Em Português Puro, variáveis locais podem ter o mesmo nome de variáveis globais. Quando isso ocorre, a variável local tem prioridade durante toda a execução da rotina, ocultando a variável global:

```
O número variável é um número igual a 3.

Rotina para que se faça algo:
Atribua 2 para um número denominado número variável.
Escreva o número variável para StdOut.
```

O valor exibido será `2`, pois dentro da rotina a variável local oculta a global.

## Parâmetros e variáveis locais

Parâmetros e variáveis locais compartilham o mesmo espaço de nomes. Por esse motivo, não é permitido declarar uma variável local com o mesmo identificador de um parâmetro da rotina:

```
Rotina para que se faça algo com um número denominado valor:
Atribua 2 para um número denominado valor.
```

O código acima produz um erro de compilação/análise.

## Ordem de resolução de identificadores

Ao encontrar um identificador, a busca por sua definição segue sempre esta ordem:

1. Parâmetros da rotina atual;
2. Variáveis locais da rotina atual;
3. Variáveis globais;
4. Tipos;
5. Rotinas.

A primeira correspondência encontrada será utilizada. Embora seja permitido ocultar variáveis globais com variáveis locais, recomenda-se usar nomes distintos sempre que possível para reduzir ambiguidades e facilitar a leitura do código.
