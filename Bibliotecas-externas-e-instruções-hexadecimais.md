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

## Suporte em `@designliquido/portugues-puro`

No interpretador em TypeScript (`@designliquido/portugues-puro`), chamadas `Processe` são roteadas para um mapa de funções externas (`Interpretador.funcoesExternas`).

Por padrão (`funcoesExternasPadrao()` em `fontes/interpretador/funcoes-externas.ts`), já estão emuladas funções que não dependem de estado nativo do Windows:

* `kernel32.dll/MulDiv`
* `kernel32.dll/GetTickCount`
* `kernel32.dll/Sleep`
* `kernel32.dll/GetLastError`
* `kernel32.dll/Beep`
* `user32.dll/MessageBeep`

Outras funções podem ser registradas diretamente em `Interpretador.funcoesExternas`. Um levantamento completo das 210 funções da API do Windows usadas pelo compilador original (PAL-1000) e sua viabilidade em navegadores pode ser consultado em [`documentacao/api-windows.md`](https://github.com/DesignLiquido/portugues-puro/blob/principal/documentacao/api-windows.md) no repositório principal.

# Trabalhando com instruções hexadecimais (`Decodifique`)

No compilador original para arquitetura x86, é possível incorporar código de máquina diretamente dentro de uma rotina utilizando a palavra-chave `Decodifique`:

```
Rotina para que se esvazie um ponteiro:
  Decodifique $8B8508000000. \ MOV EAX, [EBP+8] -> salva o ponteiro no registrador EAX
  Decodifique $C70000000000. \ MOV [EAX], 0 -> zera o endereço apontado por EAX
```

Esse recurso permite implementar operações de baixíssimo nível diretamente sobre registradores e memória x86 quando o compilador nativo gera executáveis Windows.
