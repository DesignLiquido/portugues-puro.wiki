Rotinas e funções permitem organizar algoritmos em blocos reutilizáveis, identificados por assinaturas textuais em português natural.

# Declaração de rotinas

A sintaxe básica para declarar uma rotina é:

```
Rotina para que se <nome da rotina>:
```

A palavra `Rotina` é opcional — o cabeçalho pode começar diretamente com `Para que se`. O nome da rotina inicia logo após `para que se`, e seus parâmetros são indicados por artigos indefinidos (`um`, `uns`, `uma`, `umas`):

```
Rotina para que se adicione uma cor e um rótulo para um menu:
  ...

Rotina para que se crie uma imagem usando uma URL:
  ...
```

Na primeira rotina, os parâmetros são `cor`, `rótulo` e `menu`, ligados pelas palavras `e` e `para`. Na segunda, os parâmetros são `imagem` e `URL`, ligados por `usando`.

## Contrações e sinônimos de preposições

Ao chamar uma rotina, o Português Puro aceita contrações gramaticais e sinônimos de preposições:

* **Contrações:** `à` (`para a`), `ao` (`para o`), `deste` (`de este`), `desta` (`de esta`), `na` (`em a`), `no` (`em o`), `num` (`em um`), `numa` (`em uma`), `pelo` (`por o`), `pela` (`por a`), entre outras.
* **Sinônimos:** `com` / `contendo` / `dado` / `desde` / `usando`, e `em` / `para` / `por`.

Assim, as chamadas abaixo são equivalentes:

```
Crie a imagem usando a URL.
Crie a imagem dada a URL.
Crie a imagem com a URL.
Crie a imagem desde a URL.
```

Já artigos definidos (`o`, `a`, `os`, `as`) nos cabeçalhos **não** criam novos parâmetros — eles apenas tornam a frase mais natural (como em `Rotina para que se execute o programa:`).

## Exemplo comparativo

Considere a função JavaScript abaixo:

```js
function fazAlgumaCoisa(numero) {
  if (numero < 0) {
    return;
  }
  let contador = numero * 2;
  while (true) {
    contador++;
    if (contador >= 10) {
      break;
    }
  }
}
```

Em Português Puro, ela é escrita assim:

```
Para que se faça alguma coisa com um número:
  Se o número for menor do que 0, retorne.
  Atribua o número vezes 2 para um contador.
  Itere.
    Adicione 1 para o contador.
    Se o contador for maior do que 10, pare.
  Reitere.
```

Observe que `número` e `contador` são introduzidos com artigos indefinidos (`um número`, `um contador`) e depois referenciados com artigos definidos (`o número`, `o contador`).

# Funções de retorno booleano (deliberativas)

Para criar uma função que responde "sim" ou "não" (verdadeiro ou falso) dentro de expressões condicionais, utiliza-se:

```
Função para que se determine se <expressão a ser avaliada>:
```

Exemplo:

```
Função para que se determine se um número é negativo:
  Se o número for menor do que 0, diga sim.
  \ Caso contrário
  Diga não.
```

* `Diga sim.` equivale a retornar verdadeiro (`true`).
* `Diga não.` equivale a retornar falso (`false`).

Toda função deliberativa deve terminar com `Diga sim.` ou `Diga não.` e deve ser invocada dentro de uma expressão condicional (`Se`), utilizando o cabeçalho sem o prefixo `Função para que se determine`:

```
Rotina para que se escreva o fatorial de um número:
  Se o número for negativo, retorne.
  Se o número for 1, atribua 1 ao número.
  ...
```

Os verbos `ser` e `estar` (e suas conjugações, como `é`, `for`, `estiver`) são tratados como equivalentes.

# Assinaturas de rotinas e cabeçalhos alternativos

Uma mesma rotina pode possuir múltiplos cabeçalhos alternativos separados por ponto e vírgula (`;`), terminando o último cabeçalho em dois-pontos (`:`):

```
Rotina para que se adicione zeros no final de uma string até chegar em um número;
Rotina para que se insira zeros no final de uma string até chegar em um número;
Rotina para que se posponha zeros para uma string até alcançar um número;
Rotina para que se acrescente zeros para uma string até chegar em um número:
  ...
```

Todos os cabeçalhos alternativos devem possuir a mesma quantidade de parâmetros e tipos compatíveis.

Durante a leitura do cabeçalho, um parâmetro inicia em um artigo indefinido e termina ao encontrar um delimitador: verbos (`é`, `for`), preposições (`até`, `para`), conjunções, outro artigo indefinido ou pontuação (`;`, `:`, `(`).

# Qualificadores

Em Português Puro, parênteses (`(` e `)`) **não** agrupam expressões nem alteram precedência de operadores. Eles delimitam **qualificadores** — informações complementares que fazem parte da assinatura textual da rotina para distinguir variantes sem criar nomes artificiais:

```
Rotina para que se centralize uma caixa em uma segunda caixa:
  ...

Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):
  ...

Rotina para que se centralize uma caixa em uma segunda caixa (verticalmente):
  ...
```

Qualificadores não são comentários nem parâmetros: ao chamar uma rotina declarada com qualificador, é obrigatório informar o mesmo qualificador na chamada:

```
Centralize a caixa na segunda caixa (horizontalmente).
Converta o valor para uma string (hexadecimal).
Ordene a lista (crescentemente).
```

# Inferência de tipos a partir de nomes

O compilador e o interpretador inferem o tipo de variáveis e parâmetros a partir de seus nomes, removendo modificadores linguísticos da esquerda para a direita até localizar um tipo conhecido:

```
Rotina para que se adicione um número para um segundo número:
```

* Primeiro parâmetro: nome `número`, tipo `número`.
* Segundo parâmetro: nome `segundo número`, tipo `número`.

Quando necessário dar um nome explícito diferente, utiliza-se `denominado` ou `denominada`:

```
Rotina para que se adicione um número denominado primeiro número para um segundo número denominado segundo número:
```

## Resolução de rotinas e redução de tipos

Ao resolver uma chamada de rotina, a busca procura a correspondência mais específica disponível:

1. Tenta uma correspondência exata com a assinatura chamada.
2. Caso não encontre, reduz os tipos dos argumentos para seus tipos ancestrais da esquerda para a direita (por exemplo, `primeiro nome -> nome -> string`) e considera sinônimos de preposições (`com`, `usando`, `desde`).
3. Escolhe a rotina compatível que exigir o menor número de reduções.

# Passagem por referência: `Preserve` e `original`

Em Português Puro, **todos os parâmetros são passados por referência**. Alterações feitas em um parâmetro dentro de uma rotina modificam diretamente o valor passado por quem a chamou.

Quando for necessário alterar um parâmetro localmente sem afetar o valor original, usa-se `Preserve`:

```
Rotina para que se adicione uma fração para uma segunda fração:
  Preserve a fração.
  Simplifique a fração e a segunda fração.
  Adicione o numerador desta fração para o numerador desta segunda fração.
  Reduza a segunda fração.
```

`Preserve` cria uma cópia local do parâmetro. Se dentro da mesma rotina você ainda precisar acessar ou modificar o parâmetro original recebido por referência, basta acrescentar a palavra-chave `original` após o nome da variável preservada:

```
Rotina para que se inverta uma string:
  Preserve a string.
  Limpe a string original.
  Itere.
    Se a string estiver em branco, pare.
    Obtenha um caractere desde a string (regressivamente).
    Acrescente o caractere para a string original.
  Reitere.
```

# Callbacks

Um *callback* permite passar o endereço de uma rotina como parâmetro para outra rotina ou para bibliotecas externas (como a API do Windows).

Para obter o endereço de uma rotina em um ponteiro:

```
Aponte um ponteiro para a rotina manipule uma variável qualquer.
```

Quando o endereço da rotina for passado para o sistema operacional (por exemplo, funções da API Win32), inclua a palavra-chave `compativelmente` logo após `para que se` no cabeçalho da rotina:

```
Rotina para que se compativelmente manipule uma variável qualquer:
```
