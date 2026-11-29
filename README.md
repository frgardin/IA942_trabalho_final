# Trabalho Final de IA942

**Autor:** Felipe Rezende Gardin (RA: 215766)  
**Instituição:** Universidade Estadual de Campinas (UNICAMP),
Faculdade de Engenharia Elétrica e de Computação (FEEC)  
**Disciplina:** IA942  
**Data:** Novembro de 2026

## Sobre este repositório

Este repositório contém a estrutura inicial do trabalho final
da disciplina IA942, escrita em LaTeX e em português
brasileiro. O documento é um esqueleto: os títulos, o resumo e
as seções trazem textos provisórios marcados com `TODO`, que
devem ser substituídos pelo conteúdo real do trabalho.

Ainda não há resultados, experimentos ou conclusões
definitivas neste repositório. O objetivo desta versão é
apenas organizar a estrutura do documento e servir de ponto de
partida para o desenvolvimento.

## Estrutura do projeto

```text
IA942_trabalho_final/
├── Main.tex
├── Sections/
│   ├── CoverPage.tex
│   ├── Abstract.tex
│   ├── Introduction.tex
│   ├── Methodology.tex
│   ├── Results.tex
│   ├── Conclusions.tex
│   └── References.bib
├── img/
│   ├── UNICAMP_logo.png
│   └── FEEC_Logo.png
├── README.md
└── .gitignore
```

## Como compilar

O documento principal é o arquivo `Main.tex`. A compilação
completa precisa de `pdflatex` e `bibtex`.

### Linha de comando

```bash
pdflatex Main.tex
bibtex Main
pdflatex Main.tex
pdflatex Main.tex
```

A sequência acima gera o arquivo `Main.pdf` com o sumário e a
bibliografia atualizados.

### latexmk

```bash
latexmk -pdf Main.tex
```

Para limpar os arquivos auxiliares:

```bash
latexmk -c
```

### Overleaf

Também é possível usar o Overleaf:

1. Crie um novo projeto vazio.
2. Envie todos os arquivos deste repositório, mantendo as
   pastas `Sections/` e `img/`.
3. Defina `Main.tex` como arquivo principal.
4. Compile com o compilador pdfLaTeX.

## Observações

- Todos os arquivos `.tex` estão em UTF-8.
- As referências em `Sections/References.bib` são exemplos e
  devem ser revisadas e substituídas antes da submissão.
- Busque por `TODO` nos arquivos `.tex` para encontrar os
  pontos que ainda precisam ser escritos.
- O BibTeX só inclui no PDF as entradas efetivamente citadas
  com `\cite`; entradas não citadas são descartadas.
