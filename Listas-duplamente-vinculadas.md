Uma lista duplamente vinculada (ou duplamente encadeada) é uma estrutura de dados linear e dinâmica em que cada elemento possui ponteiros para o elemento anterior e para o próximo elemento. Dessa forma, os itens não precisam ocupar posições contíguas na memória, permitindo inserir e remover elementos em qualquer posição com ajuste apenas dos ponteiros adjacentes.

# Declaração de listas

Você pode declarar listas em Português Puro com a seguinte sintaxe:

```
A Bíblia é uma lista com uns versos.
Um verso é uma lista com uma string.
```

Internamente, o compilador expande declarações desse tipo para estruturas encadeadas equivalentes a:

```
Uns versos são uma lista com
  Um verso denominado primeiro verso e
  Um verso denominado último verso.

Um verso é um ponteiro para uma estrutura de versos.

Uma estrutura de versos é uma estrutura com
  Um verso denominado próximo verso,
  Um verso denominado verso anterior e
  Uma string.
```

# Operações da biblioteca padrão

A biblioteca padrão oferece diversas rotinas para manipular listas:

```
Acrescente uma lista para umas listas.
Acrescente umas listas para umas outras listas.
Insira uma lista em umas listas após uma outra lista.
Insira umas listas em umas outras listas após uma lista.
Insira uma lista em umas listas antes de uma outra lista.
Insira umas listas em umas outras listas antes de uma lista.
Mova uma lista de umas listas para outras listas.
Mova umas listas para umas outras listas.
Anteponha uma lista para umas listas.
Anteponha umas listas para umas outras listas.
Reverta umas listas.
Remova uma lista desde umas listas.
```

Exemplos de uso:

```
Acrescente o verso para os versos.
Insira o verso após os outros versos.
Remova o verso desde os versos.
Atribua a quantidade de elementos de uma lista para uma contagem.
```

# Alocação, desalocação e `(referência)`

Como listas são alocadas dinamicamente no compilador original, é responsabilidade do programador alocar e desalocar explicitamente a memória quando necessário:

```
Aloque memória para a Bíblia.
Desaloque memória para a Bíblia.
```

Ao destruir uma lista, todos os seus elementos que não são ponteiros de referência são destruídos junto com ela. Quando um campo ou elemento da lista deve funcionar apenas como um ponteiro (sem ser dono da memória apontada), utiliza-se o qualificador `(referência)` após o nome do elemento:

```
Um campo de estrutura é uma estrutura com
  Um sinalizador de redirecionamento,
  Um campo (referência),
  Uma rotina de função (referência),
  Um sinalizador de empilhamento.

Uma unidade semântica é uma lista com
  Uma string,
  Um tipo (referência),
  Uma variável (referência),
  Um tipo atual (referência),
  Um subtexto atual.
```
