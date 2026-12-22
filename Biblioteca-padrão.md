A **Biblioteca padrão** reúne definições de tipos, variáveis globais e rotinas fundamentais para construir programas em Português Puro.

Entre os recursos presentes na biblioteca padrão estão:

* **Tipos e estruturas fundamentais:** `ponteiro`, `word`, `número`, `fração`, `numeral misto`, `caractere`, `texto` (ou `string`), `subtexto`, `percorredor`, `lista` e `cor`;
* **Textos:** concatenação, buscas, cortes, conversões de caixa e manipulação de subtextos;
* **Operações matemáticas:** aritmética para inteiros, frações e bytes, além de trigonometria racional;
* **Manipulação de bits:** conjunções e disjunções lógicas;
* **Gráficos de tartaruga (*Turtle Graphics*):** comandos relativos de desenho vetorial;
* **Cores:** paleta HSL com mais de 80 cores e tons predefinidos;
* **Arquivos, rede e utilitários:** manipulação de arquivos, geração de PDF e envio de e-mail;
* **Integração com o Windows (API Win32):** console, janelas, contexto de dispositivo (GDI), imagens (GDI+), fontes, eventos de mouse/teclado, criptografia e rede.

# Uso nos dois ambientes

* **No núcleo `@designliquido/portugues-puro`:** o arquivo `Biblioteca padrão.pop` acompanha o pacote na pasta `livros/`, junto com o `Código-fonte do compilador.pop`. O interpretador também utiliza esse arquivo como referência para gerar a tabela de caracteres nomeados (`yarn gerar-caracteres-nomeados "livros/Biblioteca padrão.pop"`).
* **No Português Puro original (Windows):** o arquivo `Biblioteca padrão.pop` deve estar na mesma pasta do programa a ser compilado.
