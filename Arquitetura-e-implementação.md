O núcleo [`@designliquido/portugues-puro`](https://github.com/DesignLiquido/portugues-puro) implementa o *frontend* e o interpretador da linguagem em TypeScript, permitindo executar código em Português Puro em Node.js e navegadores, além de servir como base para o compilador [`@designliquido/portugues-puro-llvm`](https://github.com/DesignLiquido/portugues-puro-llvm).

# Arquitetura do núcleo

O código-fonte vive em `fontes/` e é dividido em módulos independentes:

* **Lexador** (`fontes/lexador/`): mapeia o código-fonte em símbolos (*tokens*), tratando palavras reservadas, contrações, números, frações, hexadecimais, strings e comentários.
* **Avaliador sintático** (`fontes/avaliador-sintatico/`): analisa os símbolos com recuperação de erros (`analisarComRecuperacao`), cataloga as assinaturas de rotinas (`CatalogoRotinas`) e constrói a árvore sintática de declarações (`fontes/declaracoes/`) e construtos (`fontes/construtos/`).
* **Resolvedor** (`fontes/resolvedor/`):
  * `PipelineResolucao`: orquestra todas as fases até produzir `ProgramaResolvidoInterface`, medindo o tempo de cada etapa.
  * `ResolvedorPrePassagem`: resolve definições de tipos (axiomas e estruturas) e variáveis globais.
  * `ValidadorControleFluxo`: valida instruções de controle de fluxo e extrai chamadas externas (`Processe`).
  * `GeradorLst`: gera listagens de depuração/análise.
* **Interpretador** (`fontes/interpretador/`): executa as declarações resolvidas com suporte a contexto de ideias (`Contexto`), pilha de escopos (`PilhaEscoposExecucao`), gerenciador de slots de memória (`GerenciadorSlots`), registro de tipos (`RegistroTipos`), caracteres nomeados (`caracteres-nomeados.ts`) e funções externas (`funcoes-externas.ts`).
* **Ferramentas** (`fontes/ferramentas/`): utilitários de linha de comando para formatar código (`yarn formatar`), gerar caracteres nomeados (`yarn gerar-caracteres-nomeados`) e medir compatibilidade com exemplos do original (`yarn executar-exemplos`).

# Incorporando `@designliquido/portugues-puro` na sua aplicação

Para analisar e executar código em Português Puro em uma aplicação JavaScript ou TypeScript, utilize `PipelineResolucao` em conjunto com `Interpretador`:

```ts
import { Interpretador, PipelineResolucao } from '@designliquido/portugues-puro';
import { ProgramaResolvidoInterface } from '@designliquido/portugues-puro/interfaces';

const programa: ProgramaResolvidoInterface = new PipelineResolucao().executar([
    'Atribua "João" para um texto denominado nome.',
    'Escreva o nome.'
]);

if (programa.erros.length === 0) {
    await new Interpretador(console.log, { codificacao: 'utf-8' }).interpretar(programa.declaracoes);
}
```

O segundo parâmetro opcional de `Interpretador` (`OpcoesInterpretador`) permite configurar `codificacao` como `'utf-8'` ou `'windows-1252'` (padrão mantido para compatibilidade com arquivos `.pop` originais).

O objeto `ProgramaResolvidoInterface` devolvido por `PipelineResolucao.executar()` contém:

* `declaracoes`: lista de declarações da AST prontas para execução ou geração de código;
* `tipos`: definições de tipos resolvidas na pré-passagem;
* `globais`: variáveis globais resolvidas;
* `catalogoRotinas`: catálogo com as assinaturas de rotinas encontradas;
* `externas`: chamadas `Processe` identificadas no programa;
* `erros`: lista consolidada de erros léxicos, sintáticos, de pré-passagem e de fluxo;
* `temporizadores`: duração em milissegundos de cada fase do *pipeline*.

# Empacotamento e livros da linguagem

O pacote publicado inclui a pasta `livros/`, que contém `Biblioteca padrão.pop` e `Código-fonte do compilador.pop`. Para gerar o pacote distribuível em `dist/` localmente, execute:

```sh
yarn empacotar
```
