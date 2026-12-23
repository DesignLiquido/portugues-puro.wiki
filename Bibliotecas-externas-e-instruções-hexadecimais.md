# Trabalhando com bibliotecas externas (`Chame a função` / `Processe`)

Para chamar funções de bibliotecas externas (ou módulos agnósticos de plataforma), a sintaxe atual recomendada utiliza `Chame a função "<função>" da biblioteca "<biblioteca>"`:

```
Chame a função "CloseClipboard" da biblioteca "user32.dll".
Chame a função "OpenClipboard" da biblioteca "user32.dll" com a janela principal do programa.
Chame a função "GetClipboardData" da biblioteca "user32.dll" com o formato de texto solicitando um número identificador.
```

A forma clássica com `Processe` (onde a biblioteca aparece antes da função e o retorno usa `retornando`) também continua suportada:

```
Processe "user32.dll" "CloseClipboard".
Processe "user32.dll" "OpenClipboard" com a janela principal do programa.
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
Chame a função "hsl_para_rgb" da biblioteca "cores" com 0 e 120 e 240 solicitando uma cor.
Chame a função "milissegundos_atuais" da biblioteca "tempo" solicitando um número denominado agora.
Escreva a cor para a saída padrão.
```

Outras funções podem ser registradas diretamente em `Interpretador.funcoesExternas`. Um levantamento completo das 210 funções da API do Windows usadas pelo compilador original (PAL-1000) e sua viabilidade em navegadores pode ser consultado em [`documentacao/api-windows.md`](https://github.com/DesignLiquido/portugues-puro/blob/principal/documentacao/api-windows.md) no repositório principal.

# Trabalhando com instruções hexadecimais (`Decodifique`)

No compilador original para arquitetura x86, é possível incorporar código de máquina diretamente dentro de uma rotina utilizando a palavra-chave `Decodifique`:

```
Rotina para que se esvazie um ponteiro:
  Decodifique $8B8508000000. \ MOV EAX, [EBP+8] -> salva o ponteiro no registrador EAX
  Decodifique $C70000000000. \ MOV [EAX], 0 -> zera o endereço apontado por EAX
```

Esse recurso permite implementar operações de baixíssimo nível diretamente sobre registradores e memória x86 quando o compilador nativo gera executáveis Windows.
