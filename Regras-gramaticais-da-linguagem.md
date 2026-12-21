O Português Puro foi projetado para que o código seja escrito como frases naturais em língua portuguesa, respeitando concordância gramatical, preposições e flexões de número.

# Uso da preposição `de` e suas contrações

Na língua portuguesa, a preposição `de` (e suas contrações `do`, `da`, `dos`, `das`) estabelece relações de posse, origem ou especificação. Em Português Puro, essas palavras podem aparecer livremente dentro dos nomes de tipos e variáveis:

```
\ Definição de tipos
Uma mensagem de erro é uma string.
Uma contagem de nomes é uma contagem.
Um trecho de listagem é um trecho.
Um endereço do arquivo é um endereço completo.
Um nome da DLL é um nome.

\ Variáveis globais
O botão do mouse é um botão.
O texto de espaço é uma string igual a " ".
```

Por esse motivo, dentro de identificadores, `de`, `do`, `da`, `dos` e `das` são aceitos como parte do nome.

## Preposição `de` antes de parâmetros (`esse`, `essa`, `esses`, `essas`)

Em cabeçalhos de rotina, `de` antes de um artigo indefinido marca o início de um parâmetro:

```
Rotina para que se defina o tipo de uma unidade semântica:
  Se a unidade semântica for inexistente, retorne.
  ...
```

Ao chamar essa rotina, em vez de usar `da` (que se confundiria com parte de um identificador), utiliza-se a contração `dessa` / `desse` / `desses` / `dessas`:

```
Defina o tipo dessa unidade semântica.
Remova os caracteres ignoráveis no final dessa string.
Remova as aspas dessa string.
Inverta o sinal desse número.
```

O analisador decompõe `dessa` em `de essa` e interpreta `de` como preposição seguida do pronome demonstrativo `essa`.

# Uso do singular e do plural

## Concordância gramatical

Em declarações e chamadas, variações de gênero e número entre artigos e modificadores são equivalentes para o motor da linguagem, existindo para que o texto respeite a concordância do português:

* `um`, `uns`, `uma`, `umas`
* `o`, `os`, `a`, `as`
* `denominado`, `denominados`, `denominada`, `denominadas`

Assim, as duas formas abaixo têm exatamente o mesmo efeito, mas recomenda-se a segunda pela concordância correta:

```
Uma estrutura de exemplo é uma estrutura com
  4 bytes denominado alinhamento.

Uma estrutura de exemplo é uma estrutura com
  4 bytes denominados alinhamento.
```

## Plural automático de tipos

Ao catalogar os tipos do programa, o compilador gera automaticamente a forma plural de cada tipo (`contato` -> `contatos`, `aba` -> `abas`, `página` -> `páginas`, `mão` -> `mãos`, `pão` -> `pães`).

## Listas: elemento versus coleção

Quando um tipo é definido como uma lista, o singular e o plural passam a distinguir dois conceitos diferentes:

```
Uma aba é uma lista com
  Um nome.

As abas são umas abas.
```

* `aba` (singular) representa **um único elemento** da lista, com acesso aos campos implícitos `próxima` e `anterior`:
  ```
  A próxima aba desta aba.
  A aba anterior desta aba.
  ```
* `abas` (plural) representa **a coleção inteira**, com acesso aos campos implícitos `primeira` e `última`:
  ```
  A primeira aba destas abas.
  A última aba destas abas.
  ```

Esses campos de navegação (`primeira`, `última`, `próxima`, `anterior`) são disponibilizados automaticamente para qualquer lista duplamente vinculada, sem necessidade de declará-los manualmente.
