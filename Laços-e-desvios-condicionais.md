# Desvios condicionais (`Se`)

As declarações condicionais são iniciadas com a palavra-chave `Se` e seguem este padrão:

```
Se <expressão condicional>,
  <primeira instrução>;
  <segunda instrução>;
  <última instrução>.
```

O bloco condicional começa após a primeira vírgula (`,`). Todas as instruções dentro do bloco devem ser separadas por ponto e vírgula (`;`), com exceção da última, que deve terminar com ponto final (`.`).

Exemplo:

```
Atribua 10 para um número.
Se o número for maior do que 1,
  Escreva "oi" no console;
  Retorne.
```

> **Importante:** o aninhamento de declarações condicionais (`Se` dentro de `Se`) **não é permitido** em Português Puro.

## Por que condicionais aninhadas são proibidas?

Essa restrição não decorre de uma limitação técnica, mas de uma escolha de projeto para evitar código profundamente indentado (*Arrow Code* / *Pyramid of Doom*) e incentivar o padrão de **retornos antecipados** (*Guard Clauses*):

```
Rotina para que se processe um cliente:
  Se o cliente for inexistente,
    Retorne.
  Se o cliente estiver bloqueado,
    Retorne.
  Se o cliente estiver inativo,
    Retorne.
  [processamento principal]
```

Dessa forma, condições inválidas são verificadas logo no início e o fluxo principal da rotina permanece linear e em um único nível de indentação.

# Laços de repetição (`Itere` e `Reitere`)

Português Puro possui apenas um tipo de laço de repetição, equivalente a um `while (true)` em outras linguagens, delimitado por `Itere.` e `Reitere.`:

```
Itere.
  Adicione 1 para uma contagem.
  Escreva a contagem no console.
  Se a contagem for maior do que 10, pare.
Reitere.
```

Quando o laço começa na primeira linha do corpo da rotina, a palavra-chave `Itere.` pode ser omitida.

As palavras-chave de controle de fluxo dentro de laços e rotinas são:

* `Itere`: marca o início do laço de repetição.
* `Reitere`: redireciona a execução de volta ao início do laço atual.
* `Pare`: interrompe o laço atual e salta para a instrução imediatamente posterior ao `Reitere.`.
* `Retorne`: encerra a rotina atual e devolve o controle para quem a chamou.

> **Importante:** assim como nas condicionais, **o aninhamento de laços de repetição não é permitido**.

## Por que laços aninhados são proibidos?

Ao limitar cada rotina a no máximo um laço de repetição, palavras-chave como `Pare` e `Reitere` têm significado inequívoco — nunca há dúvida sobre qual nível de laço será afetado. Quando um algoritmo exige mais de uma dimensão de repetição (como linhas e colunas), a linguagem incentiva extrair o laço interno para uma rotina dedicada com nome descritivo:

```
Rotina para que se preencha as linhas e colunas:
  Atribua 1 para um número denominado linha.
  Atribua 1 para um número denominado coluna.
  Itere.
    Se a linha for maior ou igual a 3, pare.
    Atribua "" para uma string denominada texto da linha.
    Preencha a coluna usando a linha e o texto da linha.
    Adicione 1 para a linha.
    Escreva o texto da linha no console.
  Reitere.

Rotina para que se preencha uma coluna usando uma linha e uma string denominada texto da linha:
  Itere.
    Se a coluna for maior ou igual a 4, pare.
    Acrescente a linha junto com a coluna para o texto da linha.
    Adicione 1 para a coluna.
  Reitere.
```

Como a passagem de parâmetros é feita por referência, as rotinas auxiliares modificam diretamente os dados recebidos sem precisar criar estruturas de retorno intermediárias.

## Escopo de variáveis em laços e condicionais

Variáveis locais declaradas dentro de um laço continuam existindo no escopo da rotina após o término do laço:

```
Rotina para que se execute o programa:
  Inicialize os componentes.
  Itere.
    Atribua "João" para uma string denominada nome.
    Se o nome for "João", pare.
  Reitere.
  Escreva o nome para StdOut. \ `nome` continua acessível aqui
  Feche o programa.
```

Também é possível inicializar variáveis locais diretamente dentro de uma expressão condicional:

```
Itere.
  Se um número for maior que 10, pare.
  Adicione 1 ao número.
Reitere.
```

# Lidando com vazamentos de memória em laços

No compilador original, recursos alocados dinamicamente devem ser liberados antes do encerramento do programa. Um erro comum é usar `Retorne.` dentro de um laço na rotina principal (`execute o programa`) em vez de `Pare.`:

```
Rotina para que se execute o programa:
  Carregue as bibliotecas padrão do sistema.
  ...
  Itere.
    Desenfileire um evento.
    Se o evento for inexistente, pare.
    Se a categoria deste evento for "clique do botão esquerdo",
      Pare. \ Use Pare, e não Retorne!
  Reitere.
  Desmanche todos os eventos.
  Feche o programa.
```

Se `Retorne.` fosse usado dentro do laço, a rotina encerraria imediatamente e as instruções de limpeza (`Desmanche todos os eventos.` e `Feche o programa.`) nunca seriam executadas, causando vazamento de memória.
