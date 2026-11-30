# Trabalho Final de IA942

**Autor:** Felipe Rezende Gardin (RA: 215766)  
**Instituição:** Universidade Estadual de Campinas (UNICAMP),
Faculdade de Engenharia Elétrica e de Computação (FEEC)  
**Disciplina:** IA942 — Engenharia e Sociedade  
**Professor:** Romis Ribeiro de Faissol Attux  
**Data:** Novembro de 2026

## Sobre este repositório

Este repositório contém o Trabalho Escrito Final (TEF) da
disciplina, escrito em LaTeX e em português brasileiro,
seguindo as orientações em `docs/Trabalho Escrito Final.pdf`.

O formato escolhido é a **Opção 1: Texto de Síntese Pessoal**,
com **entre 500 e 1.000 palavras**, escrito como uma dissertação
em seção única:

- **Página 1:** capa com logos, disciplina, título, nome, RA,
  professor e data. Sem cabeçalho e sem número de página.
- **Página 2 em diante:** o texto corrido, sem títulos de seção,
  em `Sections/Essay.tex`. O arquivo traz apenas comentários
  com a sugestão de parágrafos (introdução ~100 palavras,
  desenvolvimento ~800 e conclusão ~100), seguindo a estrutura
  sugerida pela disciplina.

A formatação segue a sugestão da disciplina: fonte Times
(equivalente à Times New Roman) tamanho 12, espaçamento 1,5,
margens de 2,5 cm e texto justificado, com recuo de 1,25 cm em
todos os parágrafos. O cabeçalho das páginas do texto mostra
nome e RA, e a numeração começa em 1 na primeira página do
texto.

## Estrutura do projeto

```text
IA942_trabalho_final/
├── Main.tex
├── Sections/
│   ├── CoverPage.tex
│   └── Essay.tex
├── img/
│   ├── UNICAMP_logo.png
│   └── FEEC_Logo.png
├── README.md
└── .gitignore
```

## Contagem de palavras

No Overleaf, use **Menu → Word Count**. Na linha de comando,
com o `texcount` instalado:

```bash
texcount -inc -total Main.tex
```

O texto da capa também entra na contagem do `texcount`. Confira
o total do texto antes de entregar.

## Como compilar

O documento principal é o arquivo `Main.tex`. A compilação
precisa apenas de `pdflatex`.

### Linha de comando

```bash
pdflatex Main.tex
```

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
- Busque por `TODO` nos arquivos `.tex` para encontrar os
  pontos que ainda precisam ser escritos (título, data e texto).
- Enquanto `Sections/Essay.tex` não tiver texto, o PDF terá
  apenas a capa.
- Entrega em PDF.
