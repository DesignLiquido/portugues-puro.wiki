# Trabalhando com bibliotecas externas (`Processe`)

Para chamar funções de bibliotecas dinâmicas externas (como DLLs do Windows), utiliza-se a palavra-chave `Processe`, seguida pelo nome da biblioteca e pelo nome da função (*case-sensitive*), ambos entre aspas duplas:

```
Processe "user32.dll" "CloseClipboard".
```

Quando a função espera argumentos, eles são passados após `com`:

```
Processe "user32.dll" "OpenClipboard" com a janela principal do programa.
```

Quando a função devolve um resultado, utiliza-se `retornando` para armazená-lo em uma variável:

```
Processe "user32.dll" "GetClipboardData" com o formato de texto retornando um número identificador.
```

## Suporte em `@designliquido/portugues-puro` e módulos agnósticos

No interpretador em TypeScript (`@designliquido/portugues-puro`), chamadas `Processe` são roteadas para um mapa de funções externas (`Interpretador.funcoesExternas`).

Para reduzir a dependência do Windows, além dos equivalentes legados de `kernel32.dll` e `user32.dll`, `funcoesExternasPadrao()` em `fontes/interpretador/funcoes-externas.ts` oferece **módulos lógicos agnósticos de plataforma**:

* `sistema/multiplicar_dividir` (equivalente a `kernel32.dll/MulDiv`)
* `sistema/ultimo_erro` (equivalente a `kernel32.dll/GetLastError`)
* `tempo/milissegundos_atuais` (equivalente a `kernel32.dll/GetTickCount`)
* `tempo/aguardar` (equivalente a `kernel32.dll/Sleep`)
* `audio/bipe` (equivalente a `kernel32.dll/Beep` e `user32.dll/MessageBeep`)
* `cores/hsl_para_rgb` (conversão HSL 0–240 para RGB sem depender de `shlwapi.dll/ColorHLSToRGB`)

Exemplo usando módulos agnósticos:

```
Processe "cores" "hsl_para_rgb" com 0 e 120 e 240 retornando uma cor.
Processe "tempo" "milissegundos_atuais" retornando um número denominado agora.
Escreva a cor para a saída padrão.
```

Outras funções podem ser registradas diretamente em `Interpretador.funcoesExternas`. Um levantamento completo das 210 funções da API do Windows usadas pelo compilador original (PAL-1000) e sua viabilidade em navegadores pode ser consultado em [`documentacao/api-windows.md`](https://github.com/DesignLiquido/portugues-puro/blob/principal/documentacao/api-windows.md), e o plano de desacoplamento completo está em [`planos/06-desacoplamento-windows-e-alternativas-agnosticas.md`](https://github.com/DesignLiquido/portugues-puro/blob/principal/planos/06-desacoplamento-windows-e-alternativas-agnosticas.md).

# Trabalhando com instruções hexadecimais (`Decodifique`)

No compilador original para arquitetura x86, é possível incorporar código de máquina diretamente dentro de uma rotina utilizando a palavra-chave `Decodifique`:

```
Rotina para que se esvazie um ponteiro:
  Decodifique $8B8508000000. \ MOV EAX, [EBP+8] -> salva o ponteiro no registrador EAX
  Decodifique $C70000000000. \ MOV [EAX], 0 -> zera o endereço apontado por EAX
```

Esse recurso permite implementar operações de baixíssimo nível diretamente sobre registradores e memória x86 quando o compilador nativo gera executáveis Windows.
