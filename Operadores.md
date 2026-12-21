# Operadores aritméticos

Português Puro trabalha com os seguintes operadores aritméticos por extenso:

* `mais` – Adição;
* `menos` – Subtração;
* `vezes` – Multiplicação;
* `multiplicado por` – Multiplicação;
* `dividido por` – Divisão.

Esses operadores podem ser usados com `bytes`, `words`, `números` (inteiros, mistos ou fracionários) e `ponteiros`:

```
Atribua o byte mais 32 ao segundo byte.
Atribua 50 menos a word superior para a word inferior.
Atribua a altura vezes 3/4 à nova altura.
Atribua o comprimento multiplicado por 2 ao comprimento.
Atribua o comprimento dividido por 2 ao comprimento.
Atribua 1 mais o deslocamento para o ponteiro.
```

Existem também rotinas auxiliares na biblioteca padrão para operar diretamente sobre variáveis:

```
Adicione <número> para <segundo número>.
Subtraia <número> desde <segundo número>.
Multiplique <número> por <segundo número>.
Divida <número> por <segundo número>.
```

# Operadores de concatenação de strings

Para concatenar strings e outros valores textuais, utilizam-se:

* `junto com`
* `seguido de`
* `acompanhado de`

Exemplos:

```
Atribua o nome junto com o sobrenome para uma string.
Atribua "José " seguido de "da Silva" para a string.
```

# Precedência e ordem de avaliação

Em Português Puro, **todos os operadores possuem a mesma precedência**. As expressões são avaliadas estritamente na ordem em que aparecem, **da esquerda para a direita**, inclusive quando envolvem multiplicação ou divisão.

Exemplo:

```
Atribua 10 mais 15 menos 20 vezes 4 dividido por 5 para um número.
```

O resultado será **4**, pois a expressão é avaliada como `(((10 + 15) - 20) * 4) / 5`, e não como `10 + 15 - (20 * 4 / 5)`.
