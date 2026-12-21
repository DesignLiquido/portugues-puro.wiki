# Caracteres

O compilador original trabalha com os 256 caracteres da página de código Windows-1252 (ISO-8859-1), incluindo caracteres de controle. Na biblioteca padrão, o tipo `caractere` é definido diretamente sobre `byte`:

```
Um caractere é um byte. \ 1 byte = 8 bits (valores de 0 a 255)
```

Como `caractere` deriva de `byte`, é possível aplicar operações aritméticas comuns (soma, subtração etc.) sobre caracteres.

No núcleo `@designliquido/portugues-puro`, caracteres nomeados da biblioteca padrão (como `a quebra de linha` e `a vírgula`) são mapeados em `fontes/interpretador/caracteres-nomeados.ts`, que pode ser regenerado a partir de `livros/Biblioteca padrão.pop` com `yarn gerar-caracteres-nomeados`.

# Strings

Strings são sequências de caracteres delimitadas por aspas duplas (`"`):

```
O servidor SMTP padrão é uma string igual a "localhost".
Atribua "José" ao nome desta pessoa.
Se o nome desta pessoa for "João", retorne.
```

Para representar aspas duplas dentro de uma string, utiliza-se o escape com duas aspas duplas seguidas (`""`):

```
Atribua "Erro. A palavra chave ""Itere"" não foi localizada." à mensagem de erro.
```

Internamente, na biblioteca padrão, uma `string` é definida como uma estrutura com dois ponteiros para bytes:

```
Um caractere inicial é um ponteiro para um byte.
Um caractere final é um ponteiro para um byte.

Uma string é uma estrutura com
  Um caractere inicial e
  Um caractere final.
```

Uma string é considerada `em branco` quando `caractere inicial` é nulo (`inexistente`) ou quando `caractere final` é menor que `caractere inicial`. No compilador original, a alocação e desalocação dinâmica das strings é gerenciada automaticamente.

## Manipulação de strings

A biblioteca padrão oferece diversas rotinas para manipular strings, como:

```
Atribua a variável para uma string.
Acrescente algo para uma string.
Insira algo em uma string antes de um caractere.
Remova o caractere inicial de uma string.
Remova o caractere final de uma string.
Preencha uma string com um caractere usando uma quantidade.
Remova os caracteres iniciais de uma string usando uma quantidade.
Remova os caracteres finais de uma string com uma quantidade.
```

Também é possível converter uma string para maiúsculas, minúsculas ou apenas a primeira letra maiúscula, além de obter seu comprimento em bytes:

```
Atribua "João" para uma string.
Atribua o comprimento desta string para um número.
```

Para concatenar strings e outros tipos de dados, utilizam-se os operadores `junto com` ou `seguido de`:

```
Atribua o nome junto com o sobrenome para uma string.
Escreva "Erro #" junto com o número do erro seguido de "." no console.
```

# Subtextos

Um `subtexto` representa uma fatia ou referência para parte de uma `string`. Ele possui a mesma estrutura interna de uma string (`caractere inicial` e `caractere final`), o que o torna compatível com rotinas que esperam strings.

* `Lance um subtexto em uma string.`: faz o subtexto abranger toda a string original. A partir daí, é possível percorrer os caracteres avançando `caractere inicial` ou recuando `caractere final`.
* `Posicione um subtexto em uma string.`: define apenas o `caractere inicial` do subtexto, deixando o `caractere final` em branco para ir construindo a fatia byte a byte.

> **Atenção:** nunca use `Atribua "..." para um subtexto.` para armazenar uma nova string em um subtexto. Como subtextos são referências para strings existentes, eles não têm sua memória desalocada automaticamente pelo compilador original, o que causa vazamento de memória. Use sempre `Lance` ou `Posicione` um subtexto em uma string real.

# Percorredores

Um `percorredor` é uma estrutura usada para fazer *parsing* (análise léxica/textual) de strings, percorrendo um bloco de texto parte por parte. Sua definição é:

```
Uma cópia da string original é um subtexto.
Um segmento inicial é um subtexto.
Um segmento final é um subtexto.

Um percorredor é uma estrutura com
  Uma cópia da string original,
  Um segmento final e
  Um segmento inicial.
```

Suponha o texto `"The quick brown fox jumps over the lazy dog"`. Ao lançar um subtexto na string e depois lançar um percorredor sobre o subtexto:

```
Lance um percorredor sobre o subtexto.
```

O percorredor inicia com:
* `cópia da string original` = `"The quick brown fox jumps over the lazy dog"`
* `segmento inicial` = `""`
* `segmento final` = `"The quick brown fox jumps over the lazy dog"`

Com a rotina `Mova o percorredor (strings com aspas).`:
* Na primeira chamada: `segmento inicial` passa a ser `"The"` e `segmento final` passa a ser `"quick brown fox jumps over the lazy dog"`.
* Na segunda chamada: `segmento inicial` passa a ser `"quick"` e `segmento final` passa a ser `"brown fox jumps over the lazy dog"`.

Para avançar caractere a caractere, utiliza-se:

```
Avance o percorredor.
```

Que move um único caractere do `segmento final` para o `segmento inicial`. Para acessar diretamente o caractere apontado pelo `caractere inicial` do `segmento inicial`, utiliza-se:

```
O conteúdo deste caractere inicial deste segmento inicial deste percorredor.
```
