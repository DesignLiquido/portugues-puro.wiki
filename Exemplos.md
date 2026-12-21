Esta página reúne algoritmos de exemplo em Português Puro, cobrindo desde programas simples de console até listas encadeadas, chamadas à API do Windows e aplicações gráficas. Vários desses programas também estão disponíveis na pasta [`fontes/exemplos`](https://github.com/DesignLiquido/portugues-puro/tree/principal/fontes/exemplos) do repositório principal, onde podem ser testados com `yarn executar-exemplos`.

# Olá Mundo

Um programa "Olá Mundo" elaborado que desenha o texto na tela usando cores aleatórias:

```
Rotina para que se execute o programa:
  Carregue as bibliotecas padrão do sistema.
  Limpe a tela.
  Use letras de tamanho médio.
  Use a canetinha grossa.
  Itere.
    Escolha aleatoriamente uma cor escura.
    Comece no centro.
    Vire 120 graus osmosianos para a esquerda.
    Vire à direita.
    Mova 1 centímetro [na diagonal].
    Vire à esquerda.
    Escreva "OLÁ MUNDO!".
    Atualize a tela.
    Adicione 1 para uma contagem.
    Se a tecla Esc estiver sendo pressionada, pare.
  Reitere.
  Aguarde a tecla Esc.
  Feche o programa.
```

# A + B

Soma dois números inteiros lidos da entrada padrão, validando se ambos estão entre `-1000` e `1000`:

```
Rotina para que se execute o programa:
  Inicialize os componentes.
  Prepare o console.
  Escreva "Digite um número: " para STDOUT.
  Leia um trecho desde a STDIN.
  Elimine os resíduos no trecho.
  Se o trecho não for algum número inteiro,
    Escreva "Entrada inválida. Operação abortada." junto com o texto CRLF para STDOUT;
    Feche o programa;
    Retorne.
  Converta o trecho para um número.
  Se o número não for válido,
    Escreva "Entrada inválida. Operação abortada." junto com o texto CRLF para STDOUT;
    Feche o programa;
    Retorne.
  Escreva "Digite outro número: " para STDOUT.
  Leia um segundo trecho desde a STDIN.
  Elimine os resíduos no segundo trecho.
  Se o segundo trecho não for algum número inteiro,
    Escreva "Entrada inválida. Operação abortada." junto com o texto CRLF para STDOUT;
    Feche o programa;
    Retorne.
  Converta o segundo trecho para um segundo número.
  Some o número com o segundo número e escreva a soma em STDOUT.
  Feche o programa.

Rotina para que se some um número com um segundo número e escreva a soma em STDOUT:
  Se o segundo número não for válido,
    Escreva "Entrada inválida. Operação abortada." junto com o texto CRLF para STDOUT;
    Retorne.
  Adicione o segundo número ao número.
  Converta o número para uma string.
  Escreva "Soma = " junto com a string para STDOUT.

Rotina para que se determine se um número é válido:
  Se o número for menor do que -1000, diga não.
  Se o número for maior do que 1000, diga não.
  Diga sim.
```

# Fatorial

Calcula e exibe o fatorial dos números naturais de `0` a `10`:

```
O fatorial é um número.

Rotina para que se execute o programa:
  Atribua "console" para o tipo da aplicação.
  Prepare o console.
  Atribua 0 para o fatorial.
  Atribua 0 para um número.
  Itere.
    Calcule o fatorial desse número.
    Se o fatorial for maior do que 0,
      Escreva "O fatorial de " junto com o número junto com " é igual a " junto com o fatorial para STDOUT.
    Adicione 1 para o número.
    Se o número for maior do que 10, pare.
    Escreva o texto CRLF para STDOUT.
  Reitere.
  Feche este programa.

Rotina para que se calcule o fatorial de um número:
  Se o número for menor que 0, retorne.
  Se o número for menor que 2,
    Atribua 1 para o fatorial;
    Retorne.
  Atribua 1 para um número denominado resultado.
  Atribua 1 para um número denominado índice.
  Itere.
    Multiplique o resultado pelo índice.
    Adicione 1 para o índice.
    Se o índice for maior do que o número, pare.
  Reitere.
  Atribua o resultado para o fatorial.
```

# 100 Portas

Implementação clássica do problema das 100 portas usando listas duplamente encadeadas:

```
Uma passada é um número.
Uma porta é uma lista booleana.
Uma lista booleana é uma lista com um sinalizador.

Rotina para que se execute o programa:
  Inicialize os componentes.
  Passe através das portas usando 100 [portas] e 100 passadas.
  Feche o programa.

Rotina para que se passe através das portas usando uma contagem e umas passadas:
  Crie umas portas usando a contagem.
  Itere.
    Adicione 1 para um contador.
    Se o contador for maior do que as passadas, pare.
    Vá através de as portas usando o contador e as passadas.
  Reitere.
  Transcreva o status de as portas.
  Destrua as portas.

Rotina para que se crie umas portas usando uma contagem:
  Itere.
    Adicione 1 para um contador.
    Se o contador for maior do que a contagem, retorne.
    Aloque memória para uma porta.
    Zere o sinalizador desta porta.
    Acrescente a porta para as portas.
  Reitere.

Rotina para que se vá através de umas portas usando um número e umas passadas:
  Atribua 0 para um contador.
  Itere.
    Adicione o número para o contador.
    Se o contador for maior do que as passadas, retorne.
    Escolha uma porta desde as portas usando o número.
    Inverta o sinalizador desta porta.
  Reitere.

Rotina para que se escolha uma porta desde umas portas usando um número:
  Itere.
    Adicione 1 para um contador.
    Se o contador for maior do que o número, retorne.
    Obtenha a porta desde as portas.
    Se a porta for inexistente, retorne.
  Reitere.

Rotina para que se transcreva o status de umas portas:
  Itere.
    Incremente um contador.
    Obtenha uma porta desde as portas.
    Se a porta for inexistente, retorne.
    Se o sinalizador desta porta estiver ativo,
      Escreva "A porta " junto com o contador seguido de " está aberta." junto com o texto CRLF para STDOUT.
  Reitere.
```

# Dó Ré Mi Fá

Toca a melodia "Dó Ré Mi Fá" usando chamadas diretas à API do Windows (`kernel32.dll/Beep` e `kernel32.dll/Sleep`), ambas suportadas também pelo interpretador `@designliquido/portugues-puro`:

```
Rotina para que se execute o programa:
  \ DÓ RÉ MI FÁ
  Processe "kernel32.dll" "Beep" com 264 e 200. \ DÓ
  Processe "kernel32.dll" "Beep" com 294 e 300. \ RÉ
  Processe "kernel32.dll" "Beep" com 330 e 300. \ MI
  Processe "kernel32.dll" "Beep" com 349 e 500. \ FÁ
  Processe "kernel32.dll" "Sleep" com 200. \ Pausa
  \ FÁ FÁ
  Processe "kernel32.dll" "Beep" com 349 e 300.
  Processe "kernel32.dll" "Beep" com 349 e 250.
  Processe "kernel32.dll" "Sleep" com 50.
  \ DÓ RÉ DÓ RÉ
  Processe "kernel32.dll" "Beep" com 264 e 200.
  Processe "kernel32.dll" "Beep" com 294 e 300.
  Processe "kernel32.dll" "Beep" com 264 e 200.
  Processe "kernel32.dll" "Beep" com 294 e 300.
  Processe "kernel32.dll" "Sleep" com 500.
```

# Cofrinho Virtual

Demonstra estruturas, tipos escalares (`Um real é 100 centavos.`), funções deliberativas e menu interativo no console:

```
O cofrinho é uma estrutura com
  Um número denominado saldo.

Um real é 100 centavos.
Um centavo é um número.

Rotina para que se execute o programa:
  Prepare o Console.
  Inicialize o cofrinho.
  Escreva o texto de introdução.
  Exiba as opções do cofrinho.
  Leia uma opção a partir do console.
  Feche o programa.

Rotina para que se inicialize o cofrinho:
  Atribua 0 para o saldo deste cofrinho.

Função para que se determine se uma string é alguma opção válida:
  Se a string for "1", diga sim.
  Se a string for "2", diga sim.
  Se a string for "3", diga sim.
  Se a string for "4", diga sim.
  Diga não.
```

O código completo está disponível em [`fontes/exemplos/Cofrinho Virtual`](https://github.com/DesignLiquido/portugues-puro/tree/principal/fontes/exemplos/Cofrinho%20Virtual).

# Outros exemplos no repositório

* **Agenda Telefônica:** implementação de cadastro, busca, alteração, listagem e remoção de contatos usando listas duplamente encadeadas ([`fontes/exemplos/Agenda Telefônica`](https://github.com/DesignLiquido/portugues-puro/tree/principal/fontes/exemplos/Agenda%20Telef%C3%B4nica)).
* **Animação de sprites:** recorte de quadros de uma *sprite sheet* e animação em laço com controle de FPS.
* **Evitando cintilação (*flickering*):** uso de contexto de dispositivo virtual (`Exponha tudo.` e `Atualize a tela.`).
* **Desenhando retângulos e caixas:** ilusão de ótica cromática com posicionamento relativo de caixas.
* **Exemplo de interface:** criação de rótulos, botões, campo de texto e tratamento de eventos de mouse e teclado.
* **API Win32 (`GdipImageRotateFlip`):** manipulação de bitmaps com `gdiplus.dll`.
* **Pintando como Claude Monet:** geração de pintura estilizada sobre tela ([`fontes/exemplos/Claude Monet`](https://github.com/DesignLiquido/portugues-puro/tree/principal/fontes/exemplos/Claude%20Monet)).
