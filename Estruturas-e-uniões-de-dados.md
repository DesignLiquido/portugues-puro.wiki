Uma **estrutura** (também chamada de registro) é um tipo de dado composto que agrupa um conjunto de campos (ou membros), onde cada campo pode ter um tipo diferente. Enquanto estruturas simples como vetores armazenam elementos de um mesmo tipo, uma estrutura permite organizar informações heterogêneas em uma única unidade.

# Declaração de estruturas

A sintaxe para declarar uma estrutura em Português Puro é:

```
<artigo indefinido> <nome do tipo> ('é'|'são') uma estrutura com <lista de campos>.
```

Exemplo:

```
Uma string é uma estrutura com
  Um caractere inicial e
  Um caractere final.
```

Uma estrutura vazia ocupa **0 bits** na memória, e o tamanho de uma estrutura é, em regra, igual à soma do tamanho de seus campos.

No exemplo acima, os campos não foram explicitamente nomeados — isso só funciona quando os tipos `caractere inicial` e `caractere final` já foram declarados previamente. Sempre que possível, recomenda-se nomear os campos usando `denominado` ou `denominada`:

```
<artigo indefinido> <tipo> denominado|denominada <nome> <separador>
```

Onde `<separador>` pode ser `,`, `e` ou `.` (no último campo). Exemplo:

```
Uma string é uma estrutura com
  Um ponteiro denominado caractere inicial e
  Um ponteiro denominado caractere final.
```

Também é possível declarar múltiplos bytes consecutivos em um campo, como em definições de baixo nível:

```
Um DEVMODE é uma estrutura com
  32 bytes denominados dmDeviceName,
  Uma word denominada dmSpecVersion,
  Uma word denominada dmDriverVersion,
  Um número denominado dmFields.
```

# Acessando os valores dos campos de estruturas

Para ler ou modificar o valor de um campo de uma estrutura, utilizam-se as contrações possessivas `deste`, `destes`, `desta` e `destas` (ou as variações com preposição `de`):

```
Uma pessoa é uma estrutura com
  Um nome,
  Um sobrenome e
  Uma idade.

Atribua "João" para o nome desta pessoa.
Atribua "da Silva" para o sobrenome desta pessoa.
Atribua 30 para a idade desta pessoa.

Escreva o nome desta pessoa seguido de " " junto com o sobrenome desta pessoa.
```

# Uniões de dados

Uma **união** permite que diferentes campos ou representações compartilhem a mesma posição na memória. Em Português Puro, declara-se uma união utilizando a palavra-chave `sob`:

```
Uma word é uma estrutura com
  Um byte inicial e
  Um byte final.

Um número é uma estrutura com
  Um primeiro byte,
  Um segundo byte,
  Um terceiro byte,
  Um quarto byte,
  Uma word de ordem inferior sob o primeiro byte,
  Uma word de ordem superior sob o terceiro byte.
```

Nesse exemplo, `word de ordem inferior` compartilha a mesma posição de memória que começa em `primeiro byte` (ocupando o primeiro e o segundo bytes), enquanto `word de ordem superior` começa em `terceiro byte` (ocupando o terceiro e o quarto bytes).

# Campos computados

Campos computados permitem associar informações derivadas a uma estrutura sem adicionar novos membros à sua definição em memória. Diferentemente dos campos normais, um campo computado não ocupa espaço na estrutura: seu valor é calculado sob demanda por uma rotina reconhecida pelo compilador.

Considere a estrutura:

```
Um retângulo é uma estrutura com
  Uma posição denominada posição X1,
  Uma posição denominada posição Y1,
  Uma posição denominada posição X2,
  Uma posição denominada posição Y2.
```

Informações como centro, largura, altura, área e perímetro podem ser derivadas desses quatro campos. Para definir o campo computado `centro`, escrevemos:

```
Rotina para que se atribua o centro dum retângulo para uma localização:
  Atribua a posição X1 deste retângulo mais a posição X2 deste retângulo à posição X desta localização.
  Atribua a posição Y1 deste retângulo mais a posição Y2 deste retângulo à posição Y desta localização.
  Divida a localização por 2.
```

Após essa declaração, o campo `centro` pode ser usado como se fosse um membro real da estrutura:

```
Atribua o centro deste retângulo para uma localização.
Calcule a distância entre a localização e o centro deste retângulo.
```

## Regras para reconhecimento de campos computados

Para que uma rotina seja reconhecida como um campo computado, ela deve seguir o padrão:

```
Rotina para que se atribua <artigo definido> <campo> <contração dum/duma/duns/dumas> <estrutura> para <artigo indefinido> <tipo de retorno>:
```

1. Deve iniciar obrigatoriamente com `para que se atribua` (outros verbos não são reconhecidos como campo computado).
2. O nome do campo computado vem logo após o artigo definido (`atribua o`, `atribua a`, `atribua os`, `atribua as`) e antes da contração (`dum`, `duma`, `duns`, `dumas`).
3. O nome da estrutura previamente definida vem após a contração e antes da preposição `para`.
4. O tipo após `para` define o tipo de retorno esperado para o valor calculado.

Ao encontrar uma expressão como `o centro deste retângulo`, o motor procura uma rotina compatível com esse padrão. Se encontrar, utiliza-a para calcular o valor; caso contrário, trata o acesso como uma tentativa de acessar um campo inexistente e gera erro.
