Português Puro possui apenas dois tipos de dados primitivos:

* `byte`
* `estrutura`

Todos os demais tipos da linguagem — como `número`, `fração`, `caractere`, `texto` (ou `string`), `lista` e `ponteiro` — são tipos derivados construídos a partir desses dois tipos primitivos (axiomas e estruturas):

```
Um ponteiro é uma estrutura com 4 bytes.

Uma word é uma estrutura com
  Um byte denominado byte inicial [high byte] e
  Um byte denominado byte final [low byte].

Uma word de ordem inferior é uma word.
Uma word de ordem superior é uma word.

Um número é uma estrutura com
  Um byte denominado primeiro byte,
  Um byte denominado segundo byte,
  Um byte denominado terceiro byte,
  Um byte denominado quarto byte, \ 4 bytes = 32 bits
  Uma word de ordem inferior sob o primeiro byte,
  Uma word de ordem superior sob o terceiro byte.

Um caractere é um byte.
Um caractere inicial é um ponteiro para um byte.
Um caractere final é um ponteiro para um byte.
Um endereço de byte é um ponteiro para um byte.

Uma string é uma estrutura com
  Um caractere inicial e
  Um caractere final.

Uma lista é um ponteiro para uma lista estruturada.

Uma lista estruturada é uma estrutura com
  Uma lista denominada lista posterior e
  Uma lista denominada lista anterior.

Umas listas são uma estrutura com
  Uma lista denominada lista inicial e
  Uma lista denominada lista final.

Uma fração é uma estrutura com
  Um número denominado numerador e
  Um número denominado denominador.
```

# Valores numéricos

## Bytes

Bytes são valores numéricos que ocupam 8 bits de memória, com intervalo de `0` a `255`. Junto com `estrutura`, `byte` forma a base de todos os outros tipos da linguagem. A biblioteca padrão oferece rotinas para operações aritméticas comuns sobre bytes, como soma, subtração, multiplicação e divisão inteira.

## Words

*Words* são compostas por 2 bytes (16 bits), com intervalo de `-32768` a `+32767`. Na arquitetura x86 usada pelo compilador original, os bits dentro de cada byte são armazenados em *little-endian*, enquanto os bytes em si seguem a ordem *big-endian*.

## Números inteiros

Um `número` consiste em dígitos que podem ser precedidos por um sinal positivo (`+`) ou negativo (`-`), ocupando 32 bits (intervalo de `-2147483648` a `+2147483647`):

```
0
123
-2147483648
+2147483647
```

Sua definição na biblioteca padrão é:

```
Um número é uma estrutura com
  Um primeiro byte,
  Um segundo byte,
  Um terceiro byte,
  Um quarto byte, \ 4 bytes = 32 bits
  Uma word de ordem inferior sob o primeiro byte,
  Uma word de ordem superior sob o terceiro byte.
```

## Números fracionários

Uma `fração` é formada por um número seguido de uma barra (`/`) e de um número sem sinal:

```
335/113
25946/9545
-19601/13860
```

Internamente, uma fração é definida como:

```
Uma fração é uma estrutura com
  Um numerador e
  Um denominador.
```

## Números mistos

Um número misto é composto por um número inteiro seguido de `+` e uma fração:

```
1+1/2
-2+2/3
3+3/4
```

Sua definição estrutural é:

```
Um numeral misto é uma estrutura com
  Um número inteiro e
  Uma proporção e
  Uma fração sob a proporção.
```

## Valores hexadecimais

Valores hexadecimais são prefixados pelo caractere `$`:

```
$DEADBEEF
$B0DEFE10
$AD0BE
$0CAF0F0
```

## Ponteiros

Um `ponteiro` é uma estrutura de 4 bytes (32 bits) que armazena um endereço de memória. Ele aceita operações aritméticas comuns, mas endereços negativos são reservados pelo sistema operacional no compilador original. O endereço `0` é inválido e recebe o nome de `nulo` ou `inexistente`. É possível "anular" um ponteiro para torná-lo nulo.

## Valores booleanos (sinalizadores)

Existem dois valores booleanos em Português Puro:

* `sim` (valor `1`);
* `não` (valor `0`).

Sinalizadores ocupam 32 bits, mas apenas o bit significativo é utilizado. Você pode **ativar** um sinalizador para indicar `sim` ou **desativar** um sinalizador para indicar `não`.

## Tipos escalares

Em muitas situações é útil criar um tipo cujo valor representa um múltiplo de um tipo base, funcionando como unidade de medida. Por exemplo:

```
Um milissegundo é um número.
Um segundo são 1000 milissegundos.
Um minuto são 60 segundos.
Uma hora são 60 minutos.
Um dia são 24 horas.
```

A sintaxe para declarar tipos escalares é:

```
<artigo indefinido> <tipo escalar> ('é'|'são') <escala numérica> <tipo base>.
```

Quando `segundo` é definido como `1000 milissegundos`, o compilador multiplica automaticamente o valor por `1000` ao operar com `milissegundos`.

Isso também permite usar unidades diretamente nas chamadas de rotinas:

```
Um pixel são 15 twips.
Rotina para que se faça uma caixa uns twips por uns outros twips:
...
Faça uma caixa com 100 pixels por 200 pixels.
```

Como `pixel` deriva de `twip`, a conversão de unidade acontece automaticamente.

# Conversão de tipos

Em Português Puro, a conversão de tipos é explícita:

```
Converta o número para um texto denominado valor.
Converta o texto para um número denominado quantidade.
```

Quando necessário, também é possível instruir o compilador a tratar um dado como se fosse de outro tipo utilizando `tal como` ou `tal qual`:

```
Atribua o byte à cifra binária tal como [se ele fosse] um byte.
Converta o texto tal qual uma cifra hexadecimal para um texto hexadecimal.
Converta o ponteiro para um texto tal qual uma cifra hexadecimal.
Destrinche a variável global tal como [se ela fosse] uma variável.
Disjuncione logicamente o ponteiro tal como [se ele fosse] um número com o número.
Redimensione a caixa arredondada tal como [se ela fosse] uma caixa usando a fração.
```

# Quando criar um novo tipo

Tipos derivados (axiomas) tornam o código mais legível e permitem especializar comportamentos sem alterar a representação interna do dado.

Considere a declaração:

```
Um caractere é um byte.
```

Como `caractere` deriva de `byte`, qualquer rotina que aceita `byte` também aceita `caractere`. No entanto, o compilador preserva a identidade de cada tipo ao resolver qual rotina chamar:

```
Rotina para que se dobre o valor de um byte:
Multiplique o byte por 2.

Rotina para que se dobre o valor de um caractere:
\ implementação específica
```

* Ao receber um `caractere`, a rotina mais específica (`caractere`) é escolhida.
* Ao receber um `byte`, a rotina de `byte` é escolhida.
* Caso não exista uma rotina específica para o tipo derivado, o compilador reduz o tipo para seus ancestrais (`símbolo -> caractere -> byte -> número`) até encontrar a primeira implementação compatível.

## Clareza semântica

Mesmo quando não há rotinas especializadas, criar tipos derivados ajuda a documentar a intenção do código:

```
Um identificador é um número.
Uma idade é um número.
Uma temperatura é um número.
```

Crie um novo tipo quando o valor representar um conceito específico do domínio, quando o significado importar mais que a representação interna ou quando houver chance de especialização futura. Reutilize um tipo existente quando o novo nome não acrescentar significado conceitual.
