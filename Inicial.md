# Introdução

Português Puro é uma linguagem de programação de alto nível que busca instrumentar a língua portuguesa natural para escrever algoritmos que um computador possa entender, seguindo como inspiração o *Plain English*, criado por Gerry Rzeppa. A proposta é aproximar a programação de quem tem o português como língua materna, reduzindo a fricção de sintaxes simbólicas tradicionais e provando que é possível expressar programas completos por meio de frases bem formadas em português.

Existem duas implementações principais da linguagem no ecossistema:

* O [Português Puro original](https://github.com/leonelsanchesdasilva/Portugues-Puro), um compilador nativo para Windows (x86) acompanhado pelo ambiente integrado [PAL-1000](https://github.com/elenderg/PAL-1000), escrito 100% em Português Puro.
* O ecossistema mantido pela [Design Líquido](https://github.com/DesignLiquido), composto pelo núcleo [`@designliquido/portugues-puro`](https://github.com/DesignLiquido/portugues-puro) em TypeScript (Node.js e navegadores), pelo compilador nativo multiplataforma [`@designliquido/portugues-puro-llvm`](https://github.com/DesignLiquido/portugues-puro-llvm) e pelas demonstrações WebAssembly em [`@designliquido/portugues-puro-wasm-demos`](https://github.com/DesignLiquido/portugues-puro-wasm-demos).

## Diferenças entre o repositório original e os repositórios da Design Líquido

Enquanto o repositório original é acoplado ao Windows x86 (Win32 API, `windows-1252` e código de máquina via `Decodifique`), os repositórios da Design Líquido buscam tornar a linguagem **agnóstica de plataforma** e mais idiomática em português:

| Aspecto | Português Puro original | Ecossistema Design Líquido |
| --- | --- | --- |
| **Execução e alvos** | Apenas Windows x86 (`.exe` nativo) | Interpretador JS/TS (Node.js e navegador), LLVM (`windows-x64`, `linux-x64`, `macos-arm64`) e WebAssembly (`wasm32-wasi`, `wasm32-freestanding`) |
| **Tipo textual** | `string` | `texto` como tipo preferencial (`string` mantido como sinônimo) |
| **Remoção de ruído** | `Remova inicial noise...` | Aceita `Remova o ruído inicial...` e `Remova ruído inicial...` (além da forma original) |
| **Saída de console** | `Escreva ... para StdOut.` | Aceita `Escreva ... para a saída padrão.`, `no console.` e `para a saída de erro.` (além de `StdOut`/`StdErr`) |
| **Módulos externos (`Processe`)** | Apenas DLLs Win32 (`kernel32.dll`, `user32.dll`, `shlwapi.dll`, `gdi32.dll`) | Módulos lógicos agnósticos (`sistema`, `tempo`, `audio`, `cores`) no interpretador e mapeamento automático para WASI/Canvas no WASM |
| **Codificação** | Fixa em `windows-1252` | Configurável (`windows-1252` por padrão para legado ou `utf-8` via `OpcoesInterpretador`) |

## Características da linguagem

* **Estratégia de avaliação:** a passagem de argumentos para rotinas é feita sempre **por referência** (com suporte às palavras-chave `preserve` e `original` quando se deseja evitar alterações no valor original).
* **Tipagem:** estática e forte.
* **Conversão de tipos:** explícita.
* **Paradigma:** programação estruturada.
* **Tipos primitivos:** `byte` e `estrutura`.
* **Outros tipos comuns:** `caractere`, `texto` (ou `string`), `lista`, `ponteiro`, `número`, `fração`, `número hexadecimal` e `sinalizador`.
* **Sensível a maiúsculas e minúsculas:** não.

# Componentes internos

No núcleo `@designliquido/portugues-puro`, o processamento de um programa passa por um *pipeline* bem definido (`PipelineResolucao`):

* **Lexador (`Lexador`):** lê as linhas do código-fonte e as transforma em símbolos (*tokens*), reconhecendo artigos, preposições, contrações, verbos, literais, comentários e pontuação.
* **Avaliador sintático (`AvaliadorSintatico`):** confere os símbolos produzidos pelo lexador, cataloga rotinas e transforma as sentenças em declarações e construtos de alto nível (AST).
* **Resolvedor de pré-passagem (`ResolvedorPrePassagem`):** resolve definições de tipos (axiomas e estruturas) e variáveis globais antes da execução.
* **Validador de controle de fluxo (`ValidadorControleFluxo`):** verifica a validade de instruções de controle de fluxo e cataloga chamadas a funções externas (`Processe`).
* **Interpretador (`Interpretador`):** executa as declarações resolvidas, mantendo o contexto de ideias (variáveis locais e referências anafóricas com artigos definidos), a pilha de escopos e o registro de tipos.

Mais detalhes sobre o funcionamento interno e o uso como biblioteca podem ser encontrados em [Arquitetura e implementação](https://github.com/DesignLiquido/portugues-puro/wiki/Arquitetura-e-implementa%C3%A7%C3%A3o).

# Primeiros passos

## Executando com Node.js (`@designliquido/portugues-puro`)

Para trabalhar com o interpretador da Design Líquido localmente, é necessário instalar o [Node.js](https://nodejs.org/pt-br) (versão 16 ou superior) e o gerenciador de pacotes [Yarn](https://yarnpkg.com).

```sh
npm i -g yarn
yarn
```

Com as dependências instaladas, é possível executar a suíte de testes unitários ou testar os programas de exemplo do Português Puro original:

```sh
yarn testes-unitarios
yarn executar-exemplos "exemplos/<pasta do exemplo>"
```

Também é possível incorporar o pacote diretamente em aplicações JavaScript ou TypeScript:

```ts
import { Interpretador, PipelineResolucao } from '@designliquido/portugues-puro';
import { ProgramaResolvidoInterface } from '@designliquido/portugues-puro/interfaces';

const programa: ProgramaResolvidoInterface = new PipelineResolucao().executar(['Escreva "olá".']);
if (programa.erros.length === 0) {
    await new Interpretador(console.log).interpretar(programa.declaracoes);
}
```

## Compilando no Windows (Português Puro original)

No compilador original para Windows, os arquivos de código-fonte devem estar no mesmo diretório e possuir a extensão `.pop`. Para compilar um projeto pela linha de comando, basta informar o caminho da pasta:

```bat
C:\compilador.exe D:\nome do projeto\
```

Também é possível editar, compilar e executar programas diretamente pelo ambiente integrado [PAL-1000](https://github.com/elenderg/PAL-1000), ou escrever o código em editores como o [Visual Studio Code](https://code.visualstudio.com/) e o [Notepad++](https://notepad-plus-plus.org/).

## "Olá Mundo" em Português Puro

Em Português Puro, cada declaração é escrita como uma frase terminada em ponto final (`.`):

```
Atribua "João" para um texto denominado nome.
Escreva o nome.
```

Ou, de forma ainda mais direta:

```
Escreva "Olá Mundo!".
```

No programa completo da versão original com a biblioteca padrão:

```
Rotina para que se execute o programa:
Escreva "Olá Mundo" para StdOut.
Aguarde a tecla Enter.
```

## Próximos passos

A seguir, temos uma sugestão de quais tópicos seguir para um aprendizado sequencial da linguagem:

1. [Comentários](https://github.com/DesignLiquido/portugues-puro/wiki/Coment%C3%A1rios): comentários de linha única (`\`) e de bloco (`[...]`);
2. [Variáveis e escopos](https://github.com/DesignLiquido/portugues-puro/wiki/Vari%C3%A1veis-e-escopos): declarações globais, variáveis locais, variáveis não nomeadas e ocultação de nomes;
3. [Tipos de dados](https://github.com/DesignLiquido/portugues-puro/wiki/Tipos-de-dados): valores numéricos, sinalizadores, ponteiros, conversão e criação de novos tipos;
4. [Estruturas e uniões de dados](https://github.com/DesignLiquido/portugues-puro/wiki/Estruturas-e-uni%C3%B5es-de-dados): definição de estruturas, campos, uniões e campos computados;
5. [Textos e caracteres](https://github.com/DesignLiquido/portugues-puro/wiki/Textos-e-caracteres): textos (`texto` / `string`), caracteres nomeados, subtextos e percorredores;
6. [Listas duplamente vinculadas](https://github.com/DesignLiquido/portugues-puro/wiki/Listas-duplamente-vinculadas): criação, iteração e destruição de listas;
7. [Operadores](https://github.com/DesignLiquido/portugues-puro/wiki/Operadores): operadores aritméticos, relacionais, lógicos e tabela de precedência;
8. [Laços e desvios condicionais](https://github.com/DesignLiquido/portugues-puro/wiki/La%C3%A7os-e-desvios-condicionais): `se`, laços com `itere`/`reitere`, `pare`, `recomece` e cuidados com memória;
9. [Rotinas e funções](https://github.com/DesignLiquido/portugues-puro/wiki/Rotinas-e-fun%C3%A7%C3%B5es): cabeçalhos, qualificadores, assinaturas, inferência de tipos, `callbacks`, `preserve` e `original`;
10. [Regras gramaticais da linguagem](https://github.com/DesignLiquido/portugues-puro/wiki/Regras-gramaticais-da-linguagem): uso da preposição `de`, singular e plural;
11. [Biblioteca padrão](https://github.com/DesignLiquido/portugues-puro/wiki/Biblioteca-padr%C3%A3o): tipos e rotinas fornecidos pela linguagem;
12. [Cores e gráficos de tartaruga](https://github.com/DesignLiquido/portugues-puro/wiki/Cores-e-gr%C3%A1ficos-de-tartaruga): sistema de cores HSL e comandos gráficos;
13. [Bibliotecas externas e instruções hexadecimais](https://github.com/DesignLiquido/portugues-puro/wiki/Bibliotecas-externas-e-instru%C3%A7%C3%B5es-hexadecimais): comando `Processe` e código de máquina com `Intel`;
14. [Exemplos](https://github.com/DesignLiquido/portugues-puro/wiki/Exemplos): algoritmos completos comentados;
15. [Arquitetura e implementação](https://github.com/DesignLiquido/portugues-puro/wiki/Arquitetura-e-implementa%C3%A7%C3%A3o): detalhes do núcleo `@designliquido/portugues-puro` e compilação.
