# Caracteres

O compilador original trabalha com os 256 caracteres da página de código Windows-1252 (ISO-8859-1), incluindo caracteres de controle. Na biblioteca padrão, o tipo `caractere` é definido diretamente sobre `byte`:

```
Um caractere é um byte. \ 1 byte = 8 bits (valores de 0 a 255)
```

Como `caractere` deriva de `byte`, é possível aplicar operações aritméticas comuns (soma, subtração etc.) sobre caracteres.

No núcleo `@designliquido/portugues-puro`, caracteres nomeados da biblioteca padrão (como `a quebra de linha` e `a vírgula`) são mapeados em `fontes/interpretador/caracteres-nomeados.ts`, que pode ser regenerado a partir de `livros/Biblioteca padrão.pop` com `yarn gerar-caracteres-nomeados`.

# Textos (`texto` e `string`)

Textos são sequências de caracteres delimitadas por aspas duplas (`"`). No núcleo `@designliquido/portugues-puro`, o tipo é chamado de `texto` — sendo `string` também aceito como sinônimo herdado do compilador original:

```
O servidor SMTP padrão é um texto igual a "localhost".
Atribua "José" ao nome desta pessoa.
Se o nome desta pessoa for "João", retorne.
```

Para representar aspas duplas dentro de um texto, utiliza-se o escape com duas aspas duplas seguidas (`""`):

```
Atribua "Erro. A palavra chave ""Itere"" não foi localizada." à mensagem de erro.
```

Internamente, na biblioteca padrão original, um texto (`string`) é definido como uma estrutura com dois ponteiros para bytes:

```
Um caractere inicial é um ponteiro para um byte.
Um caractere final é um ponteiro para um byte.

Um texto é uma estrutura com
  Um caractere inicial e
  Um caractere final.
```

Um texto é considerado `em branco` quando `caractere inicial` é nulo (`inexistente`) ou quando `caractere final` é menor que `caractere inicial`. No compilador original, a alocação e desalocação dinâmica é gerenciada automaticamente.

## Manipulação de textos

A biblioteca padrão e o interpretador oferecem diversas rotinas para manipular textos, como:

```
Atribua a variável para um texto.
Acrescente algo para um texto.
Insira algo em um texto antes de um caractere.
Remova o caractere inicial de um texto.
Remova o caractere final de um texto.
Preencha um texto com um caractere usando uma quantidade.
Remova os caracteres iniciais de um texto usando uma quantidade.
Remova os caracteres finais de um texto com uma quantidade.
Remova o ruído inicial desde o texto. \ ou "Remova inicial noise..."
```

Também é possível converter um texto para maiúsculas, minúsculas ou apenas a primeira letra maiúscula, além de obter seu comprimento em bytes/caracteres:

```
Atribua "João" para um texto.
Atribua o comprimento deste texto para um número.
```

Para concatenar textos e outros tipos de dados, utilizam-se os operadores `junto com`, `seguido de` ou `acompanhado de`:

```
Atribua o nome junto com o sobrenome para um texto.
Escreva "Erro #" junto com o número do erro seguido de "." no console.
```

# Subtextos

Um `subtexto` representa uma fatia ou referência para parte de um `texto`. Ele possui a mesma estrutura interna (`caractere inicial` e `caractere final`), o que o torna compatível com rotinas que esperam textos (`texto` / `string`).

* `Lance um subtexto em um texto.`: faz o subtexto abranger todo o texto original. A partir daí, é possível percorrer os caracteres avançando `caractere inicial` ou recuando `caractere final`.
* `Posicione um subtexto em um texto.`: define apenas o `caractere inicial` do subtexto, deixando o `caractere final` em branco para ir construindo a fatia byte a byte.

> **Atenção:** nunca use `Atribua "..." para um subtexto.` para armazenar um novo texto em um subtexto. Como subtextos são referências para textos existentes, eles não têm sua memória desalocada automaticamente pelo compilador original, o que causa vazamento de memória. Use sempre `Lance` ou `Posicione` um subtexto em um texto real.

# Percorredores

Um `percorredor` é uma estrutura usada para fazer *parsing* (análise léxica/textual) de textos, percorrendo um bloco de texto parte por parte. Sua definição é:

```
Uma cópia do texto original é um subtexto.
Um segmento inicial é um subtexto.
Um segmento final é um subtexto.

Um percorredor é uma estrutura com
  Uma cópia do texto original,
  Um segmento final e
  Um segmento inicial.
```

Suponha o texto `"The quick brown fox jumps over the lazy dog"`. Ao lançar um subtexto no texto e depois lançar um percorredor sobre o subtexto:

```
Lance um percorredor sobre o subtexto.
```

O percorredor inicia com:
* `cópia do texto original` = `"The quick brown fox jumps over the lazy dog"`
* `segmento inicial` = `""`
* `segmento final` = `"The quick brown fox jumps over the lazy dog"`

Com a rotina `Mova o percorredor (textos com aspas).`:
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
